## Localisation

Localisation is the layer that answers the question: "Where is the rover right now?" It takes drifting, noisy motion estimates from the sensors and turns them into a single, smooth pose that Nav2 and Control can trust.

Localisation doesn't build maps (that's SLAM) and doesn't decide where to go (that's Planning). It just keeps the robot's pose estimate as smooth and consistent as possible.

## Competition constraints

UK Lunabotics autonomy explicitly bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That also means we can't treat walls as "free landmarks" for localisation.

We are allowed a navigation beacon / fiducial target at the start-zone mounting point. That is our one reliable, rule-compliant global anchor, so localisation strategy should assume: drift happens, anchors are rare.

## Frames and ownership

For this rover, we use a layered approach.

### Current implementation (`main`)

- **Local EKF (`ekf_filter_node_odom`)** owns `odom → base_footprint` and remains continuous for control and local navigation.
- **Global EKF (`ekf_filter_node_map`)** owns `map → odom` and applies global correction from AprilTag-derived pose updates.
- **RTAB-Map** runs in map-building mode and does not publish `map → odom`.

## The EKF

We use `robot_localization` as an Extended Kalman Filter (EKF) to fuse multiple odometry sources into a single smooth transform. Configuration is handled via a boolean matrix representing the 15 degrees of freedom in the robot's state: `[X, Y, Z, Roll, Pitch, Yaw, VX, VY, VZ, VRoll, VPitch, VYaw, AX, AY, AZ]`. This matrix allows us to specify exactly which data points from each sensor should be fused into the final state estimate.

Our strategy for the arena uses wheel odometry and IMU as the continuous backbone, with AprilTag providing absolute corrections. Visual odometry has been intentionally removed based on convergent evidence from Purdue, WPI, and Luxonis that it adds failure modes without proportional benefit in a small arena. See [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15) for the full rationale.

**Wheel odometry** provides position (X, Y) and velocity (VX, VYaw). On sand, this drifts during turns due to skid-steer slip, so process noise is set high (0.10 for X/Y/Yaw) to ensure the EKF trusts AprilTag corrections when available.

The **IMU** serves as the primary reference for relative **Yaw** (heading) and **Yaw Velocity** (turn rate). It keeps the rover's internal orientation stable even if the wheels are spinning in place. It is important to note that we do not use a compass nor a magnetometer. The IMU tracks rotation relative to our starting pose, which is corrected by the AprilTag beacon.

The EKF runs in a mostly 2D mindset (x, y, yaw), since the arena is effectively flat. It outputs:

- A fused odometry message (e.g. `/odometry/filtered`).
- The `odom → base_footprint` transform on `/tf` (if `publish_tf` is enabled).

Everything else in the stack treats this as "the truth" for local motion.

### Visual odometry (disabled)

Visual odometry from RTAB-Map `rgbd_odometry` has been removed from the active pipeline. In simulation, the flat sand texture provides insufficient visual features for reliable tracking. On real hardware with real sand texture, VO can be re-enabled as a one-line config change in `ekf.yaml`. See [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15).

### RTAB-Map

RTAB-Map subscribes to fused odometry and depth images from the OAK-D Pro. It builds the occupancy map for Nav2 and performs loop closure from images. It does not run visual odometry and does not publish TF transforms. Global correction is handled by the global EKF with AprilTag-based updates via `/tag_pose`.

## Localise in the start zone

The robot starts in a random pose and orientation in the start zone. The rules allow limited teleop in the start zone to localise, but once we declare a hands-free autonomy attempt we can’t touch controls.

So localisation needs a clear “start ritual”:

- Initialise a stable `odom → base_footprint` using IMU + wheel odom (EKF running from boot).
- Use the start-zone beacon/fiducials to align heading and (if we support it) set an initial pose in the global frame.
- Once covariance/health checks say "good enough", the state machine is allowed to hand control to autonomy.

## Data expectations

Localisation expects:

- Sensor data published in the correct frames (with valid static transforms).
- Standard ROS coordinate conventions (forward is +X, left is +Y, yaw is CCW).
- Realistic covariances:
  - Visual odom position: small covariance (high trust).
  - IMU orientation: small covariance (high trust in relative yaw).
  - Wheel odom position/velocity: larger covariance (low trust due to slip).

If frames or covariances are wrong, the filter will happily produce very confident nonsense. Getting those right is part of the localisation layer.

## Failure modes (what will actually go wrong)

Wheel slip in sand is the default, not the exception. If we treat wheel odometry as "position truth", the rover will gradually invent a parallel universe and Nav2 will plan lovely paths through it.

That's why `odom` is "smooth but drifting", and why global corrections (SLAM loop closures on terrain features, plus the AprilTag anchor) are treated as course corrections layered on top of continuous local motion.

## Further reading

- [Nav2 Guide: Smoothing Odometry](https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html)
- [REP-105: Coordinate Frames](https://www.ros.org/reps/rep-0105.html)
- [robot_localization package overview](https://index.ros.org/p/robot_localization/)
- [Robot Localization Configuration Guide](https://docs.ros.org/en/noetic/api/robot_localization/html/configuring_robot_localization.html)
- [Robot Localization GPS integration guide (explains dual-filter pattern)](https://docs.ros.org/en/noetic/api/robot_localization/html/integrating_gps.html)
- [RTAB-Map ROS package overview](http://wiki.ros.org/rtabmap_ros)

## Decision links

If you want the rationale behind the frame split and filter ownership, read [Design-decisions](Design-decisions) (DD-002 and DD-003), then [SoftwareArchitecture](SoftwareArchitecture) for the live data-flow view.
