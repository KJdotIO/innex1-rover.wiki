# Camera-only odometry strategy: RTAB-Map stereo, failure analysis, and backend options

> **Historical snapshot.** This page documents a research investigation into camera-only odometry approaches. The active stack now uses wheel odom + IMU (local EKF) with RTAB-Map SLAM for global correction. Refer to [[Localisation]] for the current architecture.

## Scope

This note picks up where the earlier RTAB-Map crash report left off. The first research entry established that RTAB-Map RGB-D odometry was capable of looking healthy at rest and then falling over badly once the rover was driven, especially after a collision. That was a useful starting point, but it was still only one slice through the problem. It did not answer the harder question, which is what the rover should do next if it is going to localise robustly with cameras only.

This entry covers the work that followed. That work had four parts. First, the simulated front camera and localisation path were changed repeatedly in order to work out whether the main problem was synchronisation, rendering fidelity, RGB-D odometry itself, or some awkward mix of all three. Second, stereo odometry was brought up and tested because that matches the real OAK-D Pro hardware more closely than the original RGB-D path. Third, public Lunabotics and related rover codebases were cloned and read directly rather than being treated as rumours from issue threads and Discord chats. Finally, those findings were set against upstream RTAB-Map, OpenVINS, Gazebo, and Isaac ROS references so the recommendation would rest on something firmer than instinct.

The result is not a neat success story, because the rover is not there yet. Stereo is better than the earlier RGB-D path, but not yet good enough to be trusted. Even so, the picture is much clearer now than it was at the start.

## Executive summary

The short version is that moving away from RTAB-Map RGB-D odometry and towards stereo was the right decision, but stereo on its own did not magically solve the localisation problem. The simulated RGB-D path was fragile for reasons that showed up plainly in the logs: bad RGB/depth pairing, poor timing, and a camera model that was too weak for the job. A more OAK-D-like simulated rig was then attempted, but Gazebo could not sustain the image path cleanly enough for the localisation stack to benefit from it. That was not a dead end so much as a useful correction. It showed that "more realistic camera" and "better odometry" were not automatically the same thing in this simulation.

The switch to stereo odometry produced the first real improvement. The rover could be driven for much longer before the visual odometry front-end collapsed, and the failure no longer looked like an immediate synchronisation disaster. It looked more like a geometric consistency failure under motion. The telling log line remained `Not enough inliers 0/15`, but it appeared later in the drive, after the system had survived a substantial period of manual teleoperation. That is progress, just not enough progress.

The public team repos were useful because they pulled the discussion back onto solid ground. Purdue's stack shows that good teams do not simply assume RTAB-Map odometry will always behave; they wire in reset and fallback paths. College of DuPage separate the localisation core from RTAB-Map entirely, using Point-LIO and a UKF for localisation while RTAB-Map handles mapping. GOFIRST lean into a GPU-heavy stereo stack with Isaac ROS and ZED, then use AprilTag to recalibrate global pose rather than to prop up local odometry. Those are three different teams, three different stacks, and one shared lesson: robust autonomy is built around recovery, separation of responsibilities, and sober treatment of odometry failure.

The recommendation that falls out of all this is straightforward. The next implementation branch should harden the current RTAB-Map stereo path rather than throwing it away immediately. That means better telemetry, tighter handling of odometry-health transitions, and a cleaner stereo pipeline. In parallel, a proper evaluation track should be opened for OpenVINS as the CPU-friendly stereo-inertial alternative. Isaac ROS Visual SLAM should stay on the table as a later NVIDIA-only performance profile rather than being treated as the baseline for every machine.

## Why this needed a second phase at all

The earlier report already established three things. RTAB-Map RGB-D odometry could start in a healthy state. It could then fail abruptly, sometimes after collision and sometimes during ordinary motion. The AprilTag in sim was too small and too blurry to be trusted as a recovery anchor.

That left an awkward gap. It was still not obvious whether the best response was to keep pushing the RGB-D path, to fix synchronisation and carry on, to replace the simulated camera with something more OAK-D-like, to switch to stereo odometry, or to stop betting on RTAB-Map odometry altogether. That uncertainty was reasonable. The evidence was strong enough to reject "do nothing", but not yet strong enough to choose a path confidently.

So the follow-up work was deliberately empirical. Rather than jumping straight into a big architectural rewrite, the stack was changed step by step and the failure mode was observed each time.

