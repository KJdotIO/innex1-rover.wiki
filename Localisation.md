## Localisation

Localisation is the layer that answers the question: "Where is `base_link` (the rover's main reference frame) right now?" It takes drifting, noisy motion estimates from the sensors and turns them into a single, smooth pose that Nav2 and Control can trust.

Localisation doesn't build maps (that's SLAM) and doesn't decide where to go (that's Planning). It just keeps the robot's pose estimate as smooth and consistent as possible.


## Competition constraints (what we can't do)

UK Lunabotics autonomy explicitly bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That also means we can't treat walls as "free landmarks" for localisation.

We are allowed a navigation beacon / fiducial target at the start-zone mounting point. That is our one reliable, rule-compliant global anchor, so localisation strategy should assume: drift happens, anchors are rare.


## Frames and ownership

For this rover:

- AprilTag-based global correction owns `map → odom`. This shifts when we detect the beacon and apply a global pose correction.

- `robot_localization` owns `odom → base_link`. This stays smooth and is what Nav2 and the controller use for local motion.

Localisation is everything between `odom` and `base_link`. It keeps that transform continuous even if `map → odom` moves above it when we relocalise.

## Extended Kalman Filter

We use `robot_localization` as an Extended Kalman Filter (EKF).

It fuses:

- IMU data (`sensor_msgs/msg/Imu`)
- Wheel odometry (`nav_msgs/msg/Odometry` from encoders)

IMU is trusted more for orientation and angular velocity. Wheel odom is useful for short-term velocity but given low trust since it can (and will) slip on regolith. The EKF combines them into a single pose and velocity estimate in the `odom` frame.

The EKF runs in a mostly 2D mindset (x, y, yaw), since the arena is effectively flat. It outputs:

- A fused odometry message (e.g. `/odometry/filtered`).
- The `odom → base_link` transform on `/tf` (if `publish_tf` is enabled).

Everything else in the stack treats this as "the truth" for local motion.

### Visual odometry (optional input)

Visual (Inertial) odometry (VO/VIO) can optionally be fused into the EKF if arena tests validate it. Active stereo increases the odds that VO works (the IR pattern provides trackable structure even on low-texture sand), but we do not treat it as guaranteed.

If VO is stable, it could potentially improve local motion estimates. If it does not, we will continue on IMU + wheel.



## “Localise in the start zone” (how this fits the run)

The robot starts in a random pose and orientation in the start zone. The rules allow limited teleop in the start zone to localise, but once we declare a hands-free autonomy attempt we can’t touch controls.

So localisation needs a clear “start ritual”:

- Initialise a stable `odom → base_link` using IMU + wheel odom (EKF running from boot).
- Use the start-zone beacon/fiducials to align heading and (if we support it) set an initial pose in the global frame.
- Once covariance/health checks say "good enough", the state machine is allowed to hand control to autonomy.


## Data expectations

Localisation expects:

- Sensor data published in the correct frames (with valid static transforms).
- Standard ROS coordinate conventions (forward is +X, left is +Y, yaw is CCW).
- Realistic covariances:
  - IMU orientation: small covariance (high trust).
  - Wheel odom position/velocity: larger covariance (low trust due to slip).

If frames or covariances are wrong, the filter will happily produce very confident nonsense. Getting those right is part of the localisation layer.


## Failure modes (what will actually go wrong)

Wheel slip in sand is the default, not the exception. If we treat wheel odometry as "position truth", the rover will gradually invent a parallel universe and Nav2 will plan lovely paths through it.

That's why `odom` is "smooth but drifting", and why global corrections (SLAM loop closures on terrain features, plus the AprilTag anchor) are treated as course corrections layered on top of continuous local motion.


## Further reading

- Nav2's guide to smoothing odometry with `robot_localization`: https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html
- REP-105 frames: https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst
