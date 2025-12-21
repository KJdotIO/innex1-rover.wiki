## Sensors

The sensors layer is the part of the stack that talks to the physical world and turns it into data that the rest of the robot can use. The goal is to be consistent. Every measurement we publish should have:

1. A timestamp
2. A coordinate frame
3. A realistic idea of how accurate it is (usually expressed as covariance) 

We’re deliberately sticking to standard ROS conventions (frames like `base_link`, `odom`, `map`) because a lot of existing ROS navigation tooling assumes them, including the bits we want to reuse (e.g., `robot_localization` and Nav2). [REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst) is the standard for frame conventions.


## What belongs in "Sensors"

This page is about *acquiring* measurements and publishing them cleanly. It covers things like drivers, timestamps, coordinate frames, and basic calibration/filters needed to make a stream usable. This page is **not** where we decide what the robot "sees" (terrain classification, crater detection logic, beacon identification, mapping, etc.). That lives in perception and localisation. SLAM consumes sensor streams published here.

## ROS basics

A **node** is a running program (e.g., “read IMU”, “publish LiDAR scan”, “turn encoder ticks into odometry”).

A **topic** is a named stream of data that nodes publish to and subscribe from.

A **message** is one packet on that stream, and a **message type** is the data shape (the fields inside it). For example, a 2D LiDAR scan is commonly `sensor_msgs/msg/LaserScan`, which includes `ranges[]` and (optionally) `intensities[]`.

When we say "publish `/scan`", we really mean "publish `sensor_msgs/msg/LaserScan` messages on a topic called `/scan` at some rate" (in Hz). `sensor_msgs/msg/LaserScan` is just the standard container for those scan arrays.

## Frames: `base_link`, `odom`, `map`

A **frame** is a named coordinate system. ROS uses standard frame names so different nodes can agree what "forward", "left", and "up" mean.

The key one for us is `base_link`. In [REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst), `base_link` is defined as the coordinate frame rigidly attached to the robot base. It can be placed anywhere convenient on the chassis (centre of mass, geometric centre, etc.), but wherever we put it becomes *the* reference point we measure sensor mounting positions from.

So "how high is `base_link` off the ground?" really means: where have we placed the robot's main reference frame in 3D space relative to the floor? Once we pick it, every sensor mount position is measured relative to that choice, and we document it so mechanical and software stay aligned.

REP-105 also describes `odom` and `map`, and why both exist. In short: `odom` is smooth and continuous but can drift (good for local motion), while `map` should not drift much but may jump when localisation corrects the estimate (good for long-term reference). The standard arrangement is `map → odom → base_link`, because in ROS's transform (tf) tree each frame can only have one parent. This ensures that when you ask for the position of something in a given frame, the answer is always unique and unambiguous.

SLAM owns `map → odom` (global corrections), and `robot_localization` owns `odom → base_link` (smooth local motion).

## Our sensors and what they publish

This section is our interface contract: what data each sensor provides to the rest of the system, and what assumptions come with it.

### IMU

The IMU should publish [`sensor_msgs/msg/Imu`](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Imu.html), which contains orientation, angular velocity, linear acceleration, and covariances (how noisy each measurement is). Covariances are important because they're how sensor fusion later decides whether to trust the IMU a lot, a little, or not at all.

### Encoders (wheel odometry)

Encoders don't directly give "position". They give wheel rotation, which we integrate into **wheel odometry** and publish as [`nav_msgs/msg/Odometry`](https://docs.ros.org/en/ros2_packages/rolling/api/nav_msgs/msg/Odometry.html). Nav2's guide on using `robot_localization` assumes you'll be publishing wheel odometry and IMU data like this, then fusing them to produce a smoother `odometry/filtered` output (and optionally the `odom → base_link` transform) for the rest of the system. [Nav2: Smoothing Odometry](https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html)

Wheel odometry is treated as low-trust in sand. Covariances must reflect slip.

If you want the short version: wheel odometry is locally smooth but drifts, IMU helps stabilise orientation and short-term motion, and `robot_localization` is the way to fuse them.

### 2D LiDAR (LD06?)