## Starting point: what the original RGB-D path had already shown

The earlier session had already made the RGB-D path look suspect. Before the first dramatic failure, RTAB-Map RGB-D odometry was capable of quality values in the high four hundreds with low covariance and a healthy inlier count. After the collision run, it dropped cleanly into a zero-quality regime and stayed there. That first report captured the transition in detail and should still be read alongside this one.

The more worrying result came afterwards. A later test showed that drift could become severe even without striking a rock. In that run, the front-end began in a respectable state, with `lost=False`, inliers around `393-396`, matches around `474-476`, and features around `892`. The first non-zero teleop command was captured at wall time `1773346307.432`. Roughly `2.1` seconds later, at odometry time `238.8 s`, RTAB-Map flipped to `lost=True`, with `inliers=14`, `matches=115`, `features=914`, and covariance saturating to `1.0 / 1.0`. It then fell into repeated `Registration failed: Not enough inliers 0/15` messages and did not recover in the captured window.

That second run mattered because it took the collision explanation down a peg. A hard impact could still make things worse, but the localisation stack was plainly capable of falling apart during ordinary driving as well.

## The camera question: making the sim more OAK-D-like

At that point the simulated front camera had started to look like part of the problem. It was too modest for what was being asked of it: `640x480` at `10 Hz`, with a wide field of view, and not enough image support for AprilTags or for dependable motion under teleop. That is not a fair stand-in for an OAK-D Pro.

Research on the OAK-D Pro made the direction fairly obvious. Luxonis position the OAK-D Pro as a stereo camera with an IMU, not as a generic RGB-D sensor. The colour camera and mono pair can run at substantially higher resolutions and frame rates than the simulation was using, and the active stereo hardware is explicitly there to help with difficult low-texture scenes. Those hardware facts did not by themselves dictate how the simulation should be built, but they did make the original camera profile look too weak to tell us much.

The first response was to build a more OAK-D-like sensor assembly in Gazebo. The front sensor was reworked into a rig with:

- an RGB-like stream shaped more like the real front colour camera;
- separate left and right mono cameras on an OAK-like baseline;
- topic names and frame structure that could later be aligned more closely with the real rover.

On paper that looked sensible. In practice it exposed a different bottleneck. Gazebo could not sustain the image path cleanly enough for localisation to benefit. With the heavier camera configuration active, `/camera_front/image` fell to roughly `1.1 Hz` while `/camera_front/camera_info` was still around `8.2 Hz`. RTAB-Map responded exactly as one would expect: missing data warnings, bad pairings, and eventually `quality=0`.

That result was disappointing, but it was not useless. It answered a question that needed answering. The main issue was not simply that the old camera was too small and low-rate. The simulation itself could be pushed into a regime where the camera path became less usable, not more. A more realistic sensor profile was only useful if the simulated publication path stayed coherent under load.

## The synchronisation pass

Because the original RGB-D logs had been full of pairing problems, the next change attacked synchronisation directly. The localisation stack was rewired to use `rtabmap_sync/rgbd_sync`, producing `/camera_front/rgbd_image`, and both `rgbd_odometry` and `rtabmap` were switched over to that composite topic. The RTAB-Map configuration was also tightened so that it used `subscribe_rgbd: true`, `subscribe_depth: false`, and `approx_sync: false` for the already-synchronised RGB-D input.

Architecturally that was cleaner than the original arrangement, and it matched RTAB-Map's intended usage much better. It also gave a clearer picture of where the remaining problem lived. RTAB-Map was now subscribed to the right thing, but the front image stream itself was still too sparse and irregular. The odometry node was subscribed correctly and still complained that it had not received data for several seconds at a time. In other words, the synchronisation fix was necessary but not sufficient. It removed one source of mess, but it did not conjure a healthy image stream into existence.

That distinction matters because it keeps the diagnosis honest. It would have been easy to say "sync was the problem" and stop there. The logs would not support that. Synchronisation was one problem. The simulated camera path under load was another.

## Why stereo became the next serious candidate

At this point the direction of travel was already shifting. The real hardware target is an OAK-D Pro, which is naturally a stereo-plus-IMU device. RTAB-Map itself supports stereo odometry as a first-class mode. The RGB-D path in sim had already looked fragile. The obvious move was to stop treating RGB-D odometry as the natural end state and try stereo instead.

