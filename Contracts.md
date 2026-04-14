# Contracts

Date: 23 March 2026

This page is the current source of truth for the rover's outer software contract.

It is meant to be boring. That is the point. If somebody needs to know what the stack currently expects, what names are live, what is required before an attempt can start, and what is still only planned, they should be able to get that answer here without reading half the repo.

This page does not try to explain the whole architecture. It only freezes the contract. The behaviour that sits on top of that contract now lives in [Mission-runtime-and-readiness](Mission-runtime-and-readiness).

If a public interface changes on purpose, this page and the contract checks should be updated in the same change. If code and this page disagree, the code has won by accident and the docs need fixing immediately.

## What this page covers

This page is about the current stack on `main`, not the hardware wish list for later.

It covers:

- topics
- actions
- TF ownership
- readiness expectations
- current default profile assumptions

It does not try to lock down every experimental path in the repo.

## Current operating profiles

There are really two relevant profiles right now.

The first is the current default bring-up path on `main`: simulation, Nav2, AprilTag-assisted global localisation, a blank global map, and lidar-fed costmaps. That is the thing the repo can actually launch today.

The second is the intended hardware-facing baseline: front OAK-D class RGB-D camera, IMU, wheel odom, lidar, AprilTag localisation, Nav2, and mechanism actions. That shape matters, but parts of it are still design intent rather than something the repo can prove end to end today.

So this page uses a simple rule:

- if the current repo launches it and depends on it, it belongs in the current contract
- if it is planned but not live, it belongs in the "not yet contracted" section

## Canonical interface rules

These rules should stay stable even if the drivers underneath change.

- `cmd_vel` is still the top-level drive command.
- Nav2 travel still enters through `/navigate_to_pose`.
- excavation and deposition still enter through `/mission/excavate` and `/mission/deposit`.
- the localisation boundary is still `map -> odom -> base_footprint -> base_link`.
- driver or vendor topic names should be adapted underneath the project-facing contract, not leaked through it.

## Current contract surfaces

### Sensors and primary inputs

| Interface | Type | Current role | Readiness use |
|-----------|------|--------------|---------------|
| `/imu/data_raw` | `sensor_msgs/msg/Imu` | Primary IMU input | Required |
| `/odom` | `nav_msgs/msg/Odometry` | Wheel/sim odom input | Required |
| `/camera_front/image` | `sensor_msgs/msg/Image` | Front RGB stream for AprilTag and operator-facing tooling | Required |
| `/camera_front/camera_info` | `sensor_msgs/msg/CameraInfo` | Camera model for the front RGB path | Required |
| `/camera_front/depth_image` | `sensor_msgs/msg/Image` | Supporting depth stream behind the front RGB-D path | Useful, not currently critical |
| `/camera_front/points` | `sensor_msgs/msg/PointCloud2` | Front depth point cloud available for RGB-D and perception-side work | Useful, not currently critical in preflight |
| `/ouster/points` | `sensor_msgs/msg/PointCloud2` | Primary live obstacle input to Nav2 | Required |

The current preflight configuration treats the front point cloud as additive rather than foundational, while the lidar point cloud is treated as hard-required. That matches the current stack on `main`.

### Localisation and navigation outputs

| Interface | Type | Current role | Readiness use |
|-----------|------|--------------|---------------|
| `/odometry/local` | `nav_msgs/msg/Odometry` | Local fused odometry (local EKF) | Required |
| `/tag_pose` | `geometry_msgs/msg/PoseWithCovarianceStamped` | AprilTag-derived global correction input | Required when a global anchor is part of the attempt |
| `/map` | `nav_msgs/msg/OccupancyGrid` | Blank global map from map server | Required |

Two old names should now be treated as retired:

- `/odometry/filtered`
- `/hazards/front`

If either of those still appears in docs or tooling, that is drift, not a second valid contract.

### Drive and mission actions

| Interface | Type | Current role | Readiness use |
|-----------|------|--------------|---------------|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | Nav2 velocity output | Required |
| `/cmd_vel_safe` | `geometry_msgs/msg/Twist` | Collision monitor output | Required |
| `/cmd_vel_gated` | `geometry_msgs/msg/Twist` | Velocity gate output (final command to drivetrain bridge) | Required |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | Travel action owned by Nav2 | Required |
| `/navigate_to_pose_gate` | `nav2_msgs/action/NavigateToPose` | Localisation-gated travel action (used by mission_manager) | Required for autonomous attempts |
| `/mission/excavate` | `lunabot_interfaces/action/Excavate` | Excavation action contract | Required for excavation attempts |
| `/mission/deposit` | `lunabot_interfaces/action/Deposit` | Deposition action contract (served by deposition_bridge) | Required for deposit attempts |
| `/joint_states` | `sensor_msgs/msg/JointState` | Robot model state feed | Useful and expected, but not currently checked in preflight |

