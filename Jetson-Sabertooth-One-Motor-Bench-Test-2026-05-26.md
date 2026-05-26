# Jetson to Sabertooth one-motor bench test, 2026-05-26

This page records the first successful drivetrain bench test: one GR-WM4 motor
on Sabertooth M1, commanded from an Xbox Series X controller through the Jetson.

The final rover target is still Jetson to Teensy over USB, then Teensy to
Sabertooth and encoders. This was a direct Jetson-to-Sabertooth bench fallback
because the Teensy could not be flashed during the session.

## Result

The motor moved successfully from:

```text
Xbox controller
  -> /joy
  -> teleop_twist_joy
  -> /cmd_vel_teleop
  -> twist_mux
  -> /cmd_vel_safe
  -> velocity_gate
  -> /cmd_vel_gated
  -> drivetrain_bridge
  -> Jetson J12 UART TX
  -> Sabertooth S1
  -> M1A/M1B motor output
```

Tested throttle caps:

- `max_throttle:=0.2` worked.
- `max_throttle:=0.7` worked after the low-throttle test passed.

The controller mapping used Xbox button `9` as the enable button and the left
stick vertical axis for forward/reverse motion.

## Sabertooth setup

Sabertooth 2x32 DIP switches:

```text
1 OFF
2 OFF
3 ON
4 ON
5 ON
6 ON
```

Use:

```text
packet serial
address 128
9600 baud
```

This setup was run from a 24 V bench PSU. Revisit battery protection before
using the real LiPo pack.

## Wiring used

Logic wiring:

```text
Jetson J12 pin 8 UART TX  -> Sabertooth S1
Jetson J12 pin 6 GND      -> Sabertooth 0V
```

Power and motor wiring:

```text
Bench PSU +24 V           -> Sabertooth B+
Bench PSU 0 V / negative  -> Sabertooth B-
Motor red                 -> Sabertooth M1A
Motor black               -> Sabertooth M1B
```

Do not connect either motor wire to Jetson ground, Sabertooth `0V`, or PSU
negative. `M1A` and `M1B` are motor outputs, not ground terminals.

The Arduino is not needed for this direct bench path. Keep Arduino TX
disconnected from Sabertooth `S1`; only one device should drive `S1`.

## Direct serial smoke test

After rebooting the Jetson and powering the bench PSU, this Python one-liner
proved the UART and Sabertooth command path:

```bash
python3 -c 'import time, serial; p=lambda a,c,v: bytes([a,c,v,(a+c+v)&0x7F]); s=serial.Serial("/dev/ttyTHS1",9600,timeout=0.01); s.write(p(128,0,100)); s.flush(); time.sleep(2.0); s.write(p(128,0,0)+p(128,4,0)); s.flush(); s.close()'
```

That sends M1 forward at packet value `100` for two seconds, then stops M1 and
M2.

## Teleop launch

Use:

```bash
cd ~/innex1-rover
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch lunabot_drivetrain drivetrain_bench.launch.py \
  enable_teleop:=true \
  max_throttle:=0.2 \
  serial_protocol:=packetized \
  baud_rate:=9600
```

Once the low-throttle test is proven, `max_throttle:=0.7` was also tested
successfully on the same single-motor bench setup.

## Jetson UART note

`/dev/ttyTHS1` timed out with this kernel message after one failed session:

```text
serial-tegra 3100000.serial: Failed to enable FIFO mode: -110
serial-tegra 3100000.serial: Uart HW init failed, err = -110
```

Rebooting the Jetson recovered the UART. After reboot, `stty -F /dev/ttyTHS1 -a`
opened cleanly and the direct packet test worked at `9600` baud.

## Encoder follow-up

Encoders were not validated in this session. The next test should wire one
encoder and verify count direction before relying on stall detection or wheel
odometry.