That was not a guess. Upstream RTAB-Map examples support it directly. The Humble `stereo_outdoor_demo.launch.py` uses `stereo_sync`, `stereo_odometry`, and a single synced stereo packet, then feeds that into RTAB-Map with `subscribe_rgbd: True` and `approx_sync: False`. The RealSense stereo examples make the same basic point from a different angle. RTAB-Map is perfectly comfortable being driven from stereo imagery rather than RGB-D.

The simulation was therefore changed again. The front stereo pair became the active odometry path, `stereo_sync` was introduced, and `stereo_odometry` took over from `rgbd_odometry`. One practical nuisance appeared straight away: Gazebo was not reliably publishing `CameraInfo` for the stereo cameras in a way the stack could use. A small helper node was added to synthesise left and right `CameraInfo` messages from the known sensor geometry so that the stereo pipeline could run. That is not elegant, but it is not an invented trick either. Gazebo and `ros_gz` have a documented history of awkward `CameraInfo` publication behaviour, including cases where camera info availability is tied to GUI subscriptions rather than headless use.

## First stereo result: plainly better, still not good enough

The stereo run finally produced a change in behaviour that felt qualitatively different rather than merely cosmetic.

Before teleop, `stereo_odometry` settled into a healthy range, with quality values around `246-440` and delays roughly `0.08-0.25 s`. During the later, more informative manual run, the odometry stayed in a respectable band for a substantial period, mostly around `354-378`, with a brief peak at `440`. The first captured teleop command in that run was at wall time `1773348425.781`, with `linear.x=0.500`. The last captured teleop command was at `1773348477.080`.

The crucial difference from the earlier RGB-D runs was that the front-end did not immediately fall apart under ordinary motion. The rover was driven for roughly fifty seconds with straight segments and repeated `angular.z = +/-1.0` turns before the odometry finally collapsed. When it did fail, the failure still looked hard rather than graceful. Around wall time `1773348481.121`, `stereo_odometry` dropped to `quality=0`. From there on it repeated the familiar complaints:

- `Registration failed: Not enough inliers 0/15`
- matches in the low twenties to low thirties;
- `quality=0`;
- no meaningful recovery during the captured window.

The timing tells the story well enough. The major dropout happened about `55.3` seconds after teleop began, and about `4.0` seconds after the last command that was captured. That makes it look less like a single catastrophic keypress and more like the system degrading over a period of motion until it could no longer maintain geometric consistency.

That is still a failure, but it is not the same failure as before. Stereo made the stack more tolerant. The question stopped being "why does the image pairing explode almost immediately?" and became "why does the stereo front-end eventually lose enough geometric consistency that it cannot recover?" That is a much more useful question to have.

## What the failure looks like now

The old RGB-D path failed like a weakly glued sensory pipeline. The stereo path fails more like a front-end that cannot sustain reliable geometry under the motion and scene conditions it is given. The recurring `Not enough inliers 0/15` line is the giveaway. Matches still exist. The front-end is not blind. It simply cannot produce enough consistent inliers to estimate motion.

That shifts suspicion towards a tighter cluster of causes:

- frame timing and latency under load;
- calibration quality, including the trustworthiness of the synthetic `CameraInfo`;
- scene texture and motion blur;
- lack of explicit odometry-health handling when the front-end begins to degrade.

That list is much closer to the second opinion that was requested later, and it is also much more consistent with the public codebases that were inspected afterwards.

## What the public Lunabotics and rover repos actually do

The second-opinion summary suggested that other teams do not build their autonomy stack on blind faith in one visual odometry node. That sounded plausible, but it needed checking. So the relevant repos were cloned into a temporary `research/` directory and read directly.

### Purdue

Purdue's Lunabotics repo was the cleanest confirmation that practical teams plan for odometry loss rather than pretending it will not happen.

In `lunabot_bringup/launch/robot.launch`, Purdue launch RTAB-Map `rgbd_odometry` and explicitly set `Odom/ResetCountdown` to `1`. That is not an academic flourish. It is a deliberate instruction to reset odometry after loss. The same launch path also makes room for a simulation fallback. In `lunabot_slam/scripts/sim_odom.py`, simulated odometry is republished into the RTAB-Map odometry topic when `odom_from_sim` is enabled.

