# Autonomy cycle walkthrough

This page explains one full autonomous cycle in plain language, from startup to recovery. It is written as a narrative on purpose so new members can follow the flow without memorising every topic and node first.

Important context: this page describes the **stretch** full-cycle path, not the June 2026 baseline. The current competition-first strategy is stacked partial autonomy plus robust teleop. Read [AutonomousNavigationStrategy](AutonomousNavigationStrategy) and [StateManagement](StateManagement) first, then come back here if you are working on the longer-term full-cycle path.

## The cycle at a glance

```mermaid
flowchart TD
    A[Boot and bring-up] --> B[Precheck and localisation readiness]
    B --> C[Navigate to excavation]
    C --> D[Excavate]
    D --> E[Navigate to deposition]
    E --> F[Deposit]
    F --> G[Cycle decision]
    G -->|time and health allow| C
    G -->|time or faults stop run| H[Safe stop and end]
```

## Step 1: Boot and bring-up

The run starts with the integrated bring-up launch. At this point, the objective is not motion. The objective is system coherence: TF must exist, localisation must publish, perception must produce hazards, and Nav2 lifecycle nodes must activate cleanly.

If bring-up is partial, downstream behaviour can look random even though each node appears individually healthy. Treat bring-up as an all-or-nothing contract for autonomy testing.

## Step 2: Readiness gate

Before autonomy can begin, the stack must prove it is ready. In practice, that means odometry is fresh, transforms are available, and localisation uncertainty is below threshold.

This is the point where many difficult bugs become easy to avoid. If readiness fails, do not continue to mission actions. Fix readiness first, then restart the cycle from bring-up.

## Step 3: Navigate to excavation

Once ready, Nav2 receives the excavation approach goal and starts planning. The local and global costmaps are now the active safety envelope. If hazards appear, the path is updated or recovery behaviours are triggered.

The important mental model here is that this is not one static plan. It is continuous planning and following under uncertainty.

## Step 4: Excavate

When navigation succeeds, control transitions to the excavation action contract. The excavator runs within defined limits and exits when either completion criteria are met or a bounded failure condition occurs.

This stage should always publish enough feedback to explain why it continued, succeeded, or aborted.

## Step 5: Navigate to deposition

After excavation, the rover returns to navigation mode and drives to the deposition approach pose. This stage uses the same planning and recovery machinery as outbound travel.

The purpose is consistency. If outbound and inbound travel use different assumptions, debugging becomes much harder.

## Step 6: Deposit

At deposition, the deposit action contract executes and confirms completion. This action should be deterministic and explicit about failure causes.

A deposit that silently fails is worse than a visible failure, because the cycle count can look healthy while scoring fails.

## Step 7: Decide whether to run another cycle

The cycle decision checks remaining time, fault history, and system health. If the answer is yes, the rover starts the next cycle at excavation navigation. If the answer is no, the rover enters safe stop and run end.

This decision should be simple and auditable. Hidden heuristics are difficult to trust during competition.

## Recovery behaviour during any step

Recoveries are expected and normal. The key principle is bounded retries. The system should attempt recovery in a controlled sequence, then either return to task flow or terminate safely.

Recoveries are not a separate mission. If they dominate runtime, the mission policy should terminate rather than loop indefinitely.

## What success looks like

A healthy autonomy cycle is not a perfect run with no disturbances. A healthy cycle is one where disturbances are handled predictably, logs are interpretable, and stop conditions are clear.

That is the standard this architecture is designed to hit.
