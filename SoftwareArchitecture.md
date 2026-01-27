# Software Architecture
```mermaid
flowchart LR
    subgraph Sensors["SENSORS"]
        IMU[IMU]
        Encoders[Encoders]
        Depth_Cams[Luxonis OAK-D Pro x2]
        Lidar_2D[LiDAR 2D]
    end

    subgraph Localisation["LOCALISATION"]
        EKF[EKF Fusion]
    end

    subgraph Perception["PERCEPTION"]
        SLAM[SLAM]
        Obstacles[Obstacle Detect]
        AprilTags[AprilTag]
    end

    subgraph Planning["PLANNING"]
        Costmaps[Costmaps]
        Nav2[Nav2]
    end

    subgraph Control["CONTROL"]
        Drive[Drive Ctrl]
    end

    IMU -->|IMU data| EKF
    Encoders -->|wheel odom| EKF

    Depth_Cams -->|depth| SLAM
    Depth_Cams -->|depth| Obstacles
    Depth_Cams -->|RGB| AprilTags
    Lidar_2D -->|scan| Obstacles

    EKF -->|filtered odom| SLAM
    EKF -->|filtered odom| Nav2

    Obstacles -->|obstacle cloud| Costmaps
    Lidar_2D -->|scan| Costmaps
    SLAM -.->|map optional| Costmaps

    Costmaps -->|costmaps| Nav2

    Nav2 -->|cmd_vel| Drive

    AprilTags -.->|align optional| Nav2
```


## Core pages

- **Sensors**: [Sensors](Sensors)
- **Perception**: [Perception](Perception)
- **Localisation**: [Localisation](Localisation)
- **Planning**: [Planning](Planning)
- **Control**: [Control](Control)