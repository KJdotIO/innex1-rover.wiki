# Software architecture

This page is the system map for the June 2026 competition baseline. If you are new to the project, read this first, then jump to the subsystem pages.

There are two truths worth keeping separate:

- The **agreed competition baseline** is the stack we think is realistic to deliver and hand over before June.
- The **current repo state** still contains older experiments, especially around visual odometry and mission orchestration.

This page describes the competition baseline first, then calls out where `main` still diverges.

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
    end

    subgraph Localisation["Localisation"]
        EKFLocal[Local EKF odom→base_footprint]
        AprilTag[apriltag_ros]
        RTABMap[RTAB-Map SLAM map→odom]
    end

    subgraph Perception["Perception"]
        RawPoints[Raw front point cloud]
        Traversability[Crater or traversability layer]
    end

    subgraph Planning["Planning"]
        Nav2[Nav2 planner and controller]
        NavGate[navigate_to_pose_gate]
        Mission[Mission manager]
    end

    subgraph Control["Control"]
        ColMon[Collision monitor]
        VelGate[Velocity gate]
        DriveBridge[Drivetrain bridge Sabertooth serial]
        DepBridge[Deposition bridge Cytron GPIO]
    end

    Encoders -->|/odom| EKFLocal
    IMU -->|/imu/data_raw| EKFLocal

    FrontRGBD -->|/camera_front/image + camera_info| AprilTag
    AprilTag -->|tag TF| RTABMap

    FrontRGBD -->|/camera_front/points| RawPoints
    RawPoints -->|obstacle observations| Nav2
    Traversability -->|optional negative obstacle layer| Nav2

    EKFLocal -->|/odometry/local| Nav2
    RTABMap -->|map→odom TF| Nav2

    FrontRGBD -->|RGB-D streams| RTABMap
    EKFLocal -->|fused odom| RTABMap

    Mission -->|travel goals| NavGate
    NavGate -->|gated goals| Nav2
    Mission -->|mechanism goals| DepBridge

    Nav2 -->|/cmd_vel| ColMon
    ColMon -->|/cmd_vel_safe| VelGate
    VelGate -->|/cmd_vel_gated| DriveBridge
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
- The front camera is treated as one RGB-D sensor in the baseline, with AprilTag running from the front RGB path by default.
- RTAB-Map now owns the `map→odom` transform and handles global correction via AprilTag landmarks, replacing the former global EKF.
- Nav2 should work from live depth observations even if SLAM is disabled.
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
- `drivetrain_bridge` (in `lunabot_drivetrain`) converts `cmd_vel` to Sabertooth 2x32 packetized serial, with encoder stall detection and E-stop recovery.
- `velocity_gate` zeros `cmd_vel` when the drivetrain is faulted or motion is inhibited.
- `collision_monitor` sits between Nav2's `/cmd_vel` output and the drivetrain chain as the last safety layer.
- `deposition_bridge` (in `lunabot_control`) drives Cytron MDD10A linear actuators via Jetson GPIO for the dump sequence.

Remaining gaps:

- `main` feeds raw `/camera_front/points` directly into the costmaps; the older hazard pipeline still exists but is not the active path.
- The sim description still carries extra left and right mono camera paths from the older stereo-heavy experiment.
- A live crater-hazard feed on `main` is not yet wired into Nav2.

## What matters most now

The real competition risks are not evenly spread.

The biggest ones are:

- negative obstacle handling for craters
- stable start-zone localisation from random orientation
- teleop usability under the bandwidth limit
- clean, handover-friendly mission supervision

Those matter more than elegant SLAM diagrams.

## Where to read next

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
