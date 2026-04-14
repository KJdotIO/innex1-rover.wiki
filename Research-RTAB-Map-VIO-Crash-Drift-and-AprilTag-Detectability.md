# RTAB-Map VIO Crash Drift and AprilTag Detectability

> **Historical snapshot.** This page records an early simulation investigation. RTAB-Map is now part of the active localisation pipeline (owning `map->odom` via SLAM), not just a VO experiment. Refer to [[Localisation]] for the current architecture.

## Scope

This note covers one simulation session in which the Lunabotics rover simulation and navigation stack were brought up, RTAB-Map visual odometry was monitored live during manual teleoperation, and the resulting ROS logs were reviewed afterwards. It also folds in follow-up research on two questions that came directly out of the run: how to make RTAB-Map RGB-D odometry less fragile, and how to make the global AprilTag anchor actually usable in simulation.

The account is intentionally a little forensic. The point is not just to say that odometry failed. The point is to pin down when it failed, what the logs looked like at the time, what was already unhealthy in the pipeline before the crash, and what the outside literature suggests doing next.

## Executive summary

The short version is simple enough. RTAB-Map visual odometry was healthy before the impact and then failed abruptly after the rover hit a rock. There was no slow decline beforehand. The logs show a clean break from a stable regime, with quality values in the high four hundreds, into a persistent zero-quality state with registration failure.

The AprilTag anchor did not pull the rover back into a sane state afterwards, which is not surprising in hindsight. The tag looked tiny and blurry in the camera image. The rough live estimate was that it occupied something like ten pixels across during one of the attempted approaches. That is not a serious operating point for dependable acquisition.

There was also a background weakness running through the whole session: RGB and depth synchronisation were poor. The RTAB-Map odometry node repeatedly warned about RGB/depth timestamp differences between 0.1 s and 0.3 s, while the node's own guidance points towards `approx_sync_max_interval` values below 0.02 s or exact synchronisation when the streams ought to line up. That is not log spam to be ignored. It is a real fault, and it likely made the system much easier to break.

## Test context

The standard simulation and navigation bring-up path from this repository was used:

- `ros2 launch lunabot_simulation moon_yard.launch.py`
- `ros2 launch lunabot_bringup navigation.launch.py`

The navigation launch brought up RTAB-Map RGB-D odometry, the local and global EKFs, RTAB-Map SLAM, the AprilTag node, and Nav2.

An ad hoc live monitor was also attached to watch:

- `/cmd_vel`
- `/odom`
- `/visual_odometry`
- `/odometry/filtered`
- `/odom_info`

That live monitor was useful because it tied motion commands to odometry health in real time. It also had a bug in its `MOTION_STOP` print path and crashed when the rover stopped. That did not affect the launch stack itself, but it does mean the strongest command correlation is around the onset of failure rather than the full teleop session.

## Bring-up observations

The rover spawned correctly in simulation. The Gazebo-side bridge for `/cmd_vel`, `/odom`, `/imu/data_raw`, and the front camera topics was established as expected. The localisation stack came up and RTAB-Map began producing odometry.

There were, however, two notable non-VIO issues during bring-up:

First, `hazard_detection` died immediately because `open3d` was not available. This did not directly invalidate the odometry experiment, but it did mean the hazard pipeline was not protecting the vehicle from collisions. That matters here because the failure event was collision-associated.

Second, `bt_navigator` failed to activate because the configured behaviour tree XML attempted to remap a port named `error_code_id` on `ComputePathToPose`, but that port was not present in the node manifest. This meant Nav2 bring-up was incomplete. Again, this did not block manual teleoperation and VIO testing, but it is operationally relevant and worth recording.

## High-level outcome

The run falls into two regimes:

1. A pre-impact regime in which RTAB-Map odometry was stable and credible.
2. A post-impact regime in which RTAB-Map odometry collapsed and stayed collapsed.

The logs support that split very cleanly.

## Quantitative summary

From `/tmp/ros_logs/rgbd_odometry_12017_1773338397234.log`, the session yielded 1,110 odometry quality samples and 567 RGB/depth synchronisation warnings.

For the pre-impact window, defined here as `1773338472.0 <= t < 1773338573.93`, there were 138 odometry samples with the following statistics:

