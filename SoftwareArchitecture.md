# Software architecture

The June 2026 competition baseline is narrower than the full rover vision. The system map below separates the agreed baseline from older experiments and planned upgrades.

There are two truths worth keeping separate:

- The **agreed competition baseline** is the stack we think is realistic to deliver and hand over before June.
- The **current repo state** still contains older experiments, especially around visual odometry and mission orchestration.

The competition baseline comes first. Divergence in `main` is called out separately.

## Competition-first view

At a high level, the rover works like this:

1. Sensors publish raw data and operator video.
2. Localisation fuses wheel odom and IMU into a smooth local pose.
3. AprilTag in the start zone provides the rule-compliant global anchor.
4. Perception feeds Nav2 with live obstacle data and, later, crater-aware traversability.
5. Planning drives travel attempts and supports operator-assisted phases.
6. Control executes drive and mechanism actions.

## End-to-end data flow

```mermaid
flowchart LR
    subgraph Sensors["Sensors"]
        IMU[IMU]
        Encoders[Wheel encoders]
        FrontRGBD[Front RGB-D camera]
        RearCam[Rear camera]
        OS1[Ouster OS1-128 LiDAR]
    end

    subgraph Localisation["Localisation"]
        EKFLocal[Local EKF odom→base_footprint]
        AprilTag[apriltag_ros]
        RTABMap[RTAB-Map SLAM map→odom]
    end

    subgraph Perception["Perception"]
        RawPoints[Raw point clouds]
        WallFilter[Wall-region filter]
        CraterGrid["/crater_grid"]
        ObstacleEvidence[Legal obstacle evidence]
    end

    subgraph Planning["Planning"]
        Nav2[Nav2 planner and controller]
        NavGate[navigate_to_pose_gate]
        Mission[Mission manager]
    end

    subgraph Control["Control"]
        ColMon[Collision monitor]
        VelGate[Velocity gate]
        DriveBridge[Drivetrain bridge]
        Teensy[Target Teensy IO boundary]
        MotorDrivers[Motor drivers]
        DepBridge[Deposition bridge]
    end

    Encoders -->|/odom| EKFLocal
    IMU -->|/imu/data_raw| EKFLocal

    FrontRGBD -->|/camera_front/image + camera_info| AprilTag
    AprilTag -->|tag TF| RTABMap

    FrontRGBD -->|/camera_front/points| RawPoints
    OS1 -->|/ouster/points| RawPoints
    RawPoints --> WallFilter
    WallFilter --> ObstacleEvidence
    ObstacleEvidence -->|obstacle observations| Nav2
    CraterGrid -->|negative obstacle layer| Nav2

    EKFLocal -->|/odometry/local| Nav2
    RTABMap -->|map→odom TF| Nav2

    FrontRGBD -->|RGB-D streams| RTABMap
    EKFLocal -->|fused odom| RTABMap
    OS1 -->|future LIO input| RTABMap

    Mission -->|travel goals| NavGate
    NavGate -->|gated goals| Nav2
    Mission -->|mechanism goals| DepBridge

    Nav2 -->|/cmd_vel| ColMon
    ColMon -->|/cmd_vel_safe| VelGate
    VelGate -->|/cmd_vel_gated| DriveBridge
    DriveBridge --> Teensy --> MotorDrivers
```

## June 2026 competition baseline

The agreed delivery baseline is deliberately narrower than the full architecture dream:

- **Robust teleop** is non-negotiable.
- **Travel automation** is the main autonomy target because it is worth 250 points by itself.
- **Excavation automation** and **dump automation** are the next layer.
- **Full-cycle autonomy** stays as a stretch goal, not the baseline promise.

That drives the software shape:

