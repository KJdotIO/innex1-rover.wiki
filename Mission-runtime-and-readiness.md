# Mission runtime and readiness

Date: 23 March 2026

This page describes how the rover should behave once the contracts are in place.

It is not the same thing as [Contracts](Contracts). The contracts page answers "what must exist". This page answers "how the rover should decide whether it can start, what it is doing now, and how it hands back when something goes wrong".

The repo now has most of this story implemented. Nav2 is live. Localisation is live (local EKF + RTAB-Map). The mission manager implements a shuttle-cycle FSM with bounded retries, cycle limits, and safety gating. The deposition bridge serves real hardware dump sequences. The `navigate_to_pose_gate` gates travel goals behind localisation readiness.

## The basic split

The runtime should be split three ways.

- contracts define what must exist and what "ready" means
- the mission runtime owns bounded attempts, handback, and failure mapping
- evidence capture records what happened so the run can be replayed and explained later

If those three things get muddled together, the rover becomes harder to reason about very quickly.

## Current truth on `main`

The stack is now mission-capable with the following pieces in place:

What is implemented:

- Nav2 bring-up with tuned costmap inflation
- Local EKF + RTAB-Map SLAM localisation (global EKF removed)
- AprilTag landmark-based global correction via RTAB-Map
- Blank map server
- **`mission_manager`** — shuttle-cycle FSM with bounded retries (`max_nav_retries` 2, `max_excavation_retries` 1, `max_deposition_retries` 1), cycle limits (`max_shuttle_cycles` 10), and safety gating (E-stop + motion_inhibit). Uses `MissionTimer` to gate whether another cycle fits the 1200-second mission budget.
- **`navigate_to_pose_gate`** — localisation readiness gate before Nav2 travel goals
- **`deposition_bridge`** — real hardware mechanism bridge (Cytron MDD10A GPIO linear actuators) serving `/mission/deposit`
- **`drivetrain_bridge`** — Sabertooth 2x32 packetized serial motor bridge with encoder stall detection and E-stop recovery
- **`velocity_gate`** — zeros cmd_vel when drivetrain is faulted or inhibited
- **Collision monitor** — last-resort velocity safety layer between Nav2 and the drivetrain chain

What is not yet there:

- Mission-state summary topics (`/mission/state`, `/mission/cycle_count`, etc.) published as ROS topics
- A dry-run harness for bounded attempts
- A live crater-hazard feed on `main` wired into Nav2

Perception remains the gap. `main` does not currently launch a contracted crater-hazard pipeline, so crater-aware navigation is still a direction the runtime should support, not something it can claim cleanly.

## Design principles

The rover should answer four questions at all times.

- Can I start?
- What am I doing?
- What failed?
- What can the operator do next?

That sounds obvious, but it is the difference between a stack that can be run by the team and a stack that only makes sense to the person who last touched it.

The other key principle is this: bounded attempts are the right model for this rover. Travel, excavation, deposit, and relocalisation should be explicit bounded phases with clear start, progress, failure, and handback. The runtime should not assume one giant autonomy blob.

## What Nav2 should own

Nav2 should keep owning:

- `NavigateToPose`
- planning
- local control
- navigation recoveries
- lifecycle-managed navigation nodes

That is already what it is good at.

The mission runtime should not try to hide all of that inside a custom giant BT. It should sit above Nav2 and decide when a bounded attempt starts, when it is cancelled, and when the operator gets control back.

## What the mission runtime should own

The mission runtime should own:

- bounded attempt start
- bounded attempt stop
- operator handback
- failure mapping
- attempt-level timeout
- attempt-level retries
- mission-state publishing

That is a small job, but it is a very important one.

## Readiness is not a boolean shortcut

The current repo still uses a fixed Nav2 startup delay. That is useful as a stopgap, but it is not a readiness model.

A real readiness gate should decide whether it is safe to start an attempt right now.

That means checking things like:

- required nodes are alive
- required lifecycle nodes are active
- required TF links exist
- key topics are recent enough
- required actions are available
- global localisation is fresh enough when the attempt needs it
- the current mode matches the intended attempt

So readiness is not just `true` or `false`. If it fails, the rover needs to say why.

## Preflight versus runtime

This is the most important distinction to keep clean.

