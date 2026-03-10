# Interface contracts

This page is the interface truth table for the current stack.

If there is ever a mismatch between implementation and expectation, this page should tell you exactly where the contract was broken: topic, message type, frame, rate, or QoS.

How to use this page:
- If you are implementing a producer node, treat the relevant rows as required outputs.
- If you are implementing a consumer node, treat the relevant rows as required inputs.
- If you intentionally change an interface, update this page and the CI contract JSON in the same PR.

---

## 1. Sensors Layer

The sensors layer publishes raw (or minimally processed) data from hardware. In simulation, Gazebo plugins publish directly to these topics.

| Node (Hardware) | Gazebo Source (Sim) | Topic | Msg Type | Rate | Frame | QoS | Consumer |
|-----------------|---------------------|-------|----------|------|-------|-----|----------|
| `imu_driver` | IMU plugin | `/imu/data_raw` | `sensor_msgs/msg/Imu` | 100 Hz | `imu_frame` | SensorData | Localisation |
| `wheel_odometry` | diff_drive plugin | `/odom` | `nav_msgs/msg/Odometry` | 20 Hz | `odom` > `base_footprint` | SensorData | Localisation |
| `depth_camera_front` | rgbd_camera plugin | `/camera_front/points` | `sensor_msgs/msg/PointCloud2` | 5–15 Hz | `camera_front_optical_frame` | SensorData | Perception, Planning |
| `depth_camera_front` | rgbd_camera plugin | `/camera_front/image` | `sensor_msgs/msg/Image` | 10–30 Hz | `camera_front_optical_frame` | SensorData | Perception, Localisation |
| `depth_camera_front` | rgbd_camera plugin | `/camera_front/depth_image` | `sensor_msgs/msg/Image` | 10–30 Hz | `camera_front_optical_frame` | SensorData | Perception, Localisation |
| `depth_camera_front` | rgbd_camera plugin | `/camera_front/camera_info` | `sensor_msgs/msg/CameraInfo` | 10–30 Hz | `camera_front_optical_frame` | SensorData | Perception, Localisation |

---

## 2. Localisation Layer

Localisation fuses sensor data into two EKF outputs.

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | QoS | Consumer |
|------|------------|-----------|----------|------|-------|-----|----------|
| `ekf_filter_node_odom` | `/imu/data_raw`, `/odom`, `/visual_odometry` | `/odometry/filtered` | `nav_msgs/msg/Odometry` | 50 Hz | `odom` > `base_footprint` | Reliable | Nav2, SLAM |
| `ekf_filter_node_odom` | - | TF: `odom` > `base_footprint` | `tf2_msgs/msg/TFMessage` | 50 Hz | - | Reliable | Everyone |
| `ekf_filter_node_map` | `/imu/data_raw`, `/odom`, `/visual_odometry`, `/tag_pose` | `/odometry/global` | `nav_msgs/msg/Odometry` | 50 Hz | `map` > `odom` | Reliable | Nav2 |
| `ekf_filter_node_map` | - | TF: `map` > `odom` | `tf2_msgs/msg/TFMessage` | 50 Hz | - | Reliable | Everyone |

**Global correction path:**
- `apriltag_ros` publishes detection TF.
- `tag_pose_publisher` emits `/tag_pose` (`geometry_msgs/msg/PoseWithCovarianceStamped`).
- `ekf_filter_node_map` fuses `/tag_pose`.

---

## 3. Perception Layer

Perception turns sensor data into semantic information: "here are obstacles", "here is the AprilTag", "here is my position on the map".

### 3a. RTAB-Map Odometry + SLAM

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | Consumer |
|------|------------|-----------|----------|------|-------|----------|
| `rgbd_odometry` | `/camera_front/image`, `/camera_front/depth_image`, `/camera_front/camera_info` | `/visual_odometry` | `nav_msgs/msg/Odometry` | High | `odom` | EKF |
| `rtabmap` | `/camera_front/image`, `/camera_front/depth_image`, `/camera_front/camera_info`, `/odometry/filtered` | `/map` | `nav_msgs/msg/OccupancyGrid` | On change | `map` | Nav2 |
| `rtabmap` | - | TF: disabled | - | - | - | - |

### 3b. Hazard Detection

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | Consumer |
|------|------------|-----------|----------|------|-------|----------|
| `hazard_detection` | `/camera_front/points` | - | `sensor_msgs/msg/PointCloud2` | - | - | - |
| `hazard_detection` | - | `/hazards/front` | `sensor_msgs/msg/PointCloud2` | 5–10 Hz | `camera_front_optical_frame` | Nav2 costmap |

### 3c. AprilTag Detection

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | Consumer |
|------|------------|-----------|----------|------|-------|----------|
| `apriltag_node` | `/camera_front/image`, `/camera_front/camera_info` | detection TF | `tf2_msgs/msg/TFMessage` | When visible | `camera_front_optical_frame` | `tag_pose_publisher` |
| `tag_pose_publisher` | TF lookups | `/tag_pose` | `geometry_msgs/msg/PoseWithCovarianceStamped` | Up to 10 Hz | `map` | `ekf_filter_node_map` |

---

## 4. Planning Layer (Nav2)

Planning turns goals into paths and paths into velocity commands.

| Node | Subscribes | Publishes | Msg Type | Rate | Frame | Consumer |
|------|------------|-----------|----------|------|-------|----------|
| `costmap_2d` (local) | `/camera_front/points` | - | `sensor_msgs/msg/PointCloud2` | - | - | - |
| `costmap_2d` (local) | `/hazards/front` | - | `sensor_msgs/msg/PointCloud2` | - | - | - |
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
                 ├── camera_front_link
                 │   └── camera_front_optical_frame
                 └── wheel frames
```

| Transform | Published By | Type |
|-----------|--------------|------|
| `map` > `odom` | Global EKF (`ekf_filter_node_map`) | Dynamic (global correction) |
| `odom` > `base_footprint` | EKF (`robot_localization`) | Dynamic (odometry) |
| `base_footprint` > `base_link` | `robot_state_publisher` | Static |
| `base_link` > sensor frames | `robot_state_publisher` | Static |

---

## Simulation vs Hardware

| Component | Simulation Source | Hardware Source | Topic |
|-----------|-------------------|-----------------|-------|
| IMU | Gazebo IMU plugin | Physical IMU driver | `/imu/data_raw` |
| Wheel Odom | Gazebo diff_drive plugin | Encoder node | `/odom` |
| Depth camera | Gazebo rgbd_camera plugin | OAK-D driver | `/camera_front/*` |
| Motor Control | Gazebo diff_drive | `drive_controller` node | `/cmd_vel` |

---

## 6. Mission action contracts (current stubs)

| Action Name | Type | Server Node | Purpose |
|-------------|------|-------------|---------|
| `/mission/excavate` | `lunabot_interfaces/action/Excavate` | `material_action_server` | Excavation phase contract |
| `/mission/deposit` | `lunabot_interfaces/action/Deposit` | `material_action_server` | Deposition phase contract |

Mission-state topics are still deferred until state manager wiring lands in `main`.
