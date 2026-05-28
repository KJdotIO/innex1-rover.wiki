# University of Leicester Lunabotics 2026 documentation hub

Welcome. The rover software, architecture decisions, operating procedures, and competition constraints live here.

The shortest path from big-picture intent to concrete interface truth is [System-at-a-glance](System-at-a-glance), [SoftwareArchitecture](SoftwareArchitecture), [AutonomousNavigationStrategy](AutonomousNavigationStrategy), and [Contracts](Contracts).

After that, go subsystem by subsystem through [Sensors](Sensors), [Perception](Perception), [Localisation](Localisation), [Planning](Planning), [Control](Control), and [StateManagement](StateManagement).

For practical run and debug work, use [Operations](Operations), [Competition-Comms-and-Operations](Competition-Comms-and-Operations), and [Competition-Inspection-and-Rulebook-Checklist](Competition-Inspection-and-Rulebook-Checklist). For onboarding context, read [Autonomy-cycle-walkthrough](Autonomy-cycle-walkthrough) and [Design-decisions](Design-decisions).

For deeper investigations, post-mortems, and literature-backed technical notes, use [Research](Research).

Latest active work:
- **Drivetrain bench teleop** — validated four-motor command and encoder path using Jetson USB serial to Teensy 4.1, two Sabertooth 2x32 controllers, and browser Gamepad teleop over rover Wi-Fi
- [Jetson-Sabertooth-One-Motor-Bench-Test-2026-05-26](Jetson-Sabertooth-One-Motor-Bench-Test-2026-05-26) — historical one-motor direct Jetson-to-Sabertooth fallback test, kept for wiring context only
- [Competition-Comms-and-Operations](Competition-Comms-and-Operations) — competition Wi-Fi, hands-free boundaries, bandwidth discipline, and manual takeover rules
- [Competition-Inspection-and-Rulebook-Checklist](Competition-Inspection-and-Rulebook-Checklist) — inspection evidence, E-stop, power logging, batteries, comms, banned sensors, and autonomy legality
- [Hardware-Integration-Readiness](Hardware-Integration-Readiness) — software/issue-board plan for the purchased electrical hardware, first-week bringup, and bench-safe profiles
- **Drivetrain stack** (`lunabot_drivetrain`) — Jetson-to-Teensy USB serial bridge, Sabertooth 2x32 output, encoder telemetry, velocity gate, stall detection, E-stop recovery
- **Mission manager** (`lunabot_bringup/mission_manager`) — shuttle-cycle FSM with bounded retries, cycle limits, and safety gating (E-stop + motion_inhibit)
- **Deposition bridge** (`lunabot_control/deposition_bridge`) — Cytron MDD10A GPIO control for linear actuators, full dump sequence action server
- **Localisation** simplified to local EKF + RTAB-Map SLAM (global EKF removed)
- [Architecture-Evaluation-and-June-2026-Plan](Architecture-Evaluation-and-June-2026-Plan) — current project-level evaluation, scoring trade-offs, and recommended June baseline
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15) — branch-level competition nav stack investigation
- [Research-VIO-Nav-Pipeline-Stabilisation-2026-03-14](Research-VIO-Nav-Pipeline-Stabilisation-2026-03-14)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)

If any page feels vague, update it straight away. The wiki should be clear enough for new joiners and precise enough to implement from.
