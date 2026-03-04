# Software Architecture

```mermaid
flowchart LR
    subgraph Sensors["SENSORS"]
        IMU[IMU]
        Encoders[Encoders]
        DepthFront[Front RGB-D camera]
    end

    subgraph Localisation["LOCALISATION"]
        RTABOdom[RTAB-Map RGB-D odometry]
        EKFLocal[EKF local odom→base_footprint]
        AprilTag[apriltag_ros]
        TagPose[Tag pose publisher]
        EKFGlobal[EKF global map→odom]
        RTABMap[RTAB-Map map builder]
    end

    subgraph Perception["PERCEPTION"]
        Hazards[Hazard detection]
    end

    subgraph Planning["PLANNING"]
        Costmaps[Nav2 costmaps]
        Nav2[Nav2 planner/controller]
    end

    subgraph Control["CONTROL"]
        Drive[Drive control]
        MissionActions[Excavate and deposit actions]
    end

    Encoders -->|/odom| EKFLocal
    IMU -->|/imu/data_raw| EKFLocal
    RTABOdom -->|/visual_odometry| EKFLocal

    Encoders -->|/odom| EKFGlobal
    IMU -->|/imu/data_raw| EKFGlobal
    RTABOdom -->|/visual_odometry| EKFGlobal
    TagPose -->|/tag_pose| EKFGlobal

    DepthFront -->|/camera_front/image + camera_info| AprilTag
    AprilTag -->|tag detection TF| TagPose

    DepthFront -->|/camera_front/image + /camera_front/depth_image| RTABOdom
    DepthFront -->|/camera_front/image + /camera_front/depth_image| RTABMap
    EKFLocal -->|/odometry/filtered| RTABMap

    DepthFront -->|/camera_front/points| Hazards
    Hazards -->|/hazards/front| Costmaps
    DepthFront -->|/camera_front/points (clearing)| Costmaps

    EKFLocal -->|odom frame motion| Nav2
    EKFGlobal -->|map→odom correction| Nav2
    Costmaps -->|obstacle data| Nav2
    Nav2 -->|/cmd_vel| Drive
```

## Current status (`main`)

- Dual EKF is active.
- Global correction comes through AprilTag-derived `/tag_pose` into the global EKF.
- RTAB-Map is used for map building and does not publish `map -> odom` TF.
- Navigation costmaps use depth hazards and depth-cloud clearing.
- LiDAR is not part of the active navigation stack.

## Core pages

- **Sensors**: [Sensors](Sensors)
- **Perception**: [Perception](Perception)
- **Localisation**: [Localisation](Localisation)
- **Planning**: [Planning](Planning)
- **Control**: [Control](Control)
