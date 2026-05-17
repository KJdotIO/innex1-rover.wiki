## Sensors

The sensors layer is the part of the stack that talks to the physical world and turns it into data that the rest of the robot can use. The goal is to be consistent. Every measurement we publish should have:

1. A timestamp
2. A coordinate frame
3. A realistic idea of how accurate it is (usually expressed as covariance)

We are deliberately sticking to standard ROS conventions (frames like `base_link`, `odom`, `map`) because a lot of existing ROS navigation tooling assumes them, including the bits we want to reuse (e.g., `robot_localization` and Nav2). [REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst) is the standard for frame conventions.


## What belongs in "Sensors"

Sensors acquire measurements and publish them cleanly. That means drivers, timestamps, coordinate frames, and basic calibration/filters needed to make a stream usable. Hazard detection, crater detection, beacon identification, mapping, and other interpretation belong in Perception and Localisation. SLAM, when used, consumes the streams published here.


## Competition constraints (why sensors matter)

UK Lunabotics autonomy explicitly bans using the arena walls for mapping, autonomous navigation, and collision avoidance.

That changes what "good sensors" looks like. In a normal indoor lab you can do well by matching big planar structure (walls). Here, if the terrain looks uniform and the rules say you can't treat the walls as a reference, your sensors need to be able to extract usable structure from whatever is left: boulders, crater edges, and local terrain shape.


## ROS basics

A **node** is a running program (e.g., "read IMU", "publish depth points", "turn encoder ticks into odometry").

A **topic** is a named stream of data that nodes publish to and subscribe from.

A **message** is one packet on that stream, and a **message type** is the data shape (the fields inside it). For example, depth point clouds use `sensor_msgs/msg/PointCloud2`.

## Frames: `base_link`, `odom`, `map`

A **frame** is a named coordinate system. ROS uses standard frame names so different nodes can agree what "forward", "left", and "up" mean.

The key one for us is `base_link`. In REP-105, `base_link` is the coordinate frame rigidly attached to the robot base. It can be placed anywhere convenient on the chassis (centre of mass, geometric centre, etc.), but wherever we put it becomes *the* reference point we measure sensor mounting positions from.

REP-105 also describes `odom` and `map`, and why both exist. In short: `odom` is smooth and continuous but can drift (good for local motion), while `map` should not drift much but may jump when localisation corrects the estimate (good for long-term reference). The standard arrangement is `map → odom → base_link`, because in ROS's tf tree each frame can only have one parent. This ensures that when you ask for the position of something in a given frame, the answer is always unique and unambiguous.

In the current stack, RTAB-Map SLAM owns `map → odom`, and the local EKF owns `odom → base_footprint`.

## Our sensors and what they publish

Each sensor has a contract: the data it provides to the rest of the system, and the assumptions that come with it.

### IMU

The IMU should publish `sensor_msgs/msg/Imu` at high frequency. The front OAK-D Pro has a built-in **BNO085/086**-class IMU, and the Ouster OS1-128 also provides IMU data. At the ROS boundary, treat IMU data like any other sensor stream: keep the frame and timestamps clean, publish covariances honestly, and let the rest of the stack stay hardware-agnostic.

That gives us orientation, angular velocity, linear acceleration, and covariances in the usual ROS shape. In practice, angular velocity and short-horizon orientation are the bits we care about most because they stay useful when wheel slip gets creative. The same IMU also helps with pitch and roll awareness near crater edges.

One thing we should not do is lean on magnetic heading just because the hardware can produce it. The rulebook constraints and the real environment both push us toward accel-and-gyro-first use.


### Ouster OS1-128 LiDAR

The planned LiDAR is the **Ouster OS1-128**.

Its role is 360 degree geometric sensing: boulders, berms, positive obstacles, general arena shape, 360 safety, and future LiDAR-inertial odometry. Mount it high enough to see over the rover body, central enough to reduce self-occlusion, rigid enough for scan matching, and clear of arms, bucket motion, cable loops, and hands.

The OS1 should not be treated as a close-range crater sensor by itself. The Rev7 OS1 datasheet gives a vertical field of view of about `42.4 degrees` and a horizontal field of view of `360 degrees`. If the sensor is mounted level, the lowest beam only reaches the ground after some distance. That distance depends on the final mount height:

```text
nearest level-ground hit ~= LiDAR height / tan(21.2 degrees)
```

For example, at `0.6 m` above the ground, the first level-ground return would be around `1.55 m` away. Replace this example with the real value once mechanical gives the final mounting height and angle.

