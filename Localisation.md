## Localisation

Localisation is the layer that answers the question: "Where is the rover right now?" It turns noisy motion estimates into a pose that Nav2, control, and the operator can trust.

For this project, localisation is not just a maths problem. It is tightly tied to the rulebook, the arena layout, and the fact that the rover will start from a random pose and random heading.

## Competition constraints

UK Lunabotics autonomy bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That means we cannot quietly treat the walls as free landmarks.

We are allowed a beacon or fiducial target at the designated start-zone mounting point. That is the one clear, rule-compliant global anchor in the whole arena, so the localisation design should assume this:

- drift is normal
- global anchors are rare
- start-zone alignment matters a lot

## June competition baseline

For June 2026, the agreed localisation baseline is:

- **Local EKF** for `odom -> base_footprint`, fed by wheel odom and IMU.
- **Global EKF** for `map -> odom`, corrected by AprilTag-derived `/tag_pose`.
- **AprilTag board or beacon** as the primary global anchor.
- **RTAB-Map** kept as an optional map-building and real-hardware experiment, not a hard dependency for competition travel.

This is not because visual odometry is useless in all cases. It is because the June baseline needs to survive limited testing time, weak simulation performance, and a handoff to the rest of the team.

## Current repo divergence

The repo on `main` still launches stereo visual odometry and fuses gated `/visual_odometry` into both EKFs. That is the live code path today, but it is not the agreed competition-first baseline.

So when you read code and wiki together, keep the distinction clear:

- `main` still reflects the older camera-fusion experiment.
- The competition baseline has moved toward wheel odom + IMU + AprilTag first.

## Frames and ownership

We keep the standard ROS frame layout:

- `map -> odom -> base_footprint -> base_link`

Ownership is strict:

- **Local EKF** owns `odom -> base_footprint`.
- **Global EKF** owns `map -> odom`.
- **URDF / robot_state_publisher** owns the static transforms under `base_link`.
- **RTAB-Map** does not own competition-critical TF in the baseline design.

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
- fuse that correction into the global EKF
- travel using the corrected `map -> odom` relationship

It should be treated as a deliberate localisation event, not as an always-on magical truth source.

For June, the default detector input should be the front RGB image and matching camera info. If later testing shows the OAK mono stream is materially better for tag detection, we can swap that detector input without changing the rest of the localisation contract.

### RTAB-Map

RTAB-Map stays in the toolbox, but it is not the thing the June baseline lives or dies on.

Its useful roles are:

- map building on real hardware
- loop-closure experiments
- post-test analysis

Its risky role is:

- being treated as mandatory competition odometry before we have real hardware data to justify it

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

For June, the safest architecture choice is:

- trust wheel odom and IMU for short-horizon continuity
- use AprilTag to pin the global frame
- keep RTAB-Map as an optional enhancement, not a gate on the whole programme

If real-hardware testing later proves that RGB-D odometry is consistently useful, it can be reintroduced as an experiment with a proper acceptance test. It should not be reintroduced on faith.

## Further reading

- [SoftwareArchitecture](SoftwareArchitecture)
- [Perception](Perception)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)
