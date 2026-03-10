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

## Global EKF

The EKF instance that owns `map->odom` and applies global correction.

## Local EKF

The EKF instance that owns `odom->base_footprint` for smooth local motion.

## Nav2

ROS 2 navigation framework handling path planning, path following, and recovery behaviours.

## QoS (Quality of Service)

ROS 2 transport policies controlling reliability, queueing, and delivery behaviour.

## RTAB-Map

SLAM and mapping package used in this project for odometry and map-building support.

## SLAM

Simultaneous Localisation and Mapping.

## TF

ROS transform system used to describe frame relationships over time.

## Wheel slip

Loss of traction causing encoder odometry to diverge from actual movement, common on loose regolith.
