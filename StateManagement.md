## State management

State management is the layer that decides what the rover should do next and when it should stop doing it. Without this layer, we can run individual skills, but we cannot run a robust full-cycle autonomous mission.

This page currently documents the target mission logic and the transition from a classic FSM mindset to a Behaviour Tree-first orchestration model.

If you want the short argument for why we made this shift, read DD-004 in [Design-decisions](Design-decisions) first, then come back here for the operational detail.


## Competition constraints (why this layer exists)

UK Lunabotics autonomy is "hands-free": during an autonomy attempt, teams must not touch controls, and must not send commands to the rover (telemetry viewing is fine; commanding is not). The walls also can't be used for mapping, autonomous navigation, or collision avoidance.

That means two things for software:

- You can't rely on a human clicking goals mid-attempt if you're claiming full-cycle autonomy.
- The robot must have a clear internal notion of "what mode am I in?" and be able to enforce it (teleop allowed vs hands-free active).


## What belongs in state management

State management owns:

- Mission sequencing: travel → excavate → travel → dump → repeat or stop.
- Deciding when localisation is "good enough" to begin an autonomy attempt.
- Choosing goal poses in fully autonomous mode (so no human "click-to-goal" is required).
- Supervising recoveries and time-boxing them.
- Enforcing safe stop and end-of-run behaviour.

State management does **not**:
- Detect hazards (Perception does).
- Plan paths (Nav2 does).
- Convert motion commands into motor commands (Control does).

Current implementation note:
- Full state manager orchestration is still pending in `main`.
- Excavation/deposition action contracts already exist (`/mission/excavate`, `/mission/deposit`) with stub servers in `lunabot_control`.


## Architecture direction

The current implementation path is moving to BT-first orchestration, with a very small top-level mission phase model. In practice, this means:

- a minimal mission phase publisher for high-level visibility (`PRECHECK`, `AUTONOMY_ACTIVE`, `SAFE_STOP`, `RUN_COMPLETE`), and
- Behaviour Trees handling detailed sequencing and recovery logic.

Why this direction is preferred:

- recoveries are easier to compose and bound,
- retries and fallbacks are explicit,
- navigation orchestration aligns directly with Nav2’s native model,
- behaviour is easier to inspect and tune than deeply nested FSM transitions.

The orchestration layer should still:
- read mission timer and run status,
- monitor localisation readiness,
- trigger skill actions,
- publish state and transition reasons for debugging and judging.


## Actions (skills as contracts)

We will make use of ROS 2 Actions to implement the individual skills and FSM transitions.

Treat each autonomous skill as an action server with a clear start/stop contract:

- Travel: implemented by Nav2 (`NavigateToPose` / `FollowWaypoints`).
- Excavation: our action server (dig cycle, bin monitoring, abort conditions).
- Dumping: our action server (align, actuate dump, confirm, abort conditions).


## High level state machine

This is the intended mission FSM flow:

- `INITIAL_SETUP`: bringup, comms, no movement yet.
- `READY_FOR_MISSION`: waiting for the start command.
- `BEGIN_RUN`: start the run timer (~20 minutes).
- `LOCALISE_START`: allowed teleop in the start zone to localise (time-boxed).
- `AUTON_TRAVEL_TO_EXCAVATION`: send Nav2 goal to excavation zone.
- `AUTON_EXCAVATE`: run the excavate action.
- `AUTON_NAV_TO_DEPOSITION`: send Nav2 goal to deposition zone.
- `AUTON_DEPOSIT`: run deposit action.
- `CYCLE_DECIDE`: decide repeat vs end (time remaining, faults, cycle count).
- `MISSION_ENDING`: cancel actions, zero `cmd_vel`, inhibit further behaviour.
- `AWAIT_REMOVAL`: robot stationary; waiting for removal.

And safety / recovery:

- `SAFE_STOP`: immediate stop (no further actions), then decide whether recovery is allowed or we end the run.
- `RECOVERY_LOCALISATION`: short routine to regain a usable pose estimate, then retry localisation.
- `RECOVERY_NAV`: bounded routine when Nav2 fails (clear costmaps, replan, small reposition), then retry navigation.
- `RECOVERY_EXCAVATE`: bounded routine when excavation fails (retract, reset, small reposition), then retry excavation.
- `RECOVERY_DEPOSIT`: bounded routine when deposit fails (re-align, reset, retry), then retry deposit.

Also: once the competition timer has started, the robot has 5 minutes to move. If it has not moved by the 5-minute mark, the robot is considered inoperable and the run will end.


## Localisation gating (the "don't start blind" rule)

`LOCALISE_START` should have a very clear "exit condition" that is measurable, not vibes:

- TF is valid (`odom → base_footprint` is being published, and optionally `map → odom` if we're using it).
- Localisation covariance is below a defined threshold.
- (Optional) Start-zone fiducial/beacon alignment succeeded at least once.

If we can't meet those conditions within a time limit, we either:
- Fall back to a conservative mode (short-distance travel only), or
- Declare failure and end the run cleanly.


## Goal selection (semi vs fully autonomous)

Semi-autonomous (single skill autonomy):
- Operator may set a goal pose before the hands-free period begins.
- State manager triggers Nav2 to execute it and monitors success/failure.

Fully autonomous (bridged attempts):
- The mission manager must pick the next goal pose internally (no operator clicking).
- Goals should be selected from a small set of known "zone entry / approach" waypoints defined relative to the start-zone anchor frame, with local adjustments based on current hazards.

If a human needs to click "send next goal", it isn't hands-free, so it isn't bridged autonomy.


## Recovery philosophy (time-boxed, not infinite)

Recovery is for when a skill fails but the rover is still fundamentally fine. Instead of immediately ending the run, we do a small, bounded set of recovery behaviours and try again.

This must be time-boxed. If we spend half the run recovering then we aren't recovering, we're just slowly touring the arena.

Rule of thumb:
- Recovery states loop back into the task that failed (nav, excavate, deposit, localisation).
- `SAFE_STOP` is not recovery. It is where we go when we need the robot to stop and wait, or when recovery has been exhausted.


## Transitions (what triggers state changes)

- `BEGIN_RUN` → `LOCALISE_START`: run started (start command / start clock).
- `LOCALISE_START` → `AUTON_TRAVEL_TO_EXCAVATION`: localisation "good enough" (covariance threshold, transforms valid).
- `AUTON_TRAVEL_TO_EXCAVATION` → `AUTON_EXCAVATE`: Nav2 action success.
- `AUTON_EXCAVATE` → `AUTON_NAV_TO_DEPOSITION`: excavate action success or "bin full".
- `AUTON_NAV_TO_DEPOSITION` → `AUTON_DEPOSIT`: Nav2 success.
- `AUTON_DEPOSIT` → `CYCLE_DECIDE`: deposit action success.

Recovery transitions:
- `LOCALISE_START` → `RECOVERY_LOCALISATION`: localisation failed (timeout / covariance too high).
- `RECOVERY_LOCALISATION` → `LOCALISE_START`: recovery complete (retry localisation).

- `AUTON_TRAVEL_TO_EXCAVATION` → `RECOVERY_NAV`: Nav2 goal failed.
- `AUTON_NAV_TO_DEPOSITION` → `RECOVERY_NAV`: Nav2 goal failed.
- `RECOVERY_NAV` → `AUTON_TRAVEL_TO_EXCAVATION`: retry nav to excavation.
- `RECOVERY_NAV` → `AUTON_NAV_TO_DEPOSITION`: retry nav to deposition.

- `AUTON_EXCAVATE` → `RECOVERY_EXCAVATE`: excavation failed (timeout / fault).
- `RECOVERY_EXCAVATE` → `AUTON_EXCAVATE`: retry excavation.

- `AUTON_DEPOSIT` → `RECOVERY_DEPOSIT`: deposit failed (timeout / fault).
- `RECOVERY_DEPOSIT` → `AUTON_DEPOSIT`: retry deposit.

Stop / end transitions:
- Any state → `SAFE_STOP`: fault, timeout, or judge stop.
- Any state → `MISSION_ENDING`: run timer expired / inoperable condition.


## What we publish (so we can debug)

Proposed mission telemetry (minimum):

- `/mission/state` (string)
- `/mission/autonomy_mode` (TELEOP_ALLOWED vs HANDS_FREE_ACTIVE)
- `/mission/time_remaining_s` (time remaining in seconds)
- `/mission/cycle_count` (number of cycles completed)
- `/mission/last_failure_reason` (nav failed, excavate timeout, etc.)

These mission-state topics are currently listed as deferred in CI contracts until state manager wiring lands in `main`.


## State diagram

```mermaid
stateDiagram
    direction TB

    [*] --> INITIAL_SETUP
    INITIAL_SETUP --> READY_FOR_MISSION
    READY_FOR_MISSION --> BEGIN_RUN
    BEGIN_RUN --> LOCALISE_START

    LOCALISE_START --> AUTON_TRAVEL_TO_EXCAVATION
    AUTON_TRAVEL_TO_EXCAVATION --> AUTON_EXCAVATE
    AUTON_EXCAVATE --> AUTON_NAV_TO_DEPOSITION
    AUTON_NAV_TO_DEPOSITION --> AUTON_DEPOSIT
    AUTON_DEPOSIT --> CYCLE_DECIDE

    CYCLE_DECIDE --> AUTON_TRAVEL_TO_EXCAVATION
    CYCLE_DECIDE --> MISSION_ENDING
    MISSION_ENDING --> AWAIT_REMOVAL
    AWAIT_REMOVAL --> [*]

    LOCALISE_START --> RECOVERY_LOCALISATION
    RECOVERY_LOCALISATION --> LOCALISE_START

    AUTON_TRAVEL_TO_EXCAVATION --> RECOVERY_NAV
    AUTON_NAV_TO_DEPOSITION --> RECOVERY_NAV
    RECOVERY_NAV --> AUTON_TRAVEL_TO_EXCAVATION
    RECOVERY_NAV --> AUTON_NAV_TO_DEPOSITION

    AUTON_EXCAVATE --> RECOVERY_EXCAVATE
    RECOVERY_EXCAVATE --> AUTON_EXCAVATE

    AUTON_DEPOSIT --> RECOVERY_DEPOSIT
    RECOVERY_DEPOSIT --> AUTON_DEPOSIT

    INITIAL_SETUP --> SAFE_STOP
    READY_FOR_MISSION --> SAFE_STOP
    BEGIN_RUN --> SAFE_STOP
    LOCALISE_START --> SAFE_STOP
    AUTON_TRAVEL_TO_EXCAVATION --> SAFE_STOP
    AUTON_EXCAVATE --> SAFE_STOP
    AUTON_NAV_TO_DEPOSITION --> SAFE_STOP
    AUTON_DEPOSIT --> SAFE_STOP
    CYCLE_DECIDE --> SAFE_STOP

    RECOVERY_LOCALISATION --> SAFE_STOP
    RECOVERY_NAV --> SAFE_STOP
    RECOVERY_EXCAVATE --> SAFE_STOP
    RECOVERY_DEPOSIT --> SAFE_STOP

    SAFE_STOP --> MISSION_ENDING