The practical split is:

- OS1-128: 360 positive-obstacle sensing, arena-scale geometry, LIO, safety coverage;
- cameras: AprilTags, close-range terrain, crater detection, operator video.

The OS1 mount should also be treated as a thermal and structural part, not just a bracket. Avoid insulating it from its metal mounting path unless mechanical has provided another heat path.


### Encoders (wheel odometry)

Encoders don't directly give "position". They give wheel rotation, which we integrate into wheel odometry and publish as `nav_msgs/msg/Odometry`.

Wheel odometry is treated as low-trust in sand. Covariances must reflect slip. The EKF covariance for wheel odometry should be set high (0.1 or higher) to prefer IMU data for rotational changes. If we publish wheel odom with unrealistically low covariance, the filter will believe it, and the rover will end up being "confidently wrong" at speed.

If you want the short version: wheel odometry is locally smooth but drifts, IMU helps stabilise orientation and short-term motion, and `robot_localization` is the standard way to fuse them.


### Depth cameras (terrain sensing)

We want depth primarily because we care about terrain: boulders (positive obstacles) and craters (negative obstacles).

For June, the stable software view of the front camera is simple: one RGB-D sensor that gives us an RGB image, camera info, and a depth product. The hardware happens to be stereo underneath. The contract does not need to be.

Depth cameras usually produce depth images and/or point clouds. In practice, point clouds are often the most directly useful output for navigation-style pipelines because they represent 3D structure in a single stream.


#### Active vs passive stereo (why we prefer active)

Passive stereo relies on the scene having enough natural texture for the matcher to find correspondences between the left and right images. On bland, low-texture surfaces, passive stereo can struggle, which shows up as patchy depth, noisy depth, or "no depth" exactly where you'd rather not be guessing.

Active stereo adds its own texture using an IR projector, which makes correspondence finding easier on low-texture scenes. Intel RealSense's projector approach is explicitly intended to improve depth quality in low-texture environments.

For UK Lunabotics specifically, this is a sensible trade. The environment includes large areas of visually repetitive sand and we are not allowed to use the arena walls as a reference for autonomy, so we want our depth pipeline to be as robust as possible on the terrain itself.

Active projection has its own failure modes, including strong sunlight and reflective surfaces. The Moon Yard is indoors, which makes active stereo a practical option.


#### Cameras considered (decision record)

**Luxonis OAK-D Pro** is the finalised choice for the perception stack. The active code path currently uses the front camera topics.

In sim, we do not need to fake every last OAK detail. A generic RGB-D sensor with roughly the right mount, field of view, depth range, and rate is good enough for software testing, provided it publishes the same project-facing topics as the real hardware.

**Orbbec Gemini 435Le** was a primary candidate. It features a 100mm baseline and active IR stereo. While robust, the Luxonis ecosystem was preferred for its integrated spatial AI capabilities and sponsorship availability.

**Intel RealSense (D455)** was our secondary/backup option. It has a 95mm baseline and global shutter sensors. While the software support is excellent, it lacks a native IP rating and the industrial connectivity of the other variants.

**Unitree L1 LiDAR** was considered for 360° situational awareness. It is not in the active stack.

#### Camera mounting and rotation

Early in the design phase, both a rotating mast and dual-fixed camera concepts were discussed. The active software path currently uses front camera streams.


### Hardware integration

Due to the vibration on a skid-steer chassis, we plan to use **screw-locking USB-C cables** for the OAK-D Pro units. The cameras have dedicated mounting points for these cables, so the cable choice should be treated as part of the sensor design.


### What SLAM needs from depth cameras

Depth cameras must publish consistent timestamps and camera frames (`camera_link`, optical frame) and a usable depth product (depth image and/or `sensor_msgs/msg/PointCloud2`). This is still "acquiring measurements and publishing them cleanly", not mapping.


### State transition sensors

To enable fully autonomous state transitions, we interpret the robot's physical state via hardware, not just software timers.

For excavation success (triggering navigation to deposition), we monitor bin fill using either a load cell in a bridge configuration on the bin mount, or a time-of-flight distance sensor facing into the bin. The logic is straightforward: if mass exceeds 5kg or fill level exceeds 80%, stop digging and transition to the navigation state.

For deposition confirmation (verifying the dump was successful), we use either a tilt sensor (which can be the existing IMU) or a limit switch on the linear actuator. The logic here is that if the bin angle exceeds 135 degrees, we assume the dump was successful and can transition to the next state.


