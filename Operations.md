# Operations

Operations covers the commands, checks, and failure paths used when the rover is being run or debugged.

## Bring-up modes

### Navigation stack bring-up

Use the standard navigation launch path from `lunabot_bringup`. This should bring up localisation, perception inputs, Nav2 servers, and lifecycle manager in one flow.

Expected outcome:
- Nav2 lifecycle nodes reach active state.
- `bt_navigator` loads the configured tree.
- Costmaps subscribe to configured observation sources.

### Simulation bring-up

Run the simulation launch path before autonomy testing. Do not evaluate navigation reliability from partial bring-up where core topic producers are missing.

### Competition comms bring-up

Use the competition profile in [[Competition-Comms-and-Operations]].

Expected outcome:
- assigned SSID is visible;
- WPA2/WPA3 is enabled;
- 2.4 GHz channel width is `20 MHz`;
- average data rate stays below `4,000 Kbps`;
- debug streams are off unless explicitly needed.

### Inspection readiness

Use [[Competition-Inspection-and-Rulebook-Checklist]] before a judged run or hardware inspection.

Expected outcome:
- E-stop behaviour is latched and reset-not-resume is demonstrable;
- the COTS power logger and `/power/telemetry` story match;
- battery handling is written down and rehearsed;
- banned sensors and wall-use restrictions can be explained clearly;
- autonomy evidence shows onboard sensing, not uploaded obstacle locations.

## Fast pre-run checklist

Before any autonomy run, check:

1. TF chain exists and is stable (`map`, `odom`, `base_footprint`, `base_link`).
2. `/odometry/local` is publishing at expected rate.
3. Hazard topic(s) are alive and in expected frame.
4. Costmaps are receiving obstacle observations.
5. `bt_navigator` has loaded the intended XML.
6. Competition video and telemetry fit inside the bandwidth budget.
7. The operator can announce autonomy start, completion, and failure cleanly.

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

### Competition link is unstable

Typical causes:
- video stream too large
- RViz or raw point-cloud traffic crossing the link
- router placement too low or blocked
- Bluetooth controller adding avoidable 2.4 GHz noise
- wrong channel width or wrong SSID profile

### Robot behaves erratically near goals

Typical causes:
- overly aggressive controller params
- poor odometry quality in final approach
- frequent unnecessary replans

## Debug order that saves time

Use this order to avoid chasing the wrong fault:

1. Check producers (sensor/perception/localisation topics).
2. Check TF validity.
3. Check Nav2 lifecycle and BT state.
4. Check costmap content.
5. Check controller outputs.
6. Check motor/control execution.

For competition comms, check the router and bandwidth profile before changing ROS behaviour.

## Logging and replay

Capture bags for failed runs and replay them against the same launch configuration. Post-run replay is often faster than trying to infer root cause from memory during live tests.

## Documentation discipline

If a failure mode repeats twice, add it to this page with:
- symptom
- root cause
- fix

That keeps operations knowledge from living only in people’s heads.

## Related pages

- [Competition-Comms-and-Operations](Competition-Comms-and-Operations)
- [Competition-Inspection-and-Rulebook-Checklist](Competition-Inspection-and-Rulebook-Checklist)
