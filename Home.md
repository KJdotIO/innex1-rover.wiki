# University of Leicester Lunabotics 2026 documentation hub

Welcome. This wiki explains what we are building, why we chose this architecture, and how the stack behaves when you actually run it.

If you are new, read [System-at-a-glance](System-at-a-glance) first, then [SoftwareArchitecture](SoftwareArchitecture), then [AutonomousNavigationStrategy](AutonomousNavigationStrategy), and then [Contracts](Contracts). That order gives you the shortest path from big-picture intent to concrete interface truth.

After that, go subsystem by subsystem through [Sensors](Sensors), [Perception](Perception), [Localisation](Localisation), [Planning](Planning), [Control](Control), and [StateManagement](StateManagement).

For practical run and debug work, use [Operations](Operations). For onboarding context, read [Autonomy-cycle-walkthrough](Autonomy-cycle-walkthrough) and [Design-decisions](Design-decisions).

For deeper investigations, post-mortems, and literature-backed technical notes, use [Research](Research).

Latest active work:
- **Drivetrain stack** (`lunabot_drivetrain`) — Sabertooth 2x32 packetized serial bridge, velocity gate, encoder stall detection, E-stop recovery
- **Mission manager** (`lunabot_bringup/mission_manager`) — shuttle-cycle FSM with bounded retries, cycle limits, and safety gating (E-stop + motion_inhibit)
- **Deposition bridge** (`lunabot_control/deposition_bridge`) — Cytron MDD10A GPIO control for linear actuators, full dump sequence action server
- **Localisation** simplified to local EKF + RTAB-Map SLAM (global EKF removed)
- [Architecture-Evaluation-and-June-2026-Plan](Architecture-Evaluation-and-June-2026-Plan) — current project-level evaluation, scoring trade-offs, and recommended June baseline
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15) — branch-level competition nav stack investigation
- [Research-VIO-Nav-Pipeline-Stabilisation-2026-03-14](Research-VIO-Nav-Pipeline-Stabilisation-2026-03-14)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)

If any page feels vague, update it straight away. The wiki should be clear enough for new joiners and precise enough to implement from.
