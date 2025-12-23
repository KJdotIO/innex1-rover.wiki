## Localisation

Localisation is the layer that answers the question: "Where is `base_link` (the rover's main reference frame) right now?" It takes drifting, noisy motion estimates from the sensors and turns them into a single, smooth pose that Nav2 and Control can trust.

Localisation doesn't build maps (that's SLAM) and doesn't decide where to go (that's Planning). It just keeps the robot's pose estimate as smooth and consistent as possible.


## Frames and ownership

For this rover:

- SLAM (rtabmap) owns `map → odom`. This can shift when SLAM corrects drift (loop closures).

- `robot_localization` owns `odom → base_link`. This stays smooth and is what Nav2 and the controller use for local motion.

Localisation is everything between `odom` and `base_link`. It keeps that transform continuous even if `map → odom` moves above it.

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


## Data expectations

Localisation expects:

- Sensor data published in the correct frames (with valid static transforms).
- Standard ROS coordinate conventions (forward is +X, left is +Y, yaw is CCW).
- Realistic covariances:
  - IMU orientation: small covariance (high trust).
  - Wheel odom position/velocity: larger covariance (low trust due to slip).

If frames or covariances are wrong, the filter will happily produce very confident nonsense. Getting those right is part of the localisation layer.


## Further reading

- Nav2's guide to smoothing odometry with `robot_localization`: [Nav2's guide to smoothing odometry with `robot_localization`](https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html)
