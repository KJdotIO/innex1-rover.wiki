## Sensors

The sensors layer is the part of the stack that talks to the physical world and turns it into data that the rest of the robot can use. The goal is to be consistent. Every measurement we publish should have:

1. A timestamp
2. A coordinate frame
3. A realistic idea of how accurate it is (usually expressed as covariance)

We are deliberately sticking to standard ROS conventions (frames like `base_link`, `odom`, `map`) because a lot of existing ROS navigation tooling assumes them, including the bits we want to reuse (e.g., `robot_localization` and Nav2). [REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst) is the standard for frame conventions.


## What belongs in "Sensors"

This page is about *acquiring* measurements and publishing them cleanly. It covers drivers, timestamps, coordinate frames, and basic calibration/filters needed to make a stream usable. This page is **not** where we decide what the robot "sees" (hazard detection logic, crater detection, beacon identification, mapping, etc.). That lives in Perception and Localisation. SLAM (if we run it) consumes sensor streams published here.


## Competition constraints (why sensors matter)

UK Lunabotics autonomy explicitly bans using the arena walls for mapping, autonomous navigation, and collision avoidance.

That changes what "good sensors" looks like. In a normal indoor lab you can do well by matching big planar structure (walls). Here, if the terrain looks uniform and the rules say you can't treat the walls as a reference, your sensors need to be able to extract usable structure from whatever is left: boulders, crater edges, and local terrain shape.


## ROS basics

A **node** is a running program (e.g., "read IMU", "publish LiDAR scan", "turn encoder ticks into odometry").

A **topic** is a named stream of data that nodes publish to and subscribe from.

A **message** is one packet on that stream, and a **message type** is the data shape (the fields inside it). For example, a 2D LiDAR scan is commonly `sensor_msgs/msg/LaserScan`, which includes `ranges[]` and (optionally) `intensities[]`.

When we say "publish `/scan`", we really mean "publish `sensor_msgs/msg/LaserScan` messages on a topic called `/scan` at some rate" (in Hz). `sensor_msgs/msg/LaserScan` is just the standard container for those scan arrays.

## Frames: `base_link`, `odom`, `map`

A **frame** is a named coordinate system. ROS uses standard frame names so different nodes can agree what "forward", "left", and "up" mean.

The key one for us is `base_link`. In REP-105, `base_link` is the coordinate frame rigidly attached to the robot base. It can be placed anywhere convenient on the chassis (centre of mass, geometric centre, etc.), but wherever we put it becomes *the* reference point we measure sensor mounting positions from.

REP-105 also describes `odom` and `map`, and why both exist. In short: `odom` is smooth and continuous but can drift (good for local motion), while `map` should not drift much but may jump when localisation corrects the estimate (good for long-term reference). The standard arrangement is `map → odom → base_link`, because in ROS's tf tree each frame can only have one parent. This ensures that when you ask for the position of something in a given frame, the answer is always unique and unambiguous.

SLAM owns `map → odom` (global corrections), and `robot_localization` owns `odom → base_link` (smooth local motion).

## Our sensors and what they publish

This section is our interface contract: what data each sensor provides to the rest of the system, and what assumptions come with it.

### IMU

The IMU should publish `sensor_msgs/msg/Imu` at high frequency (100Hz or higher). We utilise the onboard **BNO085/086** IMU from the primary (front) depth camera. This provides orientation, angular velocity, linear acceleration, and covariances. We treat IMU orientation and angular velocity as high-value signals because they remain useful even when wheels slip and the terrain is inconsistent. The IMU is also crucial for detecting pitch and roll hazards when the rover approaches crater edges.


### Encoders (wheel odometry)

Encoders don't directly give "position". They give wheel rotation, which we integrate into wheel odometry and publish as `nav_msgs/msg/Odometry`.

Wheel odometry is treated as low-trust in sand. Covariances must reflect slip. The EKF covariance for wheel odometry should be set high (0.1 or higher) to prefer IMU data for rotational changes. If we publish wheel odom with unrealistically low covariance, the filter will believe it, and the rover will end up being "confidently wrong" at speed.

If you want the short version: wheel odometry is locally smooth but drifts, IMU helps stabilise orientation and short-term motion, and `robot_localization` is the standard way to fuse them.


### 2D LiDAR (LD06?)

A 2D LiDAR scan in ROS is typically `sensor_msgs/msg/LaserScan`. It is a single flat slice through the world at the LiDAR's mounting height, which means mounting height is a design decision: it decides what obstacles the LiDAR can physically intersect and therefore detect.

A 2D slice is useful, but it is not a complete defence against crater-like negative obstacles. You can only detect what the beam intersects, and a hole in the ground is very good at not being there. This is why we treat depth sensing as a core requirement for terrain hazards, not a nice optional extra.

We use the 2D LiDAR strictly as a "Safety Curtain". It feeds a high-priority costmap layer to trigger emergency stops if an object enters the near-field perimeter (less than 0.5 metres). It is not the centrepiece of localisation, but it is very good at answering "is there definitely something right there" when depth cameras are in their least helpful range.


### Depth cameras (terrain sensing)

We want depth primarily because we care about terrain: boulders (positive obstacles) and craters (negative obstacles). A 2D LiDAR slice can't be your only line of defence there, because it doesn't describe 3D shape. It describes one horizontal cross-section.

