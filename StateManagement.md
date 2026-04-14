## State management

State management is the layer that decides what the rover should do next, when autonomy is actually allowed to start, and when the robot should stop pretending that a failing attempt is still recoverable.

For this project, state management is where the rulebook becomes software policy.

## Competition constraints

UK Lunabotics hands-free rules are strict:

- once an autonomy attempt begins, the team cannot touch controls
- the judge has to be told before the attempt begins
- if the team touches equipment before declaring completion or failure, the attempt scores zero

That means the rover needs a clean internal notion of:

- what mode it is in
- what attempt is active
- whether teleop is still legal
- whether the robot is actually ready to begin an autonomy attempt

## June competition baseline

The June baseline should not begin with a giant full-cycle mission manager.

It should begin with a small supervisor that can support the actual scoring plan:

- start-zone localisation
- travel automation
- excavation automation
- dump automation
- safe stop and handback to teleop

Full-cycle orchestration stays as a later extension.

## Recommended control modes

At the top level, the rover should know about these modes:

- `PRECHECK`
- `TELEOP_ALLOWED`
- `LOCALISE_START`
- `AUTO_TRAVEL_ACTIVE`
- `AUTO_EXCAVATE_ACTIVE`
- `AUTO_DUMP_ACTIVE`
- `SAFE_STOP`
- `RUN_COMPLETE`

That is enough to support the scoring strategy without building an entire opera before the instruments are tuned.

## What state management owns

State management owns:

- attempt selection and mode gating
- readiness checks before an autonomy attempt
- sending the correct action or Nav2 request for the active attempt
- time-boxing recoveries
- publishing enough state for operators, logs, and judges to follow what happened

State management does not own:

- low-level path planning
- hazard detection
- motor control
- camera streaming

## Attempt-oriented thinking

This project should think in terms of scored attempts, not just one grand mission.

The key attempt types are:

- **travel attempt**
- **excavate attempt**
- **dump attempt**
- **full-cycle attempt** as a stretch mode

That is a better mental model for June than pretending every run is already a full-cycle autonomy run.

## Start-zone readiness gate

The rover should never begin a travel autonomy attempt blind.

The readiness gate should check:

- local odom is fresh
- required TF is present
- AprilTag anchor has been acquired if the attempt requires global pose confidence
- costmap or obstacle input is alive if the attempt is navigation-heavy
- the robot is still inside the start zone if this is a travel or full-autonomy declaration

This needs to be measurable. "Looks fine in RViz" is not a state machine.

## Suggested flow for June

### Travel automation

1. `PRECHECK`
2. `TELEOP_ALLOWED`
3. `LOCALISE_START`
4. judge callout
5. `AUTO_TRAVEL_ACTIVE`
6. success or failure
7. `TELEOP_ALLOWED` or `SAFE_STOP`

### Excavation automation

1. teleop or prior travel puts the rover in the excavation zone
2. readiness check confirms mechanism state is safe
3. judge callout
4. `AUTO_EXCAVATE_ACTIVE`
5. mechanism retracts cleanly
6. `TELEOP_ALLOWED` or `SAFE_STOP`

### Dump automation

1. teleop or prior travel puts the rover at the construction approach
2. before crossing into the construction zone, prepare the attempt
3. judge callout
4. `AUTO_DUMP_ACTIVE`
5. dump completes and closes cleanly
6. `TELEOP_ALLOWED` or `SAFE_STOP`

That is the baseline flow the software should support first.

## Full-cycle autonomy

Full-cycle autonomy still belongs in the long-term state model, but it should be clearly marked as a stretch path.

If it is documented as the default path everywhere, new members will keep building towards the wrong target and wondering why nothing ever feels finished.

## Recovery philosophy

Recoveries should be bounded and specific:

- nav recovery
- excavation recovery
- dump recovery
- localisation recovery

They should not be infinite and they should not be mysterious.

If a recovery consumes too much time or repeats too often, the supervisor should terminate the attempt and hand back cleanly. That is better than burning half the run in denial.

## What we should publish

The mission telemetry should stop being an afterthought.

Minimum useful topics:

- `/mission/state`
- `/mission/autonomy_mode`
- `/mission/attempt_type`
- `/mission/time_remaining_s`
- `/mission/cycle_count`
- `/mission/last_failure_reason`

Those are useful for debugging, handoff, and explaining behaviour to judges.

## Current repo state

The repo now has a working mission supervisor on `main`:

- **`mission_manager`** (`lunabot_bringup/mission_manager`) implements a shuttle-cycle FSM with states: `INITIALIZE_MISSION`, `ACQUIRE_TAG`, `PREHOC_TRAVERSAL`, `TURN_TO_EXCAVATION`, `NAV_TO_EXCAVATION`, `EXCAVATE`, `TURN_TO_DEPOSITION`, `NAV_TO_DEPOSITION`, `DEPOSIT`, `CHECK_NEXT_CYCLE_TIME`, `SAFE_FAIL`, `HALT`.
- **Bounded retries** are enforced per action: `max_nav_retries` (default 2), `max_excavation_retries` (default 1), `max_deposition_retries` (default 1).
- **Cycle limits**: `max_shuttle_cycles` (default 10) caps total cycles. The `MissionTimer` gates whether another cycle fits the 1200-second mission budget.
- **Safety gating**: every FSM step checks E-stop (`/safety/estop`) and motion inhibit (`/safety/motion_inhibit`). If either is active, the mission halts immediately.
- **`navigate_to_pose_gate`** gates travel goals behind localisation readiness before forwarding to Nav2.
- Excavation and deposit action contracts are served by real hardware bridges (`deposition_bridge` for deposit).

Remaining gaps:

- Mission-state summary topics (`/mission/state`, `/mission/cycle_count`, etc.) are tracked internally but not yet published as ROS topics.
- Excavation action server is still stub-level.
- The mission BT shell exists but is not the active orchestration path (the FSM in `mission_manager` is).

## Further reading

- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Planning](Planning)
- [Contracts](Contracts)
- [Autonomy-cycle-walkthrough](Autonomy-cycle-walkthrough)
