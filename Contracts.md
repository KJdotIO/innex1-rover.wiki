# Interface Contracts

This document defines the interface contracts between each layer of the software stack. These are the agreements that allow teams to work independently. If you produce what's specified here, the next layer can consume it without coordination meetings.

---

## 1. Sensors Layer

The sensors layer publishes raw (or minimally processed) data from hardware. In simulation, Gazebo plugins publish directly to these topics.

| Node (Hardware) | Gazebo Source (Sim) | Topic | Msg Type | Rate | Frame | QoS | Consumer |
|-----------------|---------------------|-------|----------|------|-------|-----|----------|
| `imu_driver` | IMU plugin | `/imu/data_raw` | `sensor_msgs/msg/Imu` | 100 Hz | `imu_frame` | SensorData | Localisation |
| `wheel_odometry` | diff_drive plugin | `/odom` | `nav_msgs/msg/Odometry` | 20 Hz | `odom` > `base_footprint` | SensorData | Localisation |
| `lidar_driver` | gpu_lidar plugin | `/scan` | `sensor_msgs/msg/LaserScan` | 10 Hz | `lidar_link` | SensorData | Perception, Planning |
| `depth_camera_front` | rgbd_camera plugin | `/camera_front/depth/points` | `sensor_msgs/msg/PointCloud2` | 15 Hz | `camera_front_optical_frame` | SensorData | Perception |
| `depth_camera_front` | rgbd_camera plugin | `/camera_front/image_raw` | `sensor_msgs/msg/Image` | 15 Hz | `camera_front_optical_frame` | SensorData | Perception |
| `depth_camera_front` | rgbd_camera plugin | `/camera_front/camera_info` | `sensor_msgs/msg/CameraInfo` | 15 Hz | `camera_front_optical_frame` | SensorData | Perception |
| `depth_camera_rear` | rgbd_camera plugin | `/camera_rear/depth/points` | `sensor_msgs/msg/PointCloud2` | 15 Hz | `camera_rear_optical_frame` | SensorData | Perception |

---

## 2. Localisation Layer

Localisation fuses sensor data into a single, smooth pose estimate. It owns the `odom` to `base_link` transform.

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | QoS | Consumer |
|------|------------|-----------|----------|------|-------|-----|----------|
| `ekf_node` | `/imu/data_raw` | - | `sensor_msgs/msg/Imu` | - | - | - | - |
| `ekf_node` | `/odom` | - | `nav_msgs/msg/Odometry` | - | - | - | - |
| `ekf_node` | - | `/odometry/filtered` | `nav_msgs/msg/Odometry` | 50 Hz | `odom` > `base_link` | Reliable | Nav2, SLAM |
| `ekf_node` | - | TF: `odom` > `base_link` | `tf2_msgs/msg/TFMessage` | 50 Hz | - | Reliable | Everyone |

**What the EKF trusts:**
- From IMU: orientation (roll, pitch, yaw), angular velocity, linear acceleration
- From wheel odom: linear velocity only (not position, it drifts)

---

## 3. Perception Layer

Perception turns sensor data into semantic information: "here are obstacles", "here is the AprilTag", "here is my position on the map".

### 3a. RTAB-Map (SLAM)

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | Consumer |
|------|------------|-----------|----------|------|-------|----------|
| `rtabmap` | `/camera_front/image_raw` | - | `sensor_msgs/msg/Image` | - | - | - |
| `rtabmap` | `/camera_front/depth/image_raw` | - | `sensor_msgs/msg/Image` | - | - | - |
| `rtabmap` | `/camera_front/camera_info` | - | `sensor_msgs/msg/CameraInfo` | - | - | - |
| `rtabmap` | `/odometry/filtered` | - | `nav_msgs/msg/Odometry` | - | - | - |
| `rtabmap` | - | `/map` | `nav_msgs/msg/OccupancyGrid` | On change | `map` | Nav2 |
| `rtabmap` | - | TF: `map` > `odom` | `tf2_msgs/msg/TFMessage` | On loop closure | - | Nav2 |

### 3b. Hazard Detection

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | Consumer |
|------|------------|-----------|----------|------|-------|----------|
| `hazard_detection` | `/camera_front/depth/points` | - | `sensor_msgs/msg/PointCloud2` | - | - | - |
| `hazard_detection` | `/camera_rear/depth/points` | - | `sensor_msgs/msg/PointCloud2` | - | - | - |
| `hazard_detection` | - | `/hazards/front` | `sensor_msgs/msg/PointCloud2` | 10 Hz | `base_link` | Nav2 costmap |
| `hazard_detection` | - | `/hazards/rear` | `sensor_msgs/msg/PointCloud2` | 10 Hz | `base_link` | Nav2 costmap |