| Metric | Value |
| --- | --- |
| Quality sample count | 138 |
| Quality minimum | 446 |
| Quality maximum | 494 |
| Quality mean | 484.478 |
| Maximum translational standard deviation | 0.007653 m |
| Maximum rotational standard deviation | 0.069281 rad |
| Mean update time | 0.0952 s |
| Mean reported delay | 0.1881 s |
| Maximum reported delay | 0.458 s |

For the post-impact window, defined here as `t >= 1773338573.93`, there were 874 odometry samples with the following statistics:

| Metric | Value |
| --- | --- |
| Quality sample count | 874 |
| Quality minimum | 0 |
| Quality maximum | 0 |
| Quality mean | 0 |
| Mean update time | 0.1304 s |
| Mean reported delay | 0.2101 s |
| Maximum reported delay | 0.508 s |

The most important result is not subtle: after the failure point, RTAB-Map odometry quality stayed at zero for every sampled post-impact message in the extracted window.

`/tmp/ros_logs/rtabmap_12025_1773338397374.log` provides the following RTAB-Map processing summaries:

| Window | Samples | Mean RTAB-Map processing time | Max RTAB-Map processing time | Mean delay | Max delay | Local map progression |
| --- | --- | --- | --- | --- | --- | --- |
| Pre-impact | 63 | 0.1376 s | 0.2060 s | 0.4071 s | 1.0400 s | 1 -> 2 |
| Post-impact | 383 | 0.2301 s | 0.6787 s | 0.4112 s | 1.2600 s | 3 -> 36 |

Two things stand out here. RTAB-Map kept running after odometry loss rather than crashing outright. Its processing burden also increased after the failure, which fits a system that is still trying to build or reconcile maps while the odometry front-end is no longer producing valid motion estimates.

## Detailed timeline

The sequence of events is best understood as a time series.

```mermaid
sequenceDiagram
    participant Sim as Simulation
    participant VO as rgbd_odometry
    participant Mon as Live monitor
    participant Op as Operator
    participant Tag as AprilTag path

    Sim->>VO: Camera, depth, odom, and IMU topics active
    VO-->>Mon: Stable odometry at rest
    Mon-->>Op: Baseline healthy, lost=false
    Op->>Sim: Manual teleop begins
    Mon-->>Op: First non-zero /cmd_vel observed at 1773338571.190s
    VO-->>Mon: Quality still healthy immediately after motion start
    Op->>Sim: Rover collides with rock
    VO-->>Mon: lost=true, inliers collapse to 0
    VO-->>Mon: quality drops to 0 and remains there
    Op->>Sim: Continued teleop commands
    Tag-->>Sim: Attempted AprilTag-based recovery path
    Tag-->>Op: Tag remains too small / blurry for dependable correction
```

The most important timestamps are:

- `1773338571.190 s`: first non-zero `/cmd_vel` observed by the live monitor, specifically `lin=(0.500,0.000,0.000)` and `ang=(0.000,0.000,-1.000)`.
- `1773338573.930 s`: `rgbd_odometry` log reports `Odom: quality=0`.
- `1773338573.959 s`: the live monitor reports `WARN_VIO lost=True inliers=0 matches=41 features=805 pos_cov=1.000000 rot_cov=1.000000`.
- `1773338574.685 s`: the monitor summary confirms `lost=True inliers=0 matches=51 features=876`.
- `1773338580.184 s`: further non-zero commands are still being sent, but the monitor continues to report `lost=True`.
- `1773338583.993 s`: the live monitor sees a zero command and then crashes because of its own `NameError` in the stop-report path.

The key point is that the transition to failure occurred about 2.74 s after the first recorded non-zero command. That is consistent with the operator's own recollection that the severe drift began after striking a rock rather than at teleop onset.

## Baseline odometry behaviour before the impact

Before the failure, RTAB-Map odometry was not merely "working"; it was working in a quantitatively strong regime.

Representative lines from the odometry log include:

- `1773338570.772`: `quality=483`, `std dev=0.001686 m | 0.050171 rad`, `delay=0.104 s`
- `1773338485.954`: `quality=488`, `std dev=0.001169 m | 0.043116 rad`, `delay=0.134 s`
- `1773338487.962`: `quality=485`, `std dev=0.001054 m | 0.036256 rad`, `delay=0.112 s`