## QoS and rates (and why we chose them)

ROS 2 uses DDS middleware under the hood, so topics have Quality of Service (QoS) settings that control things like reliability and queue depth. The ROS 2 docs describe this as a spectrum: you can behave more like TCP (reliable, but can introduce delay) or more like UDP (best-effort, but timely).

For sensor streams, it's usually more important to get the *latest* reading quickly than to guarantee delivery of every single sample. ROS 2 explicitly calls this out and provides a "sensor data" QoS profile that uses best-effort reliability and a smaller queue, so you don't end up acting on a backlog of stale sensor data.

One important practical detail: publisher and subscriber QoS can be incompatible, and if they are, messages won't be delivered at all (everything looks "running", but nothing is connected). If a driver publishes `SensorDataQoS` and your subscriber is `Reliable`, you may see "everything running" but receive nothing. That's actually why we document QoS choices.


### Publishing rates (Hz)

"Hz" here means "messages per second". We're not locking these values in stone yet, but we do want reasonable starting points.

The intended principle is:

- IMU and wheel odometry should be fast enough to capture motion smoothly for fusion.
- Depth should be fast enough that obstacles don't jump between updates, but not so fast that we overload compute/network.
- If we can't keep up, we would rather drop samples than queue them and act on stale data. This is exactly what sensor-style QoS is designed around.

For the June baseline, the rough starting point is:

- IMU at `50 Hz` or higher, with `100 Hz` still preferred on hardware
- wheel odom at `20-50 Hz`
- front RGB for AprilTag and operator view at `10-15 Hz`
- front depth image or point cloud at `10-15 Hz`

That is not the final tuning. It is the starting point that keeps the stack believable on modest compute.


## Sensor interface map

These are the project-facing topics we should build around. Sim adapters and hardware drivers can do whatever translation they need behind the scenes, but the rest of the robot should see this shape.

| Sensor/output          | Node (example)     | Topic (current path)           | Message type                 | Rate (Hz) | QoS (starting point)            |
|-----------------------|--------------------|--------------------------------|------------------------------|----------:|---------------------------------|
| IMU                   | `imu_driver`       | `/imu/data_raw`                | `sensor_msgs/Imu`            |    50–200 | SensorDataQoS (best effort)     |
| Encoders → wheel odom | `wheel_odometry`   | `/odom`                        | `nav_msgs/Odometry`          |     20–50 | SensorDataQoS (best effort)     |
| Front RGB             | camera driver      | `/camera_front/image`          | `sensor_msgs/Image`          |     10–15 | SensorDataQoS (best effort)     |
| Front depth image     | camera driver      | `/camera_front/depth_image`    | `sensor_msgs/Image`          |     10–15 | SensorDataQoS (best effort)     |
| Front camera info     | camera driver      | `/camera_front/camera_info`    | `sensor_msgs/CameraInfo`     |     10–15 | SensorDataQoS (best effort)     |
| Front depth points    | camera driver      | `/camera_front/points`         | `sensor_msgs/PointCloud2`    |     10–15 | SensorDataQoS (best effort)     |
| OS1 LiDAR points      | Ouster driver      | `/ouster/points`               | `sensor_msgs/PointCloud2`    |     10–20 | SensorDataQoS (best effort)     |
| OS1 IMU               | Ouster driver      | `/ouster/imu`                  | `sensor_msgs/Imu`            |       100 | SensorDataQoS (best effort)     |

If we compress the operator feed, keep that on top of `/camera_front/image` as a transport choice. Do not turn it into a new perception contract just because the network link is annoying.


## Related pages

- Frames and what they mean: [REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst).
- QoS trade-offs (reliable vs best-effort, queue depth, compatibility): [QoS settings (ROS 2)](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Quality-of-Service-Settings.html).
- How IMU + wheel odom fusion is typically done for Nav2: [Nav2: Smoothing Odometry](https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html).
- Orbbec vs RealSense practical comparison: [OpenCV: Orbbec vs RealSense](https://opencv.org/blog/a-quick-comparison-of-the-orbbec-and-realsense-3d-cameras/).
- Intel projector background (active stereo): [Projectors for Intel® RealSense™ Depth Cameras D4xx](https://www.realsenseai.com/wp-content/uploads/2019/03/WhitePaper_on_Projectors_for_RealSense_D4xx_1.0.pdf).
- Ouster OS1 Rev7 datasheet: https://data.ouster.io/downloads/datasheets/datasheet-rev7-v3p1-os1.pdf.
