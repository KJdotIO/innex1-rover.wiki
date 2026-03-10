# Operations

This page is for running, checking, and debugging the stack quickly. It is intentionally practical.

## Bring-up modes

### Navigation stack bring-up

Use the standard navigation launch path from `lunabot_bringup`. This should bring up localisation, perception inputs, Nav2 servers, and lifecycle manager in one flow.

Expected outcome:
- Nav2 lifecycle nodes reach active state.
- `bt_navigator` loads the configured tree.
- Costmaps subscribe to configured observation sources.

### Simulation bring-up

Run the simulation launch path before autonomy testing. Do not evaluate navigation reliability from partial bring-up where core topic producers are missing.

## Fast pre-run checklist

Before any autonomy run, check:

1. TF chain exists and is stable (`map`, `odom`, `base_footprint`, `base_link`).
2. `/odometry/filtered` is publishing at expected rate.
3. Hazard topic(s) are alive and in expected frame.
4. Costmaps are receiving obstacle observations.
5. `bt_navigator` has loaded the intended XML.

If one of these fails, fix that first. Do not tune planner/controller before data-path health is confirmed.

## Common failures and likely causes

### Nav2 is up but robot does not move

Typical causes:
- bad or stale localisation
- blocked costmap around robot
- BT action failing and repeatedly recovering
- command arbitration or motor path issue downstream of `cmd_vel`

### Costmaps look empty when they should not

Typical causes:
- topic name mismatch
- QoS incompatibility
- wrong sensor frame or missing transforms
- perception node not running

### Robot behaves erratically near goals

Typical causes:
- overly aggressive controller params
- poor odometry quality in final approach
- frequent unnecessary replans

## Debug order that saves time

Use this order to avoid chasing ghosts:

1. Check producers (sensor/perception/localisation topics).
2. Check TF validity.
3. Check Nav2 lifecycle and BT state.
4. Check costmap content.
5. Check controller outputs.
6. Check motor/control execution.

## Logging and replay

Capture bags for failed runs and replay them against the same launch configuration. Post-run replay is often faster than trying to infer root cause from memory during live tests.

## Documentation discipline

If a failure mode repeats twice, add it to this page with:
- symptom
- root cause
- fix

That keeps operations knowledge from living only in people’s heads.
