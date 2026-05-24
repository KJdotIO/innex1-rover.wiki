# Hardware integration readiness

Date: 29 April 2026

The main electrical parts are available or arriving, so the software work needs to make the first week back on hardware a validation and tuning week, not a week spent discovering missing software boundaries.

## Current competition baseline

Keep the June baseline narrow:

1. safe and reliable teleop
2. strict E-stop and motion-inhibit behaviour
3. bench-testable drivetrain, deposition, excavation, power, and comms profiles
4. bounded travel, excavation, and dump automation
5. full autonomy as stretch only

This matches the rulebook scoring better than betting everything on a fragile full-cycle autonomy attempt. Stacked partial autonomy can score `375` points, and reliable berm productivity can make up large autonomy gaps.

## Rulebook constraints that drive software

- The robot has a 20-minute run and must move within 5 minutes.
- Setup is limited to 10 minutes, so boot, comms, preflight, and readiness must be fast.
- Average communications utilisation must stay at or below `4,000 Kbps`.
- Arena camera use costs points; robot-originating video should be the default.
- The E-stop must physically isolate the battery from active subsystems and reset must not resume motion by itself.
- The power meter/data logger must remain readable after E-stop.
- GPS and compass use are not allowed; IMU is allowed if magnetic heading is disabled or ignored.
- Autonomy scoring requires clear hands-free boundaries and judge callouts.

## Hardware now on the integration path

| Area | Hardware | Software implication |
|------|----------|----------------------|
| Drivetrain | 2x Sabertooth Dual 2x32A, Gimson worm gear motors with encoders, Teensy microcontroller | Embedded IO boundary, real encoder acquisition, wheel odometry, stall detection |
| Deposition | Cytron MD10C/MDD10A-class motor drivers, 24V linear actuators | Explicit PWM mode, neutral startup, actuator timing plus feedback/fault hooks |
| Excavation | StepperOnline 24V geared BLDC motor | Needs a real BLDC controller/ESC adapter; do not treat as a brushed motor |
| Safety | COTS latching E-stop | Physical input publisher for `/safety/estop`, reset-safe recovery, preflight checks |
| Power | 4S/6S LiPo packs, COTS power meter, buck regulators | Battery profile, voltage/current/energy telemetry, low-voltage policy |
| Comms | GL.iNet Slate Plus router | 2.4 GHz competition profile, assigned SSID workflow, compressed video, bandwidth checks |

## Must-fix command-chain issue

The intended drivetrain command path is:

```text
/cmd_vel -> collision_monitor -> /cmd_vel_safe -> velocity_gate -> /cmd_vel_gated -> drivetrain_bridge
```

Current code has `velocity_gate` publishing `/cmd_vel_gated`, but `drivetrain_bridge` still subscribes to `/cmd_vel_safe`. That bypasses the final software gate and must be fixed before any real drivetrain motion.