Depth cameras usually produce depth images and/or point clouds. In practice, point clouds are often the most directly useful output for navigation-style pipelines because they represent 3D structure in a single stream.


#### Active vs passive stereo (why we prefer active)

Passive stereo relies on the scene having enough natural texture for the matcher to find correspondences between the left and right images. On bland, low-texture surfaces, passive stereo can struggle, which shows up as patchy depth, noisy depth, or "no depth" exactly where you'd rather not be guessing.

Active stereo adds its own texture using an IR projector, which makes correspondence finding easier on low-texture scenes. Intel RealSense's projector approach is explicitly intended to improve depth quality in low-texture environments.

For UK Lunabotics specifically, this is a sensible trade. The environment includes large areas of visually repetitive sand and we are not allowed to use the arena walls as a reference for autonomy, so we want our depth pipeline to be as robust as possible on the terrain itself.

Active projection isn't magic and it has its own failure modes (strong sunlight, reflective surfaces), but the Moon Yard is indoors, which makes active stereo a practical option rather than a heroic one.


#### Cameras considered (decision record)

**Luxonis OAK-D Pro** is the finalised choice for the perception stack. We are most likely to obtain two units to enable a front and rear configuration. It features an IP66 dust-tight enclosure and utilizes an **active IR dot projector** to generate texture on featureless regolith, ensuring robust VSLAM performance. The **Fixed-Focus (FF)** variant was selected to withstand the high-frequency vibrations of the chassis. Its onboard VPU (RVC2) allows depth processing and spatial AI to be offloaded from the main Jetson compute, optimising system resources.

**Orbbec Gemini 435Le** was a primary candidate. It features a 100mm baseline and active IR stereo. While robust, the Luxonis ecosystem was preferred for its integrated spatial AI capabilities and sponsorship availability.

**Intel RealSense (D455)** was our secondary/backup option. It has a 95mm baseline and global shutter sensors. While the software support is excellent, it lacks a native IP rating and the industrial connectivity of the other variants.

**Unitree L1 LiDAR** was considered for 360° situational awareness. While its "4D" naming is marketing for intensity data, its 360° x 90° FOV makes it an ideal safety bumper, though we do not currently have plans to integrate it.

#### Camera mounting and rotation

Early in the design phase, a **180° rotating mast** with a slip-ring was considered to assist with reversing and to also get a lock on the global anchor (AprilTag) using only one depth camera. However, due to developments with sponsorship, we are using a **dual-fixed camera arrangement** (front and rear). We now dont have to worry about the mechanical complexity and vibration of a mast. The front camera handles forward navigation and excavation, while the rear camera enables safe reversing during the "shuttle" return trip.


### Hardware integration

Due to the extreme vibration of the skid-steer chassis, we utilise **screw-locking USB-C cables** for the OAK-D Pro units. The cameras feature dedicated mounting points for these cables, ensuring the connection remains physically secure throughout the mission.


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
- LiDAR and depth should be fast enough that obstacles don't jump between updates, but not so fast that we overload compute/network.
- If we can't keep up, we would rather drop samples than queue them and act on stale data. This is exactly what sensor-style QoS is designed around.


## Sensor interface map

The topic names here are placeholders we can standardise later, but the shape is what matters: publish standard message types, include frames, and keep rates/QoS sensible.

| Sensor/output          | Node (example)     | Topic (example)                | Message type                 | Rate (Hz) | QoS (starting point)            |
|-----------------------|--------------------|--------------------------------|------------------------------|----------:|---------------------------------|
| IMU                   | `imu_driver`       | `/imu/data`                    | `sensor_msgs/Imu`            |   100–200 | SensorDataQoS (best effort)     |
| Encoders → wheel odom | `wheel_odometry`   | `/wheel/odom`                  | `nav_msgs/Odometry`          |    30–100 | SensorDataQoS (best effort)     |
| 2D LiDAR scan         | `ld06_driver`      | `/scan`                        | `sensor_msgs/LaserScan`      |      ~10  | SensorDataQoS (best effort)     |
| Front depth           | camera driver      | `/camera_front/depth/points`   | `sensor_msgs/PointCloud2`    |    15–30  | SensorDataQoS (best effort)     |
| Rear depth            | camera driver      | `/camera_rear/depth/points`    | `sensor_msgs/PointCloud2`    |    15–30  | SensorDataQoS (best effort)     |
| Health sensors        | TBD                | TBD                            | `sensor_msgs/BatteryState` or custom | TBD | TBD |


## Further reading

- Frames and what they mean: [REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst).
- QoS trade-offs (reliable vs best-effort, queue depth, compatibility): [QoS settings (ROS 2)](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Quality-of-Service-Settings.html).
- How IMU + wheel odom fusion is typically done for Nav2: [Nav2: Smoothing Odometry](https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html).
- Orbbec vs RealSense practical comparison: [OpenCV: Orbbec vs RealSense](https://opencv.org/blog/a-quick-comparison-of-the-orbbec-and-realsense-3d-cameras/).
- Intel projector background (active stereo): [Projectors for Intel® RealSense™ Depth Cameras D4xx](https://www.realsenseai.com/wp-content/uploads/2019/03/WhitePaper_on_Projectors_for_RealSense_D4xx_1.0.pdf).
