## Control

Control is the layer that turns `cmd_vel` into actual wheel behaviour and executes mechanism actions such as excavation/deposition contracts.


## What Control does

Control owns:

- Converting `cmd_vel` (linear and angular velocity in `base_link`) into per-wheel commands (steering angles and wheel speeds).
- Enforcing velocity and acceleration limits at the actuator level.
- Exposing any low-level feedback we care about (wheel speeds, faults, etc.).
- Hosting excavation/deposition action servers (`/mission/excavate`, `/mission/deposit`) as mechanism stubs.

It assumes:

- `cmd_vel` has already been sanity-checked by Planning (no impossible speeds).
- The TF tree and localisation are consistent. It does not estimate pose on its own.


## Control data flow

In simple terms:

- Nav2 publishes `cmd_vel` (`geometry_msgs/msg/Twist`) in `base_link` frame.
- A motor controller node listens to `cmd_vel` and computes:
  - Steering angles for each wheel.
  - Drive speeds for each wheel.
- A hardware interface takes those commands and drives the motors.
- Wheel feedback (e.g. `JointState` or a custom message) is published so the odometry node can update wheel odom, closing the loop back into localisation.

The current `lunabot_control` package includes material action stubs and a simple client sequence for bench and CI testing. Drive control remains provided by the base rover stack/simulation plugins.