That combination says a lot. Purdue are not treating visual odometry as a thing that either works forever or makes the whole stack invalid. They are treating it as something that can fail and needs a fallback story.

### College of DuPage

The College of DuPage repo was arguably the strongest structural lesson. Their stack separates localisation from mapping in a way that feels very deliberate.

`pointlio_launch.py` launches Point-LIO, then remaps its odometry output into a UKF. `ukf_params.yaml` fuses that odometry in the filter. RTAB-Map appears elsewhere, in `mapping_launch.py`, where `rgbd_sync_front` and `rgbd_sync_back` are used to feed a multi-camera RTAB-Map mapping node. In other words, RTAB-Map is present, but it is not carrying the full burden of local odometry.

That matters because it gives a real, public example of a Lunabotics team doing exactly what the high-level diagnosis suggested: using one subsystem for mapping and another for localisation.

### GOFIRST

GOFIRST are different again, but in a way that is still useful. Their stack leans heavily on NVIDIA Isaac ROS and a ZED camera. `isaac_launch.py` pulls together Gazebo, Isaac launch files, Nav2, RViz, AprilTag, and point-cloud generation. Their `zed2i.launch.py` and camera config are unapologetically stereo-first and GPU-first. The AprilTag path is not used to prop up local odometry every frame. Instead, `calibrate_field_coordinate_server.py` uses AprilTag to reset and align the global field frame when the robot finds the tag.

That is not a drop-in model for this rover, because the hardware and compute constraints differ. It is still revealing. The team with the most obviously performance-oriented stack are using stereo plus GPU acceleration for local perception and treating AprilTag as a global correction or field alignment tool, not as a crutch for weak local odometry.

## What OpenVINS adds to the picture

OpenVINS was the most important non-team repo to inspect because it is the strongest obvious candidate for a CPU-friendly stereo-inertial path.

The repo is not an abandoned research artefact. It has ROS 2 build support, a ROS 2 launch file in `ov_msckf/launch/subscribe.launch.py`, stereo support, IMU support, and detailed documentation. More importantly, the documentation keeps returning to two themes that match the trouble in this rover stack uncomfortably well: calibration quality and camera-IMU timing.

The calibration guide is blunt about this. Small timestamp errors between the camera and IMU can degrade performance very quickly during dynamic motion. The guide pushes high frame rate, sensible exposure, Kalibr-based camera and camera-IMU calibration, and proper inertial noise calibration. The sample RealSense D455 config is equally revealing. It assumes an explicit `timeshift_cam_imu`, a calibrated `T_cam_imu`, explicit IMU noise parameters, and tracking tuned around stereo and inertial data rather than a standalone RGB-D front-end.

That does not prove OpenVINS will outperform RTAB-Map stereo on this rover. It does mean that if the localisation problem really is moving from "image pairing trouble" to "timing, calibration, and geometric consistency under motion", then OpenVINS is aimed squarely at that class of problem.

There is one practical catch that should not be glossed over. OpenVINS is GPL-3 licensed. That is not automatically disqualifying, but it does need to be noticed before it is absorbed casually into a broader codebase.

## Why Isaac ROS still matters, but not as the baseline

Isaac ROS Visual SLAM remains relevant, but not as the first thing to implement. The GOFIRST repo and NVIDIA's own documentation both make it clear why teams like it. On supported hardware, the performance ceiling is higher, and the stereo-inertial story is strong.

The problem is not technical weakness. The problem is portability. Some development machines in this project do not have NVIDIA GPUs. That makes Isaac ROS a bad choice for the universal default. It still makes sense as a later performance branch or competition profile, where the machine is known and controlled. It does not make sense as the path that everything else should be forced through now.

## What now looks sound, and what still looks suspect

There are a few choices that now look plainly right.

The shift from RTAB-Map RGB-D odometry to stereo odometry was right. The real hardware points that way, the upstream RTAB-Map examples support it directly, and the rover's own test results improved when the switch was made.

Keeping the dual EKF structure also still looks right in principle. A local continuous filter and a separate global correction path remain a sensible shape for the stack, especially once AprilTag is eventually usable as a global anchor.

