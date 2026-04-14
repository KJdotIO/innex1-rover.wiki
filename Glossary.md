# Glossary

A short glossary for terms used across this wiki.

## Action (ROS 2)

A long-running, preemptible interface with goal, feedback, and result. Used for behaviours such as navigation and mission operations.

## AprilTag

A fiducial marker used as a reliable global anchor in the start zone.

## Behaviour Tree (BT)

A hierarchical decision model used to orchestrate tasks and recoveries. In this project, mission orchestration is moving to a BT-first approach.

## Costmap

A 2D grid representing traversal cost used by Nav2 for planning and control.

## EKF (Extended Kalman Filter)

A state estimator used to fuse noisy sensor data into a smoother pose estimate.

## Frame

A named coordinate system in TF. Core frames in this stack are `map`, `odom`, `base_footprint`, and `base_link`.

## Global EKF (removed)

Formerly the EKF instance that owned `map->odom` and applied global correction. This has been replaced by RTAB-Map SLAM, which now owns `map->odom`.

## Local EKF

The single EKF instance that owns `odom->base_footprint` for smooth local motion. Publishes `/odometry/local`.

## Nav2

ROS 2 navigation framework handling path planning, path following, and recovery behaviours.

## QoS (Quality of Service)

ROS 2 transport policies controlling reliability, queueing, and delivery behaviour.

## RTAB-Map

SLAM and mapping package. In this project, RTAB-Map owns the `map->odom` transform and handles global correction via AprilTag landmarks and loop closure.

## SLAM

Simultaneous Localisation and Mapping.

## TF

ROS transform system used to describe frame relationships over time.

## Collision monitor

Nav2's last-resort velocity safety layer. Reduces or zeros `/cmd_vel` if obstacle points appear inside configured stop or slowdown polygons.

## Drivetrain bridge

Node in `lunabot_drivetrain` that converts `cmd_vel` to Sabertooth 2x32 packetized serial commands, with encoder stall detection and E-stop recovery.

## Velocity gate

Node in `lunabot_drivetrain` that zeros `cmd_vel` when the drivetrain is faulted, E-stopped, or motion is inhibited.

## Deposition bridge

Node in `lunabot_control` that drives Cytron MDD10A linear actuators via Jetson GPIO for the hopper dump sequence.

## Mission manager

Shuttle-cycle FSM in `lunabot_bringup` with bounded retries, cycle limits, and safety gating (E-stop + motion_inhibit).

## Wheel slip

Loss of traction causing encoder odometry to diverge from actual movement, common on loose regolith.
