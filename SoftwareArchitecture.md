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
        EKFLocal[Local EKF odom->base_footprint]
        AprilTag[apriltag_ros]
        TagPose[Tag pose publisher]
        EKFGlobal[Global EKF map->odom]
        RTABMap[RTAB-Map experimental map builder]
    end

    subgraph Perception["Perception"]
        RawPoints[Raw front point cloud]
        Traversability[Crater or traversability layer]
    end

    subgraph Planning["Planning"]
        Nav2[Nav2 planner and controller]
        Mission[Mission supervisor]
    end

    subgraph Control["Control"]
        Drive[Drive control]
        Mechanisms[Excavate and deposit actions]
    end

    Encoders -->|/odom| EKFLocal
    IMU -->|/imu/data_raw| EKFLocal

    Encoders -->|/odom| EKFGlobal
    IMU -->|/imu/data_raw| EKFGlobal
    TagPose -->|/tag_pose| EKFGlobal

    FrontRGBD -->|/camera_front/image + camera_info| AprilTag
    AprilTag -->|tag TF| TagPose

    FrontRGBD -->|/camera_front/points| RawPoints
    RawPoints -->|obstacle observations| Nav2
    Traversability -->|optional negative obstacle layer| Nav2

    EKFLocal -->|/odometry/filtered| Nav2
    EKFGlobal -->|map->odom correction| Nav2
    Nav2 -->|/cmd_vel| Drive

    Mission -->|travel goals| Nav2
    Mission -->|mechanism goals| Mechanisms

    FrontRGBD -->|RGB-D streams| RTABMap
    EKFLocal -->|fused odom| RTABMap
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
- RTAB-Map is retained as an optional mapper and real-hardware experiment, not the one thing holding the whole stack together.
- Nav2 should work from live depth observations even if SLAM is disabled.
- State management can begin as a small, auditable supervisor rather than a huge full-cycle behaviour tree.

In sim, that does not mean we need an OAK-D impersonation act. A generic front RGB-D sensor with roughly the right mount, field of view, range, and rates is enough, as long as it publishes the same project-facing topics as the real hardware.

## Frame ownership

```mermaid
flowchart TD
    Map[map frame] -->|global EKF| Odom[odom frame]
    Odom -->|local EKF| BaseFootprint[base_footprint]
    BaseFootprint -->|static transform| BaseLink[base_link]
```

The important bit is ownership:

- `map -> odom` belongs to the global EKF.
- `odom -> base_footprint` belongs to the local EKF.
- `base_footprint -> base_link` and sensor frames belong to the URDF.
- RTAB-Map does not own any competition-critical TF transform in the baseline design.

## Current repo divergence

The repo on `main` is not fully aligned with the baseline above.

The important mismatches are:

- `main` still launches stereo visual odometry and fuses gated `/visual_odometry` into both EKFs.
- `main` still uses the stock Nav2 `navigate_to_pose` behaviour tree, not the mission BT shell.
- `main` feeds raw `/camera_front/points` directly into the costmaps, while the older hazard pipeline still exists in the codebase but is not the active path.
- the sim description still carries extra left and right mono camera paths from the older stereo-heavy experiment
- Mission action contracts exist, but the full mission supervisor is still only partially wired.

None of that means the architecture is wrong. It just means the code and the wiki have not caught up with one another.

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