These are not the numbers of a front-end hanging on by a thread. Right before the event, the VIO front-end still had a healthy inlier set, acceptable latency, and low estimated uncertainty.

The live monitor told the same story. At `1773338472.984 s` it reported `ODOM_INFO_READY lost=False inliers=484 matches=537 features=885`. Subsequent summaries up to the motion onset stayed in the same band, with inliers in the high four hundreds and `lost=False`.

## Failure onset and persistence after the impact

The onset of failure is unusually crisp in the logs.

Immediately before collapse:

- `1773338570.772`: `quality=483`
- `1773338573.687`: synchronisation warning with `diff=0.100000 s`

Immediately after:

- `1773338573.930`: `quality=0`
- `1773338574.199`: `quality=0`
- `1773338575.219`: `quality=0`
- `1773338577.387`: `quality=0`
- `1773338579.027`: `quality=0`
- `1773338580.839`: `quality=0`

This pattern continues for hundreds of subsequent samples.

The live monitor adds useful meaning to the raw quality collapse. It recorded the front-end as `lost=True` with zero inliers and covariance values saturating to `1.0`. This was not a slide into mediocre tracking. It was a hard failure of visual registration.

Later in the session, the odometry node also emitted repeated registration warnings of the form:

- `Registration failed: "Not enough inliers 0/15 (matches=26) between 0 and 0"`
- `Registration failed: "Not enough inliers 0/15 (matches=30) between 0 and 0"`
- `Registration failed: "Not enough inliers 0/15 (matches=37) between 0 and 0"`

Those warnings are exactly aligned with the monitor's `lost=True` state and with the persistent `quality=0` regime.

## Synchronisation was poor throughout the run

This is the background issue that should not be waved away.

The odometry log reported 567 RGB/depth synchronisation warnings in the full run. Representative warnings include:

- `diff=0.100000 s`
- `diff=0.200000 s`
- `diff=0.300000 s`

These are not rare outliers. They are a recurring characteristic of the data path.

The AprilTag node independently reported severe image/camera-info synchronisation weakness, for example:

- image messages received: 2
- camera info messages received: 8 or 9
- synchronised pairs: 1 or 2

That pattern repeated continuously. So the front camera path was not simply a little noisy. It was structurally mismatched.

The implication matters. Even if the collision triggered the visible collapse, the system was already running on a weak sensory foundation. The rock impact does not look like the whole cause. It looks like the event that pushed a compromised RGB-D pipeline past its tolerance.

## Nav2 and hazard side conditions

The surrounding system state matters here, even though the main purpose of the run was VIO validation.

`hazard_detection` died during bring-up because `open3d` was not installed. The launch log records that the process started and then died with exit code 1. In the live terminal output, the import failure was explicit: `ModuleNotFoundError: No module named 'open3d'`.

Separately, `bt_navigator` failed to activate. The lifecycle manager log records:

- `Failed to change state for node: bt_navigator`
- `Failed to bring up all requested nodes. Aborting bringup.`

The `bt_navigator` log explains why:

- `Exception when loading BT: Possible typo? In the XML, you tried to remap port "error_code_id" in node [ComputePathToPose / ComputePathToPose], but the manifest of this node does not contain a port with this name.`

These two faults matter for more than housekeeping reasons. A dead hazard detector makes collision more likely during manual testing, and an incomplete Nav2 bring-up makes any autonomous recovery story weaker than it should be.

## Failure chain

The evidence supports the following interpretation.

```mermaid
flowchart TD
    A[Front camera pipeline] --> B[Persistent RGB/depth and image/camera_info desynchronisation]
    B --> C[Reduced robustness of feature-to-depth association]
    C --> D[RTAB-Map odometry remains healthy but less resilient than it should be]
    D --> E[Collision or abrupt viewpoint change at rock]
    E --> F[Inliers collapse to zero]
    F --> G[RTAB-Map reports lost=True and quality=0]
    G --> H[Filtered odometry can no longer trust visual updates]
    H --> I[Observed drift grows dramatically]
    I --> J[Global recovery would need AprilTag correction]
    J --> K[AprilTag appears too small and blurry to serve as a dependable anchor]
    K --> L[No practical global correction during the run]
```