Preflight decides whether an attempt may start.

Runtime decides whether an active attempt may continue.

Preflight should be conservative and binary. If the system is not ready, it should refuse to start.

Runtime should continue to monitor:

- TF age
- topic freshness
- lifecycle health
- action progress
- estop and mechanism faults
- recovery exhaustion

If a runtime condition fails, the supervisor should not just print a warning and hope. It should transition to safe stop or handback and emit a stable reason code.

## Recommended mission-state surface

One summary topic is enough if it is chosen properly.

Something close to this is the right shape:

| Field | Meaning |
|-------|---------|
| `mode` | `idle`, `preflight`, `attempting`, `handback`, `fault` |
| `attempt_type` | `travel`, `excavate`, `deposit`, `relocalise` |
| `phase` | `starting`, `active`, `recovering`, `completed`, `aborted` |
| `attempt_id` | monotonic identifier or UUID-like token |
| `ready` | current start-readiness summary |
| `operator_in_control` | whether control has been handed back |
| `retry_count` | attempt-level retry counter |
| `elapsed_s` | elapsed time in the current attempt |
| `last_reason_code` | stable machine-readable reason token |
| `last_reason_detail` | short human-readable explanation |

This should stay small. Sensor age and low-level diagnostic details belong in diagnostics, not in the mission-state summary topic.

## Reason-code families

The reason codes should be stable tokens, not ad hoc prose.

Good families would be:

- `READY_*`
- `TF_*`
- `LOCALISATION_*`
- `NAV_*`
- `PERCEPTION_*`
- `MECH_*`
- `OPERATOR_*`
- `SYSTEM_*`

Examples:

- `READY_TF_MISSING`
- `READY_SENSOR_STALE`
- `LOCALISATION_TAG_TIMEOUT`
- `NAV_PLANNER_FAILED`
- `NAV_RECOVERY_EXHAUSTED`
- `PERCEPTION_CRATER_STREAM_STALE`
- `MECH_ESTOP_ACTIVE`
- `MECH_LIMIT_SWITCH_TRIPPED`
- `OPERATOR_CANCELLED`
- `SYSTEM_LIFECYCLE_INACTIVE`

The point is not to be fancy. The point is to give tests, logs, and operators one consistent language.

## Bounded attempts

Each bounded attempt should behave like a proper long-running action even if the supervisor itself is not implemented as one.

What each attempt should have:

- explicit start
- progress feedback
- explicit timeout
- explicit cancel path
- explicit final result
- one final reason code
- clean operator handback

What it should not have:

- silent infinite retries
- hidden handback
- failure explained only by log spam
- mission logic smeared into Nav2 recoveries

Travel, excavation, deposit, and relocalisation should all follow the same broad pattern even if their inner details differ.

## Evidence and replay

The runtime design should assume from the start that every bounded attempt is something you may need to replay later.

That means each dry run should record:

- `/clock`
- `/tf`
- `/tf_static`
- `/mission/state` once it exists
- mission action feedback and results
- `/diagnostics`
- the sensor topics needed for the attempt
- crater hazard topics for navigation-related attempts once those feeds are part of the active profile
- any explicit ready or fail summary output

Alongside the bag, the system should save a small manifest with:

- scenario name
- attempt type
- date and time
- git SHA
- world or field profile
- key config path
- pass or fail
- final reason code
- short human summary

That is enough to turn a mysterious failed run into something the team can actually discuss.

## Recommended execution order

If this is implemented in the least painful order, it should go like this.

1. Freeze the contracts and readiness surface.
2. Add the readiness gate.
3. Define the mission-state message and reason-code families.
4. Add the mission supervisor for bounded attempts.
5. Add the dry-run harness.
6. Make evidence capture part of the normal flow.

That sequence is deliberately unglamorous. It is also the sequence most likely to leave you with a system people can actually operate.

## What this page is not

This page is not a claim that the mission runtime is complete. The core FSM, safety gating, bounded retries, and hardware bridges are implemented. What remains is publishing mission-state topics, adding evidence capture, and wiring crater-aware navigation.

The design principles here should continue to guide extensions so that:

- the contracts page stays clean
- the runtime stays readable
- autonomous attempts stay bounded
- failures stay explainable
- handover does not depend on memory
