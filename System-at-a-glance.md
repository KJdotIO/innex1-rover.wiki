# System at a glance

In ten minutes, you should be able to understand the architecture, data flow, and current autonomy direction.

## What we are building

We are building a Lunabotics rover software stack that can run reliable hands-free autonomy cycles in the UK Lunabotics environment. The stack is ROS 2 based, with depth-led perception, EKF-based localisation, Nav2 planning, and mission orchestration moving toward a Behaviour Tree-first model.

## The stack in one diagram

```mermaid
flowchart LR
    sensors["IMU, wheel odom, cameras, OS1-128"]
    localisation["Local EKF, AprilTag, RTAB-Map"]
    perception["Crater grid and obstacle evidence"]
    nav2["Nav2 planning and control"]
    safety["Collision monitor and velocity gate"]
    bridge["Drivetrain bridge"]
    embedded["Target Teensy IO boundary"]
    motors["Motor drivers and mechanisms"]
    mission["Mission manager"]

    sensors --> localisation
    sensors --> perception
    localisation --> nav2
    perception --> nav2
    mission --> nav2
    mission --> motors
    nav2 -->|/cmd_vel| safety
    safety -->|/cmd_vel_gated| bridge
    bridge --> embedded --> motors
```

In plain terms, sensors tell us what the robot sees and how it moved, localisation stabilises pose, perception flags hazards, Nav2 plans around those hazards, and the cmd_vel chain delivers safe movement to the motors. The mission manager orchestrates the shuttle cycle.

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
- Obstacle locations cannot be uploaded into autonomy after the arena has been seen.
- Wheel slip on regolith is normal, so wheel odometry is low-trust for global truth.
- AprilTag at the start zone is the global anchor.
- Depth hazard coverage is critical for local safety.
- The competition link is 2.4 GHz Wi-Fi with a `4,000 Kbps` average data limit.

## Related pages

- [SoftwareArchitecture](SoftwareArchitecture) for full inter-node flow.
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy) for mission rationale.
- [Contracts](Contracts) for exact interfaces and frames.
- [Operations](Operations) for practical run and debug steps.
- [Competition-Comms-and-Operations](Competition-Comms-and-Operations) for comms, MCC, and autonomy conduct.
- [Competition-Inspection-and-Rulebook-Checklist](Competition-Inspection-and-Rulebook-Checklist) for inspection evidence.
- [Design-decisions](Design-decisions) for the reasons behind the main architecture choices and source links.
