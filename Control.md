## Control

Control is the layer that turns `cmd_vel` into actual wheel behaviour and executes mechanism actions such as excavation and deposition.

## Packages

Control spans two packages:

- **`lunabot_drivetrain`** — Sabertooth serial bridge, velocity gate, encoder feedback, stall detection, E-stop handling.
- **`lunabot_control`** — Deposition bridge (Cytron GPIO linear actuators), Deposit action server, and the excavation action server.

## cmd_vel chain

The velocity command passes through three safety layers before reaching the motors:

```
Nav2  ──/cmd_vel──▸  collision_monitor  ──/cmd_vel_safe──▸  velocity_gate  ──/cmd_vel_gated──▸  drivetrain_bridge  ──UART──▸  Sabertooth 2x32
```

1. **Collision monitor** (`lunabot_navigation` config) — Nav2's built-in last-resort layer. If obstacle points from the front or rear depth cameras or lidar appear inside the stop or slowdown polygons, the commanded velocity is reduced or zeroed. Publishes `/cmd_vel_safe`.
2. **Velocity gate** (`lunabot_drivetrain/velocity_gate`) — Subscribes to `/cmd_vel_safe` and `/drivetrain/status`. Passes commands through only when the drivetrain is in `STATE_READY` or `STATE_DRIVING`, E-stop is clear, and motion is not inhibited. Otherwise publishes zero. Output topic: `/cmd_vel_gated`.
3. **Drivetrain bridge** (`lunabot_drivetrain/drivetrain_bridge`) — Subscribes to `/cmd_vel_gated`. Converts Twist to differential left/right throttle, sends Packetized Serial frames to two Sabertooth 2x32 controllers (addresses 128 and 129 on `/dev/ttyTHS1` at 9600 baud). Publishes `/drivetrain/status`, `/drivetrain/telemetry`, `/odom_wheels`, and `/joint_states_wheels`.

## Drivetrain bridge detail

Hardware: 4× GR-WM4-V4 brushed DC motors driven by 2× Sabertooth 2x32 motor controllers. Feedback from hall-sensor quadrature encoders on Jetson GPIO pins.

Key behaviours:

- **Encoder stall detection** — If commanded throttle exceeds `stall_throttle_threshold` (default 0.15) but measured wheel velocity stays below `stall_min_velocity_rps` (default 0.05 rps) for `stall_timeout_s` (default 2 s), the bridge transitions to `STATE_FAULT` with `FAULT_ENCODER_STALL`.
- **E-stop recovery** — When E-stop is asserted, the bridge transitions to `STATE_ESTOP` and sends stop commands. When E-stop clears, a 2-second Sabertooth re-initialisation hold occurs before returning to `STATE_READY`.
- **Command timeout** — If no `cmd_vel_gated` arrives within `command_timeout_s` (default 0.5 s), motors are stopped.

Custom messages (defined in `lunabot_interfaces`):

- `DrivetrainStatus` — state machine state, fault code, E-stop, motion inhibit, controller online flags.
- `DrivetrainTelemetry` — wheel velocities (rps), encoder ticks, controller online, fault code.
- `DrivetrainCommand` — (reserved for future direct commanding).

## Deposition bridge

`lunabot_control/deposition_bridge` drives the hopper dump sequence using Cytron MDD10A motor drivers controlling linear actuators via Jetson GPIO PWM+DIR pins.

The dump sequence (executed as a `/mission/deposit` action):

1. **Open door** — extend door actuator for `door_open_duration_s`
2. **Raise bed** — extend left+right bed actuators for `bed_raise_duration_s`
3. **Hold** — hold position for `dump_hold_duration_s`
4. **Lower bed** — retract bed actuators for `bed_lower_duration_s`
5. **Close door** — retract door actuator for `door_close_duration_s`

Safety: goals are rejected if E-stop or motion_inhibit is active. Each phase checks safety continuously and aborts immediately if a safety condition triggers.

## What Control assumes

- `cmd_vel` has already been sanity-checked by Nav2 planning (no impossible speeds).
- The TF tree and localisation are consistent. Control does not estimate pose.
- Safety topics (`/safety/estop`, `/safety/motion_inhibit`) are published by the safety layer.