This is still an interpretation rather than a proof, because there is no ground-truth trajectory in this note and no frame-by-frame replay attached to it. Even so, the chain of evidence is strong:

- the odometry was healthy before motion-induced disturbance;
- the synchronisation issues were real and persistent;
- the collapse coincided with the motion segment in which the operator reported the collision;
- the collapse was marked by zero inliers and zero quality rather than mere drift;
- the global anchor did not appear usable afterwards.

## AprilTag observations

After the crash, the operator tried to drive back towards the AprilTag. The plain-language assessment was that the tag looked blurry and too small to be useful. That sounds right.

There is no pixel-accurate image measurement in the logs, so the claim that it was "about ten pixels" remains an estimate rather than a logged fact. Even so, it is hard to imagine a setup at that apparent size being dependable for initial detection and pose estimation, especially on a moving rover camera with imperfect synchronisation and visible blur.

That shifts the AprilTag problem out of the realm of fine tuning. This looks more like a geometry and observability problem. The tag needs to be physically larger, closer, more fronto-parallel during acquisition, or viewed through a camera setup that gives it far more image support.

## External research findings

After the live test, the follow-up research focused on RTAB-Map RGB-D odometry robustness and AprilTag detectability.

### RTAB-Map findings

The RTAB-Map `rgbd_odometry` source code exposes `approx_sync` and `approx_sync_max_interval`. The implementation explicitly logs the configured `approx_sync_max_interval`, and if it is non-zero the synchroniser uses it as the maximum allowed interval between input messages. That matters because the runtime warnings in this session were not abstract advice. They point straight at a parameter that can be tightened.

The RTAB-Map forum discussion on "Not enough inliers, no odometry is provided" is directly relevant. Mathieu Labbe explains that matches are descriptor correspondences, while inliers are the subset that survive RANSAC and are actually used to estimate pose. He also points out that sparse or poor depth can produce many matches but still leave too few valid 3D points for pose estimation. That explanation fits this failure signature very neatly: the system later reported non-zero matches but zero inliers.

Another RTAB-Map forum discussion on odometry reset is useful for recovery planning. Labbe states that `/reset_odometry` resets odom to zero, `/reset_odom_to_pose` can reset odom to a chosen pose, and `Odom/ResetCountdown=1` can reset odom automatically after loss. He also stresses that planning should use the `map` frame rather than assuming `odom` remains globally stable.

Taken together, those sources point in a fairly direct direction. The current synchronisation regime looks too permissive. The failure mode seen in this run matches the class of failures RTAB-Map maintainers describe when depth support and geometric consistency are weak. Recovery after loss also needs to be designed into the stack, not improvised when things have already gone wrong.

### AprilTag findings

The official AprilTag repository states that AprilTag 3 improved detection of small tags compared with AprilTag 2, but it also makes the speed-versus-distance trade explicit: `quad_decimate` reduces computation at the cost of distance performance. The README is clear on the tuning point. If better long-range detection is needed, `quad_decimate` should be reduced, potentially to `1`, and the debug pipeline should be used to confirm that the tag border is being picked up as a quadrilateral.

The same README recommends `tagStandard41h12` for most applications and explains how physical tag size should be measured for pose estimation. That may matter later if the family choice is revisited, although the immediate problem is much simpler than that. The tag needs to be bigger.

The paper "Analysis and Improvements in AprilTag Based State Estimation" reinforces the geometry side of the problem. Distance and viewing angle both degrade accuracy, and accuracy is best when the camera points towards the centre of the tag. Put bluntly, a tiny blurred tag seen at an awkward angle is asking for trouble.

The AprilTag path therefore needs at least three changes:

- a substantially larger simulated tag;
- a camera view in which the tag occupies many more pixels during acquisition;
- detector tuning that does not sacrifice small-tag distance performance for speed.

## Recommended next steps

The changes below should be prioritised in roughly this order.

### 1. Fix synchronisation first

This is the most urgent action because it affects both the RTAB-Map odometry path and the AprilTag path.

Either:

