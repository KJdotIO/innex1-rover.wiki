Currently, we have a stack that ingests data from sensors and cascades it down to the control layer. It doesnt care whether we are traveling, digging, etc. We need a state management layer that decides what we're doing next and when to stop doing it. This is what lets us run autonomy as either individual skills (Travel/ Excavation, Deposition) or a bridged full-cycle autonomous mission.

Our strategy will be a two step process:
- Implement single skill autonomy for Travel, Excavation, and Dumping. Then
- Bridge these skills into a mission Finite State Machine (FSM) so that the rover can run a full cycle without operator input.

Nav2 can take you to a pose, but it cannot decide which pose to go to next, whether you should dig now, etc. The rulebook makes autonomy a "mode" with a strict hands free requirement and judge announcements.

# State Architecture

We will have a single ROS2 node (state_manager) that will implement the FSM and act as an orchestrator.

## Actions

We will make use of ROS2 Actions to implement the individual skills and FSM transitions. Actions are a type of ROS2 interface built on top of topics and services. An action client will send a goal to the action server, and the action server will acknowledge the goal and return a stream of feedback and a result.

Actions are a great way to implement the individual skills and FSM transitions because they:
- Provide a standardised interface for the skills and FSM transitions.
- Allow for feedback and result handling.
- Allow for easy debugging and logging.

We will treat each autonomous skill as an action server which will have a clear start/stop contract.

- Travel will be implemented by Nav2.
- Excavation will be our own implementation.
- Dumping will be our own implementation.

# High level State Machine
This is the intended mission FSM flow:

- `INITIAL_SETUP`: bringup, comms, no movement yet.
- `READY_FOR_MISSION`: waiting for the start command
- `BEGIN_RUN`: starts a timer set to ~20 minutes.
- `LOCALISE_START`: we are allowed to localise in the start zone for 5 minutes with teleop before declaring a hands-free autonomy attempt.
- `AUTON_TRAVEL_TO_EXCAVATION`: send Nav2 goal to excavation zone.
- `AUTON_EXCAVATE`: run the excavate action.
- `AUTON_NAV_TO_DEPOSITION`: send Nav2 goal to deposition zone.
- `AUTON_DEPOSIT`: run deposit action.
- `CYCLE_DECIDE`: decide repeat vs end (time remaining, faults, cycle count).
- `MISSION_ENDING`: cancel actions, zero cmd_vel, inhibit further behaviour.
- `AWAIT_REMOVAL`: robot stationary; waiting for removal.
- `SAFE_STOP`: immediate stop (no further actions), then decide whether we can recover or we end the run.
- `RECOVERY_LOCALISATION`: short recovery routine to regain a usable pose estimate, then retry localisation.
- `RECOVERY_NAV`: recovery routine when Nav2 fails (replan / clear / reset / retry), then retry navigation.
- `RECOVERY_EXCAVATE`: recovery routine when excavation fails (retract / reset / small reposition), then retry excavation.
- `RECOVERY_DEPOSIT`: recovery routine when deposit fails (re-align / reset / retry), then retry deposit.

Also, once the competition timer has started, the robot has 5 minutes to move on the mission. If the robot has not moved by the 5-minute mark, the robot is considered inoperable, and the run will end.

## Recovery

Recovery is for when a skill fails but the rover is still fundamentally fine. Instead of immediately ending the run, we do a small, bounded set of recovery behaviours and try again.

This needs to be time-boxed. If we spend half the run "recovering" then we aren't recovering, we're just slowly touring the arena.

The important rule-of-thumb:
- Recovery states loop back into the task that failed (nav, excavate, deposit, localisation).
- `SAFE_STOP` is not recovery. It is where we go when we need the robot to stop and wait, or when recovery has been exhausted.

# Stages
This describes the way we plan to implement the state machine to have full autonomy.

## Stage 1: Single skill autonomy

Travel autonomy (250):
- Operator announces hands-free start (per rulebook).
- Mission manager enters `AUTON_TRAVEL_TO_EXCAVATION` or `AUTON_NAV_TO_DEPOSITION` and sends a Nav2 goal.
- Nav2 succeeds/fails, mission manager records result and publishes it.
- Operator announces completion/failure, then may return to teleop.

Excavation autonomy (75):
- Only once we're in the excavation zone, operator announces hands-free start.
- Mission manager runs `AUTON_EXCAVATE` by calling the excavation action server.
- When complete, operator announces completion/failure, then may return to teleop.

Dump autonomy (50):
- Prior to crossing into the construction zone / before dumping, operator announces hands-free start.
- Mission manager runs `AUTON_DEPOSIT` via the deposit action server.
- When complete, operator announces completion/failure, then may return to teleop.

In this phase, it's normal to be hands-free for one skill, then go manual to reposition, then hands-free again for the next skill. That's how the scoring is written.

## Stage 2: Bridged autonomy

This is "one button, no babysitting".

Here, the operator triggers a single autonomy attempt at the start of the run, and the mission manager runs the whole sequence without any operator commands in between. That's the whole point of bridging.

- 450 requires hands-free for one entire cycle.
- 600 requires hands-free for the entire run and at least two full cycles.

Mechanically, bridging just means:
- `CYCLE_DECIDE` loops back to `AUTON_TRAVEL_TO_EXCAVATION` automatically.
- The mission manager (not the operator) decides the next goal pose and sends it to Nav2.

If a human needs to click "send next goal", it's no longer hands-free, so it's no longer a bridged attempt.

Also worth being explicit: Excavation, Dump, and Travel autonomy points can be combined with each other, but they will not be combined with Full Autonomy one Cycle (450) or Full Autonomy (600).

# Transitions (what triggers state changes)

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

# What we publish (so we can debug)
Proposed mission telemetry (minimum):

- `/mission/state` (string)
- `/mission/autonomy_mode` (TELEOP_ALLOWED vs HANDS_FREE_ACTIVE, so that if we are in hands free, teleop is disabled)
- `/mission/time_remaining_s` (time remaining in the mission in seconds)
- `/mission/cycle_count` (number of cycles completed)
- `/mission/last_failure_reason` (nav failed, excavate timeout, etc.)

## State Diagram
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

```