Tracked by [#272](https://github.com/KJdotIO/innex1-rover/issues/272).

## Issue board updates

New hardware-readiness issues:

| Issue | Purpose |
|-------|---------|
| [#272](https://github.com/KJdotIO/innex1-rover/issues/272) | Fix drivetrain bridge to consume gated velocity commands |
| [#273](https://github.com/KJdotIO/innex1-rover/issues/273) | Implement drivetrain encoder acquisition and wheel odometry update path |
| [#274](https://github.com/KJdotIO/innex1-rover/issues/274) | Add physical E-stop input publisher and reset-safe recovery checks |
| [#275](https://github.com/KJdotIO/innex1-rover/issues/275) | Add excavation BLDC hardware adapter and bench test profile |
| [#276](https://github.com/KJdotIO/innex1-rover/issues/276) | Reconcile Cytron MD10C deposition wiring and actuator feedback |
| [#277](https://github.com/KJdotIO/innex1-rover/issues/277) | Add power and battery telemetry contract with low-voltage policy |

Existing issues updated with hardware-readiness notes:

| Issue | Update |
|-------|--------|
| [#200](https://github.com/KJdotIO/innex1-rover/issues/200) | Extend preflight for drivetrain, E-stop, mechanisms, power, and comms |
| [#259](https://github.com/KJdotIO/innex1-rover/issues/259) | Add mocks for Sabertooth, encoders, E-stop, Cytron, BLDC, and power telemetry |
| [#199](https://github.com/KJdotIO/innex1-rover/issues/199) | Split real hardware launch into bench-safe profiles |
| [#191](https://github.com/KJdotIO/innex1-rover/issues/191) | Keep first-motion profile conservative and gated |
| [#262](https://github.com/KJdotIO/innex1-rover/issues/262) | Define GL.iNet/video/comms competition profile |
| [#261](https://github.com/KJdotIO/innex1-rover/issues/261) | Use the concrete purchased parts list in subsystem handoff specs |
| [#172](https://github.com/KJdotIO/innex1-rover/issues/172) | Keep Jetson competition runtime strict and lean |
| [#81](https://github.com/KJdotIO/innex1-rover/issues/81) | Add mission-day callouts for partial autonomy, comms, E-stop, and power readout |

## Work order before hardware access

1. Confirm the Teensy-facing drivetrain and actuator IO contract.
2. Add or finish mock adapters for all hardware-facing nodes.
3. Extend preflight so it reports hardware readiness, not just ROS graph existence.
4. Define bench launch profiles for safety-only, drivetrain, deposition, excavation, power/comms, and full competition hardware.
5. Write exact first-week hardware test commands and expected observations into the relevant issues.

## Teensy motor IO update

The software branch `feature/teensy-motor-io` now treats the Teensy 4.1 as the
competition motor IO boundary, while keeping the direct Jetson-to-Sabertooth
path available for bench fallback.

The selected hardware path is:

```text
/cmd_vel_safe
  -> velocity_gate
  -> /cmd_vel_gated
  -> teensy_drivetrain_bridge
  -> USB serial
  -> Teensy 4.1
  -> Sabertooth Packet Serial / encoders
```

Bring-up command:

```bash
ros2 launch lunabot_drivetrain drivetrain_bench.launch.py \
  bridge_backend:=teensy \
  serial_port:=/dev/teensy_motor_io \
  max_throttle:=0.2
```

Use modern Sabertooth Packet Serial with CRC for field firmware. Configure both
Sabertooths in DEScribe before powered motion: serial timeout, conservative
ramping, and per-channel soft current limit of `<=10 A`. Do not rely on runtime
current-target commands as the first safety line.

Open inspection item: the repo electrical notes currently keep compute live
through E-stop, but UK Lunabotics 2026 v1.0 wording says E-stop isolates
batteries from active subsystems. Resolve this before inspection.

## First week back with the rover

Recommended order:

1. Safety-only bringup: E-stop input, motion inhibit, no motor output.
2. Router/comms bringup: assigned SSID workflow, 2.4 GHz at 20 MHz, WPA2/WPA3, bandwidth check.
3. Drivetrain lifted: one wheel or one side at a time, low throttle only.
4. Encoder validation: hand-spin and powered-spin counts, direction signs, counts per revolution.
5. Low-speed floor test: conservative throttle cap and immediate E-stop verification.
6. Deposition bench test: linear actuators unloaded, then loaded.
7. Excavation motor bench test: only after the BLDC controller interface is confirmed.
8. Power logging test: voltage/current/energy visible before, during, and after E-stop.
9. Rosbag every meaningful run.

## Deprioritised for now

These should not block hardware integration:

- full-run autonomy polish
- extra SLAM/VIO experiments beyond the selected competition path
- heavy simulation/world beautification
- nonessential sensor experiments
- broad architecture rewrites

The board should now bias toward safe bringup, repeatable bench tests, and partial-autonomy scoring.
