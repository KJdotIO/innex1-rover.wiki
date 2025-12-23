## Control

Control is the layer that turns `cmd_vel` into actual wheel behaviour. It doesn’t know about maps or tags. It just sees "drive forward at 0.3 m/s, rotate at 0.2 rad/s" and makes the hardware do that within its limits.

On this rover, Control is essentially "drive controller + hardware interface" for a four-wheel steer/drive system.


## What Control does

Control owns:

- Converting `cmd_vel` (linear and angular velocity in `base_link`) into per-wheel commands (steering angles and wheel speeds).
- Enforcing velocity and acceleration limits at the actuator level.
- Exposing any low-level feedback we care about (wheel speeds, faults, etc.).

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


