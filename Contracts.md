# Interface contracts

This page freezes the interface expectations for the June 2026 competition baseline.

It is intentionally stricter than the current CI JSON, because the JSON is behind the real system shape. If there is ever a mismatch between implementation and expectation, this page should make it obvious whether the break happened in:

- topic name
- message type
- frame ownership
- action name
- readiness or state contract

If you intentionally change an interface, update this page and the CI contract JSON in the same change set.

## Contract categories

This page uses three labels:

- **Required**: part of the agreed June baseline
- **Optional experimental**: useful, but not required for the baseline to work
- **Deferred**: agreed direction, not yet fully wired in `main`

---

## 1. Required sensor interfaces

| Interface | Type | Producer | Notes | Consumer |
|-----------|------|----------|-------|----------|
| `/imu/data_raw` | `sensor_msgs/msg/Imu` | IMU driver or sim IMU | Required local heading and angular rate source | Localisation |
| `/odom` | `nav_msgs/msg/Odometry` | wheel odom or sim drive plugin | Required continuous local motion source | Localisation |
| `/camera_front/points` | `sensor_msgs/msg/PointCloud2` | front depth camera or sim RGB-D | Required live obstacle source for Nav2 in the current baseline | Planning, Perception |
| `/camera_front/image` | `sensor_msgs/msg/Image` | front RGB stream | Required if operator video or RGB processing uses it | Teleop, optional perception |
| `/camera_front/depth_image` | `sensor_msgs/msg/Image` | front depth stream | Required if depth-image pipelines are used | Perception, optional RTAB-Map |
| `/camera_front/camera_info` | `sensor_msgs/msg/CameraInfo` | front camera driver | Required for any RGB-D consumer | Perception, optional RTAB-Map |
| `/camera_front_left` | `sensor_msgs/msg/Image` | left mono stream | Required for the current AprilTag plan | Localisation |
| `/camera_front_left/camera_info_synthetic` or hardware equivalent | `sensor_msgs/msg/CameraInfo` | mono camera driver or republisher | Required for AprilTag detection | Localisation |

### Notes

- A rear camera is not part of the required baseline contract yet.
- The right mono stream is not required unless stereo odometry returns as an experiment.

---

## 2. Required localisation interfaces

| Interface | Type | Producer | Notes | Consumer |
|-----------|------|----------|-------|----------|
| `/odometry/filtered` | `nav_msgs/msg/Odometry` | local EKF | Required local fused odom output | Nav2, optional mapping |
| `TF: odom -> base_footprint` | `tf2_msgs/msg/TFMessage` | local EKF | Required continuous local transform | Everyone |
| `/tag_pose` | `geometry_msgs/msg/PoseWithCovarianceStamped` | tag pose bridge | Required global correction input | global EKF |
| `/odometry/global` | `nav_msgs/msg/Odometry` | global EKF | Required global fused pose output | Nav2, debug |
| `TF: map -> odom` | `tf2_msgs/msg/TFMessage` | global EKF | Required global correction transform | Everyone |

### Required frame ownership

- `map -> odom`: global EKF
- `odom -> base_footprint`: local EKF
- `base_footprint -> base_link`: URDF / robot_state_publisher
- sensor frames under `base_link`: URDF / robot_state_publisher

---

## 3. Required planning and control interfaces

| Interface | Type | Producer | Notes | Consumer |
|-----------|------|----------|-------|----------|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | Nav2 or teleop mux | Required drive command path | drive controller or sim drive plugin |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | Nav2 | Required travel action contract | mission supervisor, operators |
| `/follow_waypoints` | `nav2_msgs/action/FollowWaypoints` | Nav2 | Optional but useful for structured travel goals | mission supervisor |
| `/joint_states` | `sensor_msgs/msg/JointState` | robot driver or sim drive plugin | Required for URDF state publication | robot_state_publisher |

### Costmap source rule

For the current June baseline, Nav2 must be able to operate from `/camera_front/points` alone.

Any extra perception source such as `/hazards/front` or a crater layer is allowed, but the baseline should not depend on it until it is proven and wired consistently.

---

## 4. Required mission interfaces

| Interface | Type | Producer | Status | Consumer |
|-----------|------|----------|--------|----------|
| `/mission/excavate` | `lunabot_interfaces/action/Excavate` | material action server or real mechanism server | Required | mission supervisor |
| `/mission/deposit` | `lunabot_interfaces/action/Deposit` | material action server or real mechanism server | Required | mission supervisor |
| `/mission/state` | project-defined state topic | mission supervisor | Deferred but should become required | operators, logs |
| `/mission/autonomy_mode` | project-defined mode topic | mission supervisor | Deferred but should become required | operators, logs |
| `/mission/attempt_type` | project-defined attempt topic | mission supervisor | Deferred but recommended | operators, logs |
| `/mission/time_remaining_s` | project-defined time topic | mission supervisor | Deferred but recommended | operators, logs |
| `/mission/cycle_count` | project-defined count topic | mission supervisor | Deferred | operators, logs |
| `/mission/last_failure_reason` | project-defined reason topic | mission supervisor | Deferred | operators, logs |

### Baseline mission modes

The mission layer should at minimum distinguish:

- `TELEOP_ALLOWED`
- `LOCALISE_START`
- `AUTO_TRAVEL_ACTIVE`
- `AUTO_EXCAVATE_ACTIVE`
- `AUTO_DUMP_ACTIVE`
- `SAFE_STOP`
- `RUN_COMPLETE`

---

## 5. Optional experimental interfaces

These are useful, but they are not part of the required June baseline.

| Interface | Type | Why it stays optional |
|-----------|------|-----------------------|
| `/visual_odometry` | `nav_msgs/msg/Odometry` | Useful for real-hardware experiments, but not a required June dependency |
| `/visual_odometry/gated` | `nav_msgs/msg/Odometry` | Same reason as above |
| `/map` | `nav_msgs/msg/OccupancyGrid` | Useful context, but travel should not collapse without it |
| `/hazards/front` | `sensor_msgs/msg/PointCloud2` | Good future contract for crater-aware or semantic hazards, but not the current active Nav2 path |
| `/nav/costmap_ready` | readiness topic | Useful if a costmap gate is adopted, but not yet stable on `main` |
| rear camera topics | camera streams | Desirable for shuttle behaviour and teleop, but not yet frozen |

---

## 6. Current CI gap

The current CI contract JSON is too small for the real system. It should be expanded to cover at least:

- `/imu/data_raw`
- `/odom`
- `/camera_front/points`
- `/camera_front_left`
- `/camera_front_left/camera_info_synthetic` or hardware equivalent
- `/odometry/filtered`
- `/odometry/global`
- `/tag_pose`
- `/cmd_vel`
- `/navigate_to_pose`
- `/mission/excavate`
- `/mission/deposit`
- `TF map -> odom`
- `TF odom -> base_footprint`
- `TF base_footprint -> base_link`

Mission-state topics should move from "deferred" to enforced once the small competition supervisor lands.

---

## 7. The practical contract decision

The most important contract decision is this:

The June baseline should freeze around a small set of interfaces that support teleop, travel automation, excavation automation, and dump automation. Anything outside that set should be treated as experimental until it proves it belongs.
