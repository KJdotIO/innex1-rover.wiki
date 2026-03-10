# Software architecture

This page is the system map. If you are new to the project, read this first, then jump to the subsystem pages.

At a high level, the rover works like this:

1. Sensors publish raw data.
2. Localisation fuses motion into a stable pose estimate.
3. Perception turns depth into hazard observations.
4. Planning (Nav2) computes and executes movement.
5. Control consumes `cmd_vel` and drives hardware.

## End-to-end data flow

```mermaid
flowchart LR
    subgraph Sensors["Sensors"]
        IMU[IMU]
        Encoders[Wheel encoders]
        DepthFront[Front RGB-D camera]
    end

    subgraph Localisation["Localisation"]
        RTABOdom[RTAB-Map rgbd_odometry]
        EKFLocal[EKF local odom->base_footprint]
        AprilTag[apriltag_ros]
        TagPose[Tag pose publisher]
        EKFGlobal[EKF global map->odom]
        RTABMap[RTAB-Map map builder]
    end

    subgraph Perception["Perception"]
        Hazards[Hazard detection]
    end

    subgraph Planning["Planning"]
        Costmaps[Nav2 costmaps]
        Nav2[Nav2 planner and controller]
    end

    subgraph Control["Control"]
        Drive[Drive control]
        MissionActions[Excavate and deposit action servers]
    end

    Encoders -->|/odom| EKFLocal
    IMU -->|/imu/data_raw| EKFLocal
    RTABOdom -->|/visual_odometry| EKFLocal

    Encoders -->|/odom| EKFGlobal
    IMU -->|/imu/data_raw| EKFGlobal
    RTABOdom -->|/visual_odometry| EKFGlobal
    TagPose -->|/tag_pose| EKFGlobal

    DepthFront -->|/camera_front/image and /camera_front/camera_info| AprilTag
    AprilTag -->|tag TF| TagPose

    DepthFront -->|/camera_front/image and /camera_front/depth_image| RTABOdom
    DepthFront -->|/camera_front/image and /camera_front/depth_image| RTABMap
    EKFLocal -->|/odometry/filtered| RTABMap

    DepthFront -->|/camera_front/points| Hazards
    Hazards -->|/hazards/front| Costmaps
    DepthFront -->|camera_front points clearing source| Costmaps

    EKFLocal -->|local motion estimate| Nav2
    EKFGlobal -->|map to odom correction| Nav2
    Costmaps -->|obstacle layers| Nav2
    Nav2 -->|/cmd_vel| Drive
```

## Frame ownership

```mermaid
flowchart TD
    Map[map frame] -->|published by ekf_filter_node_map| Odom[odom frame]
    Odom -->|published by ekf_filter_node_odom| BaseFootprint[base_footprint]
    BaseFootprint -->|static transform| BaseLink[base_link]
```

The important bit is ownership. RTAB-Map is used for map-building, but it does not own `map->odom` in the current architecture. The global EKF owns that transform.

## Current status in `main`

Dual EKF is active, AprilTag-based global correction is active, and depth hazard feeds are wired into Nav2 costmaps. LiDAR is not in the active navigation path.

State orchestration is currently transitioning to a BT-first approach. Mission sequencing details live in [StateManagement](StateManagement).

## Where to read next

- [System-at-a-glance](System-at-a-glance)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Design-decisions](Design-decisions)
- [Sensors](Sensors)
- [Perception](Perception)
- [Localisation](Localisation)
- [Planning](Planning)
- [Control](Control)
- [Contracts](Contracts)

## External references used

- Nav2 architecture and configuration docs: https://docs.nav2.org/
- `robot_localization` package overview: https://index.ros.org/p/robot_localization/
- `robot_localization` dual-filter/GPS guidance: https://docs.ros.org/en/noetic/api/robot_localization/html/integrating_gps.html
- RTAB-Map ROS docs: http://wiki.ros.org/rtabmap_ros
- ROS frame conventions (REP-105): https://www.ros.org/reps/rep-0105.html