A 2D LiDAR scan in ROS is typically [`sensor_msgs/msg/LaserScan`](https://docs.ros.org/en/ros2_packages/rolling/api/sensor_msgs/msg/LaserScan.html). It is a single flat slice through the world at the LiDAR's mounting height, which means mounting height is a design decision: it decides what obstacles the LiDAR can physically intersect and therefore detect.

The LD06 outputs a per-point confidence byte that represents return strength (reflection intensity). Whether we get that as `LaserScan.intensities[]` depends on the ROS driver. Some publish it, some drop it. It is supported in the [LD06 community library](https://github.com/Robot-Maker-SAS/LD06) and in the [LD06 Development manual](https://www.yahboom.net/xiazai/LiDar-LD06/LDROBOT_LD06_Development_manual.pdf) on page 7.

### Depth cameras (terrain sensing)

We want depth primarily because we care about terrain: boulders (positive obstacles) and craters (negative obstacles). A 2D LiDAR slice can't be your only line of defence there, because it doesn't describe 3D shape. It describes one horizontal cross-section.

Depth cameras usually produce depth images and/or point clouds. In practice, point clouds are often the most directly useful output for navigation-style pipelines because they represent 3D structure in a single stream.

#### Cameras considered (decision record)

**Intel RealSense (D435i / D455)** is popular in ROS land for a reason: the [`realsense-ros`](https://github.com/IntelRealSense/realsense-ros) wrapper is widely used, actively maintained, and has lots of existing examples/configurations to copy.

**Orbbec Gemini (e.g., Gemini 2)** looks strong on paper for wide coverage and range, and (crucially) Orbbec provides an official ROS 2 wrapper ([`OrbbecSDK_ROS2`](https://github.com/orbbec/OrbbecSDK_ROS2)). There's also a useful practical comparison from OpenCV that discusses depth stability and range behaviour in real scenes (including the "ideal range" caveat and failure cases like strong reflections). [OpenCV: Orbbec vs RealSense](https://opencv.org/blog/a-quick-comparison-of-the-orbbec-and-realsense-3d-cameras/)

**Luxonis OAK-D family** is interesting because it's cost-competitive and has a proper ROS 2 driver with documented setup ([DepthAI ROS driver](https://docs.luxonis.com/software/ros/depthai-ros/)). Luxonis also publish depth accuracy guidance showing that error depends heavily on baseline and distance, which is why "OAK-D accuracy" isn't one number. It varies by model and by how far away the thing you care about is. [Depth accuracy (Luxonis)](https://docs.luxonis.com/hardware/platform/depth/depth-accuracy/)

### What SLAM needs from depth cameras

Depth cameras must publish consistent timestamps and camera frames (`camera_link`, optical frame) and a usable depth product (depth image and/or `PointCloud2`). This is still "acquiring measurements and publishing them cleanly", not mapping.

## QoS and rates (and why we chose them)

ROS 2 uses DDS middleware under the hood, so topics have **Quality of Service (QoS)** settings that control things like reliability and queue depth. The ROS 2 docs describe this as a spectrum: you can behave more like TCP (reliable, but can introduce delay) or more like UDP (best-effort, but timely). [QoS settings (ROS 2)](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Quality-of-Service-Settings.html)

For sensor streams, it's usually more important to get the *latest* reading quickly than to guarantee delivery of every single sample. ROS 2 explicitly calls this out and provides a "sensor data" QoS profile that uses best-effort reliability and a smaller queue, so you don't end up acting on a backlog of stale sensor data.

One important practical detail: publisher and subscriber QoS can be incompatible, and if they are, messages won't be delivered at all (everything looks "running", but nothing is connected). If a driver publishes `SensorDataQoS` and your subscriber is `Reliable`, you may see "everything running" but receive nothing. That's actually why we document QoS choices.

### Publishing rates (Hz)

"Hz" here means "messages per second". We're not locking these values in stone yet, but we do want reasonable starting points. The intended principle is:
- IMU and wheel odometry should be fast enough to capture motion smoothly for fusion.
- LiDAR and depth should be fast enough that obstacles don't jump between updates, but not so fast that we overload compute/network.
- If we can't keep up, we would rather drop samples than queue them and act on stale data. This is exactly what sensor-style QoS is designed around.


## Sensor interface map

The topic names here are placeholders we can standardise later, but the shape is what matters: publish standard message types, include frames, and keep rates/QoS sensible.

| Sensor/output         | Node (example)   | Topic (example)              | Message type             | Rate (Hz)    | QoS (starting point)       |
|----------------------|------------------|------------------------------|--------------------------|--------------|----------------------------|
| IMU                  | `imu_driver`     | `/imu/data`                  | `sensor_msgs/Imu`        | 100–200      | SensorDataQoS (best effort) |
| Encoders → wheel odom| `wheel_odometry` | `/wheel/odom`                | `nav_msgs/Odometry`      | 30–100       | SensorDataQoS (best effort) |
| 2D LiDAR scan        | `ld06_driver`    | `/scan`                      | `sensor_msgs/LaserScan`  | ~10          | SensorDataQoS (best effort) |
| Front depth          | camera driver    | `/camera_front/depth/points` | `sensor_msgs/PointCloud2`| 15–30        | SensorDataQoS (best effort) |
| Rear depth           | camera driver    | `/camera_rear/depth/points`  | `sensor_msgs/PointCloud2`| 15–30        | SensorDataQoS (best effort) |
| Health sensors       | TBD              | TBD                          | `sensor_msgs/BatteryState` or custom | TBD | TBD |


***


## Further reading

- Frames and what they mean: [REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst).
- QoS trade-offs (reliable vs best-effort, queue depth, compatibility): [QoS settings (ROS 2)](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Quality-of-Service-Settings.html).
- How IMU + wheel odom fusion is typically done for Nav2: [Nav2: Smoothing Odometry](https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html).
- Orbbec vs RealSense practical comparison: [OpenCV: Orbbec vs RealSense](https://opencv.org/blog/a-quick-comparison-of-the-orbbec-and-realsense-3d-cameras/).
- RealSense ROS wrapper docs and parameters: [`realsense-ros`](https://github.com/IntelRealSense/realsense-ros).
