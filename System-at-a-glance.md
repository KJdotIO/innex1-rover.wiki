# System at a glance

This page is the short tour. If you only have ten minutes, read this page and you will understand the architecture, data flow, and current autonomy direction.

## What we are building

We are building a Lunabotics rover software stack that can run reliable hands-free autonomy cycles in the UK Lunabotics environment. The stack is ROS 2 based, with depth-led perception, EKF-based localisation, Nav2 planning, and mission orchestration moving toward a Behaviour Tree-first model.

## The stack in one diagram

```mermaid
flowchart LR
    S[Sensors] --> L[Localisation]
    S --> P[Perception]
    L --> N[Nav2 planning]
    P --> N
    N -->|/cmd_vel| CM[Collision monitor]
    CM -->|/cmd_vel_safe| VG[Velocity gate]
    VG -->|/cmd_vel_gated| DB[Drivetrain bridge]
    DB --> R[Robot motion]
    MM[Mission manager] --> N
    MM --> M[Mechanisms]
```

In plain terms, sensors tell us what the robot sees and how it moved, localisation stabilises pose, perception flags hazards, Nav2 plans around those hazards, and the cmd_vel chain (collision monitor → velocity gate → drivetrain bridge) delivers safe movement to the motors. The mission manager orchestrates the shuttle cycle.

## Frames and ownership

```mermaid
flowchart TD
    map[map] --> odom[odom]
    odom --> base_footprint[base_footprint]
    base_footprint --> base_link[base_link]
```

Current ownership:
- `map->odom`: RTAB-Map SLAM
- `odom->base_footprint`: local EKF
- `base_footprint->base_link`: static transform

## Autonomy intent

The practical mission loop is:

1. Start and localise.
2. Travel to excavation area.
3. Excavate.
4. Travel to deposition area.
5. Deposit.
6. Decide whether to run another cycle.

Recoveries are expected, but must be bounded and time-boxed.

## Design constraints that matter

- Arena walls cannot be used for mapping/autonomy/collision avoidance.
- Wheel slip on regolith is normal, so wheel odometry is low-trust for global truth.
- AprilTag at the start zone is the global anchor.
- Depth hazard coverage is critical for local safety.

## Read next

- [SoftwareArchitecture](SoftwareArchitecture) for full inter-node flow.
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy) for mission rationale.
- [Contracts](Contracts) for exact interfaces and frames.
- [Operations](Operations) for practical run and debug steps.
- [Design-decisions](Design-decisions) for the reasons behind the main architecture choices and source links.