What still looks suspect is mostly upstream of the global architecture. The simulated stereo path still has more latency and fragility than it should. The synthetic `CameraInfo` publisher is a practical workaround, but it is not something to become complacent about. The odometry stack still lacks a proper health and recovery story. When the front-end degrades, the current system observes that fact but does not yet manage it gracefully.

That last point is the part that seems easiest to miss. Public codebases keep showing the same habit: when odometry can fail, teams design for failure. They reset, they reinitialise, they fall back, or they separate local odometry from mapping altogether. The current stack still needs that mentality baked into it.

## Recommended path forward

The next branch should not be a leap into a completely new architecture. It should harden the current stereo RTAB-Map path enough that tests become trustworthy and repeatable.

That hardening work should include:

- cleaner stereo plumbing, ideally closer to RTAB-Map's direct stereo conventions where possible;
- better telemetry on frame timing, queueing, inlier counts, and odometry-quality state transitions;
- explicit odometry-health thresholds so the rest of the stack knows when visual odometry is healthy, degraded, or lost;
- reset and recovery behaviour rather than an unstructured wait for the front-end to resurrect itself.

That branch should be judged by measurements, not by feel. The useful numbers are now fairly obvious:

- time to first degradation under teleop;
- drift per metre driven;
- number of front-end dropouts per run;
- recovery time after dropout;
- frame delay and dropped-frame behaviour during turns and collisions.

In parallel, an OpenVINS evaluation branch now looks justified. Not because RTAB-Map stereo has been disproved, but because the evidence is good enough to say the project needs a proper CPU-friendly alternative odometry backend in reserve. OpenVINS is the cleanest candidate that has emerged from the research so far.

Isaac ROS should remain the later branch for NVIDIA-equipped systems. There is no need to discard it. There is just no reason to force it to carry the whole project before the CPU-friendly baseline is sorted.

## Recommended branch structure

If the work is split sensibly, the branch plan is almost writing itself:

- `fix/rtabmap-stereo-hardening`
- `feat/openvins-evaluation`
- `feat/isaac-vslam-profile`

The order matters. The RTAB-Map stereo hardening branch comes first because it improves the current baseline and gives cleaner telemetry. OpenVINS then becomes a fairer comparison rather than a knee-jerk replacement. Isaac ROS comes afterwards as the high-performance branch once the non-NVIDIA path is no longer carrying unresolved basics.

## Evidence trail inside this repository

The work summarised here was not done abstractly. The relevant local code and experiments touched the following areas:

- `src/lunabot_description/urdf/lunabot.urdf.xacro`
- `src/lunabot_simulation/launch/moon_yard.launch.py`
- `src/lunabot_localisation/config/rtabmap.yaml`
- `src/lunabot_localisation/launch/localisation.launch.py`
- `src/lunabot_localisation/lunabot_localisation/stereo_camera_info_publisher.py`

The temporary external code inspection was carried out in the following cloned directories:

- `research/purdue_lunabotics`
- `research/lunabot_ros_cod`
- `research/gofirst_lunabotics`
- `research/open_vins`

Representative inspected files included:

- `research/purdue_lunabotics/lunabot_bringup/launch/robot.launch`
- `research/purdue_lunabotics/lunabot_slam/scripts/sim_odom.py`
- `research/lunabot_ros_cod/lunabot_bringup/launch/pointlio_launch.py`
- `research/lunabot_ros_cod/lunabot_bringup/launch/mapping_launch.py`
- `research/lunabot_ros_cod/lunabot_config/params/robot_localization/ukf_params.yaml`
- `research/gofirst_lunabotics/src/isaac_ros/isaac_ros_launch/launch/isaac_launch.py`
- `research/gofirst_lunabotics/src/isaac_ros/isaac_ros_launch/launch/zed2i.launch.py`
- `research/gofirst_lunabotics/src/rovr_control/rovr_control/calibrate_field_coordinate_server.py`
- `research/open_vins/ReadMe.md`
- `research/open_vins/docs/gs-calibration.dox`
- `research/open_vins/ov_msckf/launch/subscribe.launch.py`
- `research/open_vins/config/rs_d455/estimator_config.yaml`

## Decision diagram

```mermaid
flowchart TD
    A[Original RTAB-Map RGB-D odometry] --> B[Observed drift and hard loss]
    B --> C[Investigated sync and camera limits]
    C --> D[Tried more OAK-D-like Gazebo camera]
    D --> E[Image path became too sparse and unstable]
    E --> F[Cleaned up RGB-D sync path]
    F --> G[Architecture improved but upstream stream still weak]
    G --> H[Switched to stereo odometry]
    H --> I[Much longer healthy run before failure]
    I --> J[Still ends in zero-inlier collapse]
    J --> K[Inspect public rover/team code]
    K --> L[Consensus: design for failure, separate mapping from core odom when needed]
    L --> M[Next branch: RTAB-Map stereo hardening]
    L --> N[Parallel branch: OpenVINS evaluation]
    L --> O[Later branch: Isaac ROS profile]
```

## What this entry is really saying

The main lesson is not that RTAB-Map is bad, nor that stereo is a silver bullet, nor that every team with a GPU has solved something the rest have missed. The lesson is that the rover is now beyond the stage where it makes sense to hope one more camera tweak will make the problem disappear.

The evidence is strong enough to be more disciplined than that. Stereo is the right local direction. RTAB-Map is still a legitimate part of the stack. Recovery and health management need to be treated as design requirements. Public Lunabotics code strongly suggests that robust systems separate concerns and plan for odometry loss rather than treating it as an embarrassment. That is where this rover stack now needs to go.

## Sources

### Previous internal research

- [Research-RTAB-Map-VIO-Crash-Drift-and-AprilTag-Detectability](Research-RTAB-Map-VIO-Crash-Drift-and-AprilTag-Detectability)

### Upstream RTAB-Map and ROS references

- RTAB-Map Humble stereo outdoor demo: `/opt/ros/humble/share/rtabmap_demos/launch/stereo_outdoor_demo.launch.py`
- RTAB-Map generic ROS 2 launch: `/opt/ros/humble/share/rtabmap_launch/launch/rtabmap.launch.py`
- RTAB-Map RealSense stereo example: `/opt/ros/humble/share/rtabmap_examples/launch/realsense_d435i_stereo.launch.py`
- RTAB-Map `rgbd_odometry` source:
  http://docs.ros.org/en/noetic/api/rtabmap_odom/html/rgbd__odometry_8cpp_source.html
- RTAB-Map forum, "Not enough inliers, no odometry is provided":
  http://official-rtab-map-forum.206.s1.nabble.com/Not-enough-inliers-no-odometry-is-provided-td8280.html
- RTAB-Map forum, odometry reset:
  http://official-rtab-map-forum.206.s1.nabble.com/rtabmap-ros-odometry-reset-td4633.html
- RTAB-Map ROS issue on pre-synchronised RGB-D usage:
  https://github.com/introlab/rtabmap_ros/issues/824

### Gazebo and bridge behaviour

- Gazebo `RgbdCameraSensor` API:
  https://gazebosim.org/api/sensors/10/classgz_1_1sensors_1_1RgbdCameraSensor.html
- Gazebo ROS 2 integration docs:
  https://gazebosim.org/docs/harmonic/ros2_integration/
- `ros_gz` issue on missing or awkward `CameraInfo` publication:
  https://github.com/gazebosim/ros_gz/issues/346

### OAK-D Pro and Luxonis references

- OAK-D Pro product page:
  https://docs.luxonis.com/hardware/products/OAK-D%20Pro
- Luxonis image quality guidance:
  https://docs.luxonis.com/hardware/platform/sensors/image-quality
- Luxonis optimisation guidance:
  https://docs.luxonis.com/software/depthai/optimizing
- Luxonis ROS driver docs:
  https://docs.luxonis.com/software-v3/depthai/ros/driver/

### Team and project repos inspected directly

- Purdue Lunabotics:
  https://github.com/PurdueLunabotics/purdue_lunabotics
- College of DuPage Lunabotics:
  https://github.com/College-of-DuPage-Lunabotics/lunabot_ros
- GOFIRST Robotics Lunabotics:
  https://github.com/GOFIRST-Robotics/Lunabotics
- OpenVINS:
  https://github.com/rpng/open_vins
- ORB-SLAM3:
  https://github.com/UZ-SLAMLab/ORB_SLAM3
- Isaac ROS Visual SLAM docs:
  https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_visual_slam/index.html

### Competition context

- UK Lunabotics rulebook:
  https://uklunabotics.co.uk/Lunabotics/UKLunabotics_RuleBook_v0.3_20_10_2025.pdf
