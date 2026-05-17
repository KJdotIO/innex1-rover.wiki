## Localisation

Localisation is the layer that answers the question: "Where is the rover right now?" It turns noisy motion estimates into a pose that Nav2, control, and the operator can trust.

For this project, localisation is not just a maths problem. It is tightly tied to the rulebook, the arena layout, and the fact that the rover will start from a random pose and random heading.

## Competition constraints

UK Lunabotics autonomy bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That means we cannot quietly treat the walls as free landmarks.

The same rulebook-facing explanation should also say what we are not using: GPS, compass heading, ultrasonic proximity sensing, touch sensors for obstacle avoidance, or uploaded obstacle locations.

We are allowed a beacon or fiducial target at the designated start-zone mounting point. That is the one clear, rule-compliant global anchor in the whole arena, so the localisation design should assume this:

- drift is normal
- global anchors are rare
- start-zone alignment matters a lot

## Current localisation architecture

The localisation stack on `main` is:

- **Local EKF** for `odom -> base_footprint`, fed by wheel odom and IMU. Publishes `/odometry/local`.
- **RTAB-Map SLAM** owns `map -> odom`. It receives RGB-D streams and the local EKF odom, and uses AprilTag landmarks for global correction.
- **AprilTag board or beacon** as the primary global anchor, detected via `apriltag_ros`.

The global EKF has been removed. RTAB-Map handles the global correction that the global EKF previously provided.

## Current repo state

The repo on `main` now matches the architecture described above. The stereo visual odometry path and the global EKF have been removed. The live code path is:

- Local EKF fuses wheel odom + IMU → `/odometry/local`.
- RTAB-Map receives RGB-D + local odom → publishes `map→odom` TF.
- AprilTag detections feed into RTAB-Map as landmark corrections.

## Frames and ownership

We keep the standard ROS frame layout:

- `map -> odom -> base_footprint -> base_link`

Ownership is strict:

- **Local EKF** owns `odom -> base_footprint`.
- **RTAB-Map SLAM** owns `map -> odom`.
- **URDF / robot_state_publisher** owns the static transforms under `base_link`.

That split matters because it keeps local control smooth even when global correction arrives late or not at all.

## Sensor roles

### Wheel odometry

Wheel odometry is the continuous local motion backbone. It gives us usable short-horizon translation and turn rate, but it drifts on sand, especially during skid-steer turns.

Treat wheel odom as "smooth but drifting", not as ground truth.

### IMU

The IMU is the main relative heading source. It stabilises yaw and yaw rate when wheel odom gets imaginative.

We do not rely on compass data. The rulebook is explicit about that, and the architecture keeps magnetic heading out of the localisation path.

### AprilTag

AprilTag is the global anchor, not a decorative extra.

The practical use is simple:

- acquire the tag in the start zone
- estimate pose from a short, stable window of detections
- RTAB-Map uses the tag as a landmark to correct `map -> odom`
- travel using the corrected `map -> odom` relationship

Treat it as a deliberate localisation event with acceptance checks and rejection conditions.

For June, the default detector input should be the front RGB image and matching camera info. If later testing shows the OAK mono stream is materially better for tag detection, we can swap that detector input without changing the rest of the localisation contract.

### RTAB-Map

RTAB-Map now owns `map→odom` and is part of the active localisation pipeline.

Its current roles are:

- publishing the `map→odom` TF correction
- consuming AprilTag landmarks for global anchoring
- map building on real hardware
- loop-closure support

### Wall filtering, crop boxes, and masks

The wall rule affects localisation directly. If wall points reach RTAB-Map, LIO, or another scan-matching backend, the rover can end up using the wall as a landmark. That is not allowed.

A crop box is a 3D point-cloud filter. It removes or keeps points inside a spatial volume before the cloud reaches downstream consumers. For wall compliance, crop boxes are useful because they can remove known wall-region returns from LiDAR or depth-camera point clouds.

A mask is a broader idea. It may mean an image mask, a costmap filter, or a keepout zone. A planning mask can tell Nav2 that a region is off-limits, but it must not be treated as a feature for localisation.

The intended data flow is:

```mermaid
flowchart LR
    raw["Raw point cloud"]
    filter["Remove wall-region returns"]
    evidence["Legal terrain and obstacle evidence"]
    consumers["Localisation, LIO, and costmaps"]

    raw --> filter --> evidence --> consumers
```

Filtered-out wall data is absent. It is not a hidden landmark.

### LiDAR-inertial odometry plan

When the OS1-128 is mounted, LiDAR-inertial odometry becomes the preferred upgrade path for reducing drift. The Ouster gives dense 360 degree geometry, and its IMU helps estimate motion between scans.

LIO should be treated as a drift reducer, not as the only localisation foundation. The arena floor may be visually and geometrically sparse once wall returns are removed. The baseline still needs wheel odom, IMU, start-zone AprilTag anchoring, and health checks.

The planned split is:

- local EKF: smooth local motion from wheel odom and IMU;
- AprilTag: start-zone global anchor;
- RTAB-Map: active `map -> odom` correction and mapping path;
- future LIO: stronger drift control from legal LiDAR geometry.

The OS1-128 has a wide vertical field of view, but it is not a substitute for close-range camera coverage around the rover. Camera depth remains useful for near-field hazard checks and AprilTag detection. The final blind-zone and mounting assumptions need real rover measurements from mechanical before they are treated as fixed numbers.

## Start-zone localisation ritual

The robot starts in a random pose and heading. The rules allow limited teleop inside the start zone to localise before a travel or full-autonomy attempt.

That means localisation needs a very plain startup ritual:

1. Boot with local EKF already running from wheel odom + IMU.
2. Use a controlled scan, slow pivot, or small reposition inside the start zone.
3. Acquire the AprilTag board or beacon.
4. Accept pose only after a short stable detection window.
5. Declare autonomy only once the pose is good enough.

This should be scripted, timed, and repeatable. If it feels improvised, it is not ready.

The camera profile for that routine should be chosen for reliability rather than vanity. Front RGB around `1280x720` at `10-15 Hz` is a sensible starting point. Cranking the resolution because it looks impressive on paper is usually just a good way to waste compute.

## Data expectations

Localisation expects:

- valid TF for camera and IMU frames
- sensible covariances, not placeholders
- timestamps that line up well enough for fusion
- a tag geometry and camera mounting that are actually measurable on the real rover

If covariances are nonsense, the EKF will produce confident nonsense. It is very democratic about that.

## Failure modes that matter

The likely failures are not exotic:

- wheel slip during skid turns
- poor AprilTag view because the camera is too low, too narrow, dusty, or badly aimed
- overconfident tag fusion from a single noisy detection
- stale timestamps or bad camera calibration
- localisation starting before the tag lock is genuinely stable

That is why the baseline should favour a clear start ritual and a hard readiness gate.

## What this means in practice

The current architecture is:

- trust wheel odom and IMU (via local EKF) for short-horizon continuity
- use RTAB-Map + AprilTag landmarks for global correction (`map→odom`)
- the local EKF publishes `/odometry/local`, which Nav2 and the rest of the stack consume

## Related pages

- [SoftwareArchitecture](SoftwareArchitecture)
- [Perception](Perception)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)
- FAST-LIO paper: https://arxiv.org/abs/2010.08196
- FAST-LIO2 paper: https://arxiv.org/abs/2107.06829