- Wheel odom + IMU are the continuous local motion backbone.
- AprilTag is the primary global anchor.
- The front camera is treated as the primary RGB-D sensor, with AprilTag running from the front RGB path by default.
- Rear camera data supports operator awareness and close-range hazard checks where the profile allows it.
- The OS1-128 is the planned 360 degree LiDAR for positive obstacles, future LiDAR-inertial odometry, and broader arena awareness.
- RTAB-Map now owns the `map→odom` transform and handles global correction via AprilTag landmarks, replacing the former global EKF.
- Nav2 should work from live depth observations and `/crater_grid` even if SLAM is degraded.
- State management can begin as a small, auditable supervisor rather than a huge full-cycle behaviour tree.

In sim, that does not mean we need an OAK-D impersonation act. A generic front RGB-D sensor with roughly the right mount, field of view, range, and rates is enough, as long as it publishes the same project-facing topics as the real hardware.

## Frame ownership

```mermaid
flowchart TD
    Map[map frame] -->|RTAB-Map SLAM| Odom[odom frame]
    Odom -->|local EKF| BaseFootprint[base_footprint]
    BaseFootprint -->|static transform| BaseLink[base_link]
```

The important bit is ownership:

- `map -> odom` belongs to RTAB-Map SLAM (the global EKF was removed).
- `odom -> base_footprint` belongs to the local EKF.
- `base_footprint -> base_link` and sensor frames belong to the URDF.

## Current repo divergence

The repo on `main` has converged significantly with the baseline above. The important updates are:

- The global EKF has been removed. RTAB-Map SLAM now owns `map→odom`, while the local EKF provides `odom→base_footprint` via `/odometry/local`.
- `mission_manager` implements a shuttle-cycle FSM with bounded retries (`max_nav_retries`, `max_excavation_retries`, `max_deposition_retries`), cycle limits (`max_shuttle_cycles`), and safety gating (E-stop + `motion_inhibit`).
- `navigate_to_pose_gate` gates travel goals behind localisation readiness before forwarding to Nav2.
- `drivetrain_bridge` (in `lunabot_drivetrain`) converts gated `cmd_vel` into the Teensy USB serial line protocol. The Teensy owns Sabertooth signalling, encoder counting, watchdog stop behaviour, and telemetry back to the Jetson.
- `velocity_gate` zeros `cmd_vel` when the drivetrain is faulted or motion is inhibited.
- `collision_monitor` sits between Nav2's `/cmd_vel` output and the drivetrain chain as the last safety layer.
- `deposition_bridge` (in `lunabot_control`) drives Cytron MDD10A linear actuators via Jetson GPIO for the dump sequence.
- `/crater_grid` is wired into Nav2 as the negative-obstacle costmap source.

Remaining gaps:

- The drivetrain hardware boundary is now the Teensy 4.1 path. `main` still keeps the direct Jetson-to-Sabertooth path as historical/fallback bench context, and the Jetson-to-Cytron path remains for deposition bring-up until that mechanism IO boundary is finalised.
- The OS1-128 and LiDAR-inertial path are planned hardware/software integration work, not the current active localisation path.
- Wall-region filtering needs to become an explicit tested pipeline before LiDAR, depth clouds, LIO, or costmaps are used for competition autonomy.
- The sim description still carries extra camera paths from older experiments and needs to be kept labelled as simulation support, not a claim about final hardware.

## What matters most now

The real competition risks are not evenly spread.

The biggest ones are:

- negative obstacle handling for craters
- stable start-zone localisation from random orientation
- teleop usability under the bandwidth limit
- clean, handover-friendly mission supervision

Those matter more than elegant SLAM diagrams.

## Related pages

- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Localisation](Localisation)
- [Perception](Perception)
- [Planning](Planning)
- [StateManagement](StateManagement)
- [Contracts](Contracts)
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)

## External references used

- Nav2 architecture and configuration docs: https://docs.nav2.org/
- `robot_localization` package overview: https://index.ros.org/p/robot_localization/
- RTAB-Map ROS docs: http://wiki.ros.org/rtabmap_ros
- ROS frame conventions (REP-105): https://www.ros.org/reps/rep-0105.html