- switch the front camera path to a pre-synchronised `rgbd_sync` or `rgbd_image` workflow and feed RTAB-Map the already-synchronised composite topic; or
- keep the existing topic remaps but set a strict `approx_sync_max_interval`, on the order of `0.01 s` to `0.02 s`, and reject bad pairs rather than allowing them through.

The current warnings suggest that the effective interval being accepted is far too wide for robust operation.

### 2. Add explicit VIO-loss recovery

RTAB-Map loss should not be a permanent dead end in simulation or in the field.

The obvious candidates are:

- using `Odom/ResetCountdown=1` for automatic reset after loss;
- exposing and testing `/reset_odometry` or `/reset_odom_to_pose`;
- ensuring higher-level planning and state estimation consume the `map` frame rather than trusting `odom` to remain globally meaningful.

### 3. Improve the visual environment for odometry

This point is partly inference, but it is strong inference. Low-texture terrain and weak depth support make inlier collapse more likely.

In simulation, the obvious tests are:

- more visible texture on the regolith surface;
- higher front camera resolution;
- reduced blur or motion-induced smear;
- camera mounting or collision behaviour that does not generate abrupt invalid frames when the rover strikes an obstacle.

### 4. Make the AprilTag obviously visible, not marginally visible

The tag should be enlarged aggressively rather than cautiously. The present setup looks below the threshold for reliable acquisition.

It is also worth testing:

- lower `quad_decimate` for AprilTag detection;
- more favourable tag placement and approach geometry;
- potentially narrowing the front camera field of view if that better suits start-zone beacon use.

### 5. Restore the hazard pipeline and BT bring-up

These are not the core VIO fault, but they make repeatable autonomy testing harder than it needs to be.

That means:

- install or vendor the required `open3d` dependency so `hazard_detection` actually runs;
- fix the behaviour tree XML and `bt_navigator` port remap mismatch so Nav2 reaches a valid active state.

## What happened, in one paragraph

The rover entered teleop with an RGB-D odometry pipeline that was working, but not with much margin. The collision with the rock then introduced the sort of abrupt viewpoint and geometric disturbance that exposes that kind of fragility. RTAB-Map's inliers collapsed to zero, odometry quality fell to zero and stayed there, and the system never regained a reliable global anchor because the AprilTag was too small and too blurred to work as a dependable recovery target.

## Sources

### Internal sources

- ROS launch and node logs captured under `/tmp/ros_logs` during the simulation session on 12 March 2026.
- Live terminal monitoring of `/cmd_vel`, `/odom_info`, `/visual_odometry`, and `/odometry/filtered` during the same session.

### External sources

- RTAB-Map RGB-D odometry source and synchronisation parameters: <http://docs.ros.org/en/noetic/api/rtabmap_odom/html/rgbd__odometry_8cpp_source.html>
- RTAB-Map forum, "Not enough inliers, no odometry is provided": <http://official-rtab-map-forum.206.s1.nabble.com/Not-enough-inliers-no-odometry-is-provided-td8280.html>
- RTAB-Map forum, "rtabmap_ros odometry reset": <http://official-rtab-map-forum.206.s1.nabble.com/rtabmap-ros-odometry-reset-td4633.html>
- RTAB-Map ROS issue discussing use of pre-synchronised RGB-D topics: <https://github.com/introlab/rtabmap_ros/issues/824>
- AprilTag 3 official repository and detector tuning guidance: <https://github.com/AprilRobotics/apriltag>
- AprilTag issue on `quad_decimate` and missing smaller or farther tags: <https://github.com/AprilRobotics/apriltag/issues/96>
- Abbas et al., "Analysis and Improvements in AprilTag Based State Estimation": <https://www.mdpi.com/1424-8220/19/24/5480>
- Mermaid documentation used for diagram syntax:
  - <https://mermaid.js.org/syntax/flowchart.html>
  - <https://mermaid.js.org/syntax/sequenceDiagram>

## Immediate follow-up

The next pass should tighten synchronisation in the localisation launch or RTAB-Map configuration, enlarge the simulated AprilTag and improve its acquisition geometry, then repeat the same teleop test with the live monitor fixed so the new run can be compared cleanly against the baseline recorded here.
