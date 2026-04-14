## Localisation

Localisation is the layer that answers the question: "Where is the rover right now?" It turns noisy motion estimates into a pose that Nav2, control, and the operator can trust.

For this project, localisation is not just a maths problem. It is tightly tied to the rulebook, the arena layout, and the fact that the rover will start from a random pose and random heading.

## Competition constraints

UK Lunabotics autonomy bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That means we cannot quietly treat the walls as free landmarks.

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

We do not rely on compass data. The rulebook is explicit about that, and the architecture should stay that way.

### AprilTag

AprilTag is the global anchor, not a decorative extra.

The practical use is simple:

- acquire the tag in the start zone
- estimate pose from a short, stable window of detections
- RTAB-Map uses the tag as a landmark to correct `map -> odom`
- travel using the corrected `map -> odom` relationship

It should be treated as a deliberate localisation event, not as an always-on magical truth source.

For June, the default detector input should be the front RGB image and matching camera info. If later testing shows the OAK mono stream is materially better for tag detection, we can swap that detector input without changing the rest of the localisation contract.

### RTAB-Map

RTAB-Map now owns `map→odom` and is part of the active localisation pipeline.

Its current roles are:

- publishing the `map→odom` TF correction
- consuming AprilTag landmarks for global anchoring
- map building on real hardware
- loop-closure support

## Start-zone localisation ritual

The robot starts in a random pose and heading. The rules allow limited teleop inside the start zone to localise before a travel or full-autonomy attempt.

That means localisation needs a very plain startup ritual:

1. Boot with local EKF already running from wheel odom + IMU.
2. Use a controlled scan, slow pivot, or small reposition inside the start zone.
3. Acquire the AprilTag board or beacon.
4. Accept pose only after a short stable detection window.
5. Declare autonomy only once the pose is good enough.

This should be scripted, timed, and boring. If it feels improvised, it is not ready.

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

That is why the baseline should favour a clear start ritual and a hard readiness gate over cleverness.

## What this means in practice

The current architecture is:

- trust wheel odom and IMU (via local EKF) for short-horizon continuity
- use RTAB-Map + AprilTag landmarks for global correction (`map→odom`)
- the local EKF publishes `/odometry/local`, which Nav2 and the rest of the stack consume

## Further reading

- [SoftwareArchitecture](SoftwareArchitecture)
- [Perception](Perception)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)
