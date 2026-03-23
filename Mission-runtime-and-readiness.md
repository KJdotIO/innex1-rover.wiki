# Mission runtime and readiness

Date: 23 March 2026

This page describes how the rover should behave once the contracts are in place.

It is not the same thing as [Contracts](Contracts). The contracts page answers "what must exist". This page answers "how the rover should decide whether it can start, what it is doing now, and how it hands back when something goes wrong".

Right now the repo has parts of this story, but not the whole thing. Nav2 is live. Localisation is live. The excavation and deposition action contracts exist. What is still missing is the small layer that turns those pieces into a coherent bounded-attempt runtime.

## The basic split

The runtime should be split three ways.

- contracts define what must exist and what "ready" means
- the mission runtime owns bounded attempts, handback, and failure mapping
- evidence capture records what happened so the run can be replayed and explained later

If those three things get muddled together, the rover becomes harder to reason about very quickly.

## Current truth on `main`

The current stack is closer to a navigation-capable platform than a mission-capable one.

What is already there:

- Nav2 bring-up
- AprilTag-based global correction
- local and global EKF split
- blank map server
- excavation and deposition action definitions
- a stub action server for those mechanism actions

What is not really there yet:

- a mission supervisor
- a real readiness gate
- mission-state topics
- a real mechanism bridge
- a dry-run harness for bounded attempts
- a live crater-hazard feed on `main` that is actually wired into Nav2

The current mission BT is still a shell. It has an `AlwaysSuccess` readiness placeholder and a note where mission branches should go. Nav2 is also still configured to use the stock upstream BT, not the repo BT. That means the repo has the beginnings of a mission runtime, but not a live one.

Perception is the awkward bit here. The package docs still talk as if a crater-hazard node is part of the current runtime, and there has been feature work in that direction, but `main` does not currently launch a contracted crater-hazard pipeline. So this page treats crater-aware navigation as a direction the runtime should support, not as something the `main` branch can already claim cleanly.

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

This page is not a promise that the full mission runtime is already implemented.

It is a design note for how the rover should be structured so that:

- the contracts page stays clean
- the runtime stays readable
- autonomous attempts stay bounded
- failures stay explainable
- handover does not depend on memory
