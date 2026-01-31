## Localisation

Localisation is the layer that answers the question: "Where is the rover right now?" It takes drifting, noisy motion estimates from the sensors and turns them into a single, smooth pose that Nav2 and Control can trust.

Localisation doesn't build maps (that's SLAM) and doesn't decide where to go (that's Planning). It just keeps the robot's pose estimate as smooth and consistent as possible.

## Competition constraints

UK Lunabotics autonomy explicitly bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That also means we can't treat walls as "free landmarks" for localisation.

We are allowed a navigation beacon / fiducial target at the start-zone mounting point. That is our one reliable, rule-compliant global anchor, so localisation strategy should assume: drift happens, anchors are rare.

## Frames and ownership

For this rover, we use a layered approach:

- **RTAB-Map** owns `map → odom`. This is the global SLAM layer. It handles long-term drift by recognising terrain features and AprilTag detections. This transform jumps when we relocalise globally.

- **`robot_localization` (EKF)** owns `odom → base_footprint`. This fuses visual odometry, IMU, and wheel encoders into a smooth, continuous transform. Nav2 and the controller use this for local motion.

Localisation is everything between `odom` and `base_footprint`. It keeps that transform continuous even if `map → odom` moves above it during a relocalisation event.

## The EKF

We use `robot_localization` as an Extended Kalman Filter (EKF) to fuse multiple odometry sources into a single smooth transform. Configuration is handled via a boolean matrix representing the 15 degrees of freedom in the robot's state: `[X, Y, Z, Roll, Pitch, Yaw, VX, VY, VZ, VRoll, VPitch, VYaw, AX, AY, AZ]`. This matrix allows us to specify exactly which data points from each sensor should be fused into the final state estimate.

Our strategy for the arena uses a "trust but verify" logic. We prioritise **Visual Odometry (VIO)** for Position (X, Y) because it provides a displacement estimate based on visual tracking of the terrain, which does not suffer from wheel slip. This is currently fed into `odom1`.

The **IMU** serves as the primary reference for relative **Yaw** (heading) and **Yaw Velocity** (turn rate). It keeps the rover's internal orientation stable even if the wheels are spinning in place. It is important to note that we do not use a compass nor a magnometer. The IMU tracks rotation relative to our starting pose in the deposition zone, which is aligned using fiducials.

For **Wheel Odometry**, we ignore absolute position (X, Y) due to the high probability of slip on regolith. Instead, we only fuse the **Velocity (VX)** and **Turn Rate (VYaw)** to give the EKF a hint about our intended motion. Note that in our current simulation environment, we have temporarily enabled absolute X/Y fusion from the wheel odometry to combat insane drift until the VIO stack is fully integrated.

The EKF runs in a mostly 2D mindset (x, y, yaw), since the arena is effectively flat. It outputs:

- A fused odometry message (e.g. `/odometry/filtered`).
- The `odom → base_footprint` transform on `/tf` (if `publish_tf` is enabled).

Everything else in the stack treats this as "the truth" for local motion.

### RVC2 Offloading

To ensure the Jetson Orin Nano Super remains responsive for high-level planning and global SLAM, we offload intensive computer vision tasks to the OAK-D Pro's **RVC2 (Robotics Vision Core 2)** chip.

The camera hardware performs:

- On-device stereo depth calculation.
- Feature extraction and hardware-level timestamp synchronisation for the IMU.
- Initial spatial processing (if YOLO is active).

This offloading reduces the CPU/GPU load on the Jetson, allowing `cuVSLAM` and `RTAB-Map` to run with minimal latency.

### cuVSLAM

We run NVIDIA Isaac ROS Visual SLAM on the Jetson Orin Nano Super. This offloads feature extraction and tracking to the GPU, achieving 90-120 FPS at 720p with less than 15% CPU usage. This leaves the 6-core ARM free for Nav2 path planning and motion control.

The Orin Nano Super provides 67 TOPS and 102 GB/s memory bandwidth, which is sufficient to run high-resolution stereo VSLAM concurrently with costmap generation.

cuVSLAM does not own `map → odom`. It publishes visual odometry which the EKF consumes. The active IR projection from the OAK-D Pro provides trackable texture even on visually uniform sand.

If VSLAM degrades due to dust on lens, we will use pressurised air to clean the lens.

### RTAB-Map

RTAB-Map subscribes to the fused odometry from the EKF and the depth images from the OAK-D Pro. It builds the global 3D map and handles loop closure when it recognises terrain features (boulders, crater edges).

RTAB-Map owns `map → odom`. When it detects the AprilTag or recognises a previously-seen landmark, it calculates the accumulated drift and shifts the `map → odom` transform to snap the rover back to its true global position.

This division of labour is deliberate: cuVSLAM handles the fast, twitchy GPU work of tracking thousands of features per frame. RTAB-Map handles the slower, CPU-based work of landmark recognition and AprilTag integration. RTAB-Map has a dedicated "Landmark" input specifically designed for fiducial-based resets, which would require significant custom work to replicate in cuVSLAM.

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
- [REP-105: Coordinate Frames](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst)
- [Isaac ROS Visual SLAM](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_visual_slam/index.html)