### 3c. AprilTag Detection

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | Consumer |
|------|------------|-----------|----------|------|-------|----------|
| `apriltag_node` | `/camera_front/image_raw` | - | `sensor_msgs/msg/Image` | - | - | - |
| `apriltag_node` | `/camera_front/camera_info` | - | `sensor_msgs/msg/CameraInfo` | - | - | - |
| `apriltag_node` | - | `/apriltag/detections` | `apriltag_msgs/msg/AprilTagDetectionArray` | When visible | `camera_front_optical_frame` | State machine |
| `apriltag_node` | - | `/apriltag/pose` | `geometry_msgs/msg/PoseWithCovarianceStamped` | When visible | `map` | Global correction |

---

## 4. Planning Layer (Nav2)

Planning turns goals into paths and paths into velocity commands.

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | Consumer |
|------|------------|-----------|----------|------|-------|----------|
| `costmap_2d` (local) | `/scan` | - | `sensor_msgs/msg/LaserScan` | - | - | - |
| `costmap_2d` (local) | `/hazards/front` | - | `sensor_msgs/msg/PointCloud2` | - | - | - |
| `costmap_2d` (local) | `/hazards/rear` | - | `sensor_msgs/msg/PointCloud2` | - | - | - |
| `costmap_2d` (local) | - | `/local_costmap/costmap` | `nav_msgs/msg/OccupancyGrid` | 5 Hz | `odom` | Debug |
| `costmap_2d` (global) | `/map` | - | `nav_msgs/msg/OccupancyGrid` | - | - | - |
| `costmap_2d` (global) | - | `/global_costmap/costmap` | `nav_msgs/msg/OccupancyGrid` | 1 Hz | `map` | Debug |
| `planner_server` | - | `/plan` | `nav_msgs/msg/Path` | On request | `map` | Debug |
| `controller_server` | `/odometry/filtered` | - | `nav_msgs/msg/Odometry` | - | - | - |
| `controller_server` | - | `/cmd_vel` | `geometry_msgs/msg/Twist` | 20 Hz | `base_link` | Control |

**Action Servers:**
- `/navigate_to_pose` - `nav2_msgs/action/NavigateToPose`
- `/follow_waypoints` - `nav2_msgs/action/FollowWaypoints`

---

## 5. Control Layer

Control converts `cmd_vel` into motor commands. In simulation, Gazebo's diff_drive plugin handles this directly.

| Node (Hardware) | Gazebo Source (Sim) | Subscribes | Publishes | Msg Type | Rate | Consumer |
|-----------------|---------------------|------------|-----------|----------|------|----------|
| `drive_controller` | diff_drive plugin | `/cmd_vel` | - | `geometry_msgs/msg/Twist` | - | - |
| `drive_controller` | diff_drive plugin | - | `/joint_states` | `sensor_msgs/msg/JointState` | 50 Hz | robot_state_publisher |

---

## TF Tree

```
map
 └── odom
      └── base_footprint
           └── base_link
                ├── imu_frame
                ├── lidar_link
                ├── camera_front_link
                │    └── camera_front_optical_frame
                ├── camera_rear_link
                │    └── camera_rear_optical_frame
                └── wheel frames
```

| Transform | Published By | Type |
|-----------|--------------|------|
| `map` > `odom` | RTAB-Map | Dynamic (SLAM correction) |
| `odom` > `base_footprint` | EKF (`robot_localization`) | Dynamic (odometry) |
| `base_footprint` > `base_link` | `robot_state_publisher` | Static |
| `base_link` > sensor frames | `robot_state_publisher` | Static |

---

## Simulation vs Hardware

| Component | Simulation Source | Hardware Source | Topic |
|-----------|-------------------|-----------------|-------|
| IMU | Gazebo IMU plugin | Physical IMU driver | `/imu/data_raw` |
| Wheel Odom | Gazebo diff_drive plugin | Encoder node | `/odom` |
| LiDAR | Gazebo gpu_lidar plugin | LD06 driver | `/scan` |
| Depth Cameras | Gazebo rgbd_camera plugin | RealSense/OAK-D driver | `/camera_front/*`, `/camera_rear/*` |
| Motor Control | Gazebo diff_drive | `drive_controller` node | `/cmd_vel` |