### Drivetrain telemetry

| Interface | Type | Current role | Readiness use |
|-----------|------|--------------|---------------|
| `/drivetrain/status` | `lunabot_interfaces/msg/DrivetrainStatus` | Drivetrain state, fault code, E-stop, motion inhibit | Required |
| `/drivetrain/telemetry` | `lunabot_interfaces/msg/DrivetrainTelemetry` | Wheel velocities, encoder ticks, controller health | Useful |
| `/odom_wheels` | `nav_msgs/msg/Odometry` | Wheel-derived odometry from drivetrain bridge | Useful |
| `/joint_states_wheels` | `sensor_msgs/msg/JointState` | Wheel joint state for robot_state_publisher | Useful |
| `/safety/estop` | `std_msgs/msg/Bool` | Emergency stop signal | Required |
| `/safety/motion_inhibit` | `std_msgs/msg/Bool` | Motion inhibit (latched) | Required |

The deposition action is now served by a real hardware bridge (`deposition_bridge`) driving Cytron MDD10A linear actuators via Jetson GPIO.

## TF ownership

These links should each have one owner.

| Link | Owner |
|------|-------|
| `map -> odom` | RTAB-Map SLAM |
| `odom -> base_footprint` | local EKF |
| `base_footprint -> base_link` | URDF + `robot_state_publisher` |
| `base_link -> ouster_link` | URDF + `robot_state_publisher` |

Anything that publishes one of those links from somewhere else is not "extra robustness". It is a TF bug.

## Readiness expectations

The contract is not only names and message types. A topic that exists but has gone stale is not healthy enough to start an autonomous attempt.

The current preflight shape already points in the right direction:

- required topics must exist and have recent messages
- required TF links must resolve
- required actions must exist
- required nodes must be alive

That needs extending, not replacing.

At minimum, the contract should continue to distinguish:

- required now
- useful but non-critical
- debug-only
- planned but not yet live

## Current default launch assumptions

The current default navigation bring-up still assumes:

- `use_sim_time := true`
- localisation is launched before Nav2
- Nav2 is started after a fixed delay rather than a true readiness gate
- joystick teleop and `twist_mux` are optional

Those are current facts, not design ideals.

## Now implemented (moved from former "not yet contracted")

- **`mission_manager`** — shuttle-cycle FSM with bounded retries, cycle limits, and safety gating. Sends goals to `/navigate_to_pose_gate`, `/mission/excavate`, and `/mission/deposit`.
- **`navigate_to_pose_gate`** — localisation readiness gate before Nav2 travel goals.
- **`drivetrain_bridge`** — real hardware-facing motor bridge (Sabertooth 2x32 packetized serial).
- **`deposition_bridge`** — real hardware-facing mechanism bridge (Cytron MDD10A GPIO for linear actuators).
- **`velocity_gate`** — safety gate between collision monitor and drivetrain bridge.

## Not yet contracted

These surfaces are important, but they should not be described here as if they already exist in stable form.

- `/mission/state` as a structured summary topic
- `/mission/autonomy_mode`
- `/mission/time_remaining_s`
- `/mission/cycle_count`
- `/mission/last_failure_reason`
- a hardware bring-up profile that matches the current sim contract cleanly
- a live crater-hazard feed such as `/crater_hazards/points`
- a debug crater-hazard grid such as `/crater_hazards/grid`

Those belong in the runtime design page until they are real.

## Current mismatches to fix

This is the short list that matters most right now.

- The JSON contract file is still too small compared with the actual stack.
- `doctor.py` still trails the live graph.
- `lunabot_perception/README.md` still describes a hazard node that is not present on `main`.
- Mission-state summary topics (`/mission/state`, `/mission/cycle_count`, etc.) are not yet published by the mission manager even though the FSM internals track this state.

Those are the remaining gaps between the contract and the live stack.

## Practical rule

If someone asks, "what can I safely build against today?", this page should answer that quickly.

If they need to know how attempts, readiness, failure codes, and handback should behave, they should read [Mission-runtime-and-readiness](Mission-runtime-and-readiness).
