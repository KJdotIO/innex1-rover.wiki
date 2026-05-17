# Competition inspection and rulebook checklist

Inspection is a design problem as much as an admin task. The rover needs a clear explanation for safety, comms, power, batteries, autonomy legality, and evidence before anyone is standing in front of a judge.

The UK rulebook is the authority for numbers and restrictions. Repo READMEs and launch files explain how the software is run.

## What to bring

Bring a printed or offline copy of:

- the current UK Lunabotics rulebook;
- router and radio settings;
- manufacturer datasheets for any Bluetooth or non-Wi-Fi radio parts;
- power logger make, model, serial number, wiring position, and readout procedure;
- battery type, charger, safe handling notes, and storage plan;
- robot mass, stowed dimensions, deployed dimensions, and lifting point photos;
- autonomy sensor explanation and banned-sensor declaration;
- a one-page topic/diagram view of the live software stack.

## Robot inspection

The rover must fit the rulebook envelope in its stowed state and stay within the allowed deployed limits. Record the measured length, width, height, mass, and forward direction before inspection. Mark the forward direction on the robot clearly.

Show at least four marked lifting points. Plan one lifter per 20 kg of robot mass, then rehearse the lift before competition day. Operators may be asked to explain the lift plan during inspection, so the software team needs to know it too.

## E-stop and motion inhibit

The physical E-stop must stop motion and isolate the active subsystem power path required by the rules. It must latch. Releasing it must not restart the rover.

The software side mirrors that behaviour:

- `/safety/estop` reflects the physical E-stop state;
- `/safety/motion_inhibit` latches motion inhibit;
- `/safety/reset_motion_inhibit` is the explicit software reset path after the physical E-stop is clear.

Inspection demo:

1. Drive or command a low-speed motion test.
2. Press E-stop and show motion stops.
3. Release E-stop and show motion does not resume.
4. Publish the reset command only after confirming `/safety/estop` is false.
5. Show `/safety/motion_inhibit` returns to false.

## Power logging and batteries

The COTS power logger is an inspection item. It is not the same thing as a convenient ROS telemetry topic, even though `/power/telemetry` should mirror the reading for operators and evidence bags.

The logger should be visible or easy for judges to read, and its data should survive an E-stop. Once electrical integration is final, document the exact wiring location in the repo and wiki.

Battery handling rules to rehearse:

- charge batteries only while attended;
- store packs upright and separated;
- unplug chargers overnight;
- inspect any dropped, hot, swollen, or damaged pack;
- keep compute power and motive power assumptions written down;
- know who calls for help and where the fire-safe storage is.

## Communications

Use the competition communications page as the live checklist: [[Competition-Comms-and-Operations]].

The key facts are:

- 2.4 GHz Wi-Fi is the planned competition link;
- the UK average data limit is `4,000 Kbps`;
- SSID broadcast is required;
- hidden networks and spare backchannels are not acceptable;
- 5 GHz is not the normal competition plan;
- Bluetooth or non-Wi-Fi radio parts need printed manufacturer evidence.

## Autonomy legality

The autonomy explanation should be plain:

The rover uses onboard sensing and software running on the rover. It does not use arena walls for mapping, localisation, autonomous navigation, collision avoidance, or autonomy sensing. It does not use GPS, compass heading, ultrasonic proximity sensing, or touch sensors for obstacle avoidance. It does not receive obstacle-location uploads after the arena has been seen.

Allowed and intended inputs:

- wheel odometry;
- IMU data with no compass/magnetic heading dependency;
- AprilTag detection in the start zone;
- front and rear camera data for operator view, tag detection, and close-range hazard evidence;
- OS1-128 LiDAR for 360 degree obstacle evidence and LiDAR-inertial odometry once mounted;
- live costmaps generated from legal onboard sensor data.

Show the judge:

- `/localisation/start_zone_status`;
- AprilTag detections or tag pose output;
- `/odometry/local`;
- the filtered point cloud or obstacle evidence used by autonomy;
- the Mission Control view with passive telemetry only;
- the evidence profile that records what happened without becoming an obstacle-upload path.

## Banned or restricted sensors

Do not fit or rely on:

- GPS;
- compass or magnetic heading;
- ultrasonic proximity sensors;
- touch sensors for obstacle avoidance;
- wall-following switches, feelers, or bump wires;
- unapproved radio transmitters.

If a device contains a banned capability but we are not using it, document how it is disabled or ignored. Do this before inspection, not while standing in front of a judge.

## Mission Control conduct

Mission Control is for mission-critical equipment only. Keep phones, extra laptops, tablets, watches, and personal radio devices out of the MCC.

Autonomy attempts require clear callouts:

1. Tell the Mission Control Judge which autonomy attempt is starting.
2. Start the attempt.
3. Keep hands off controls and laptops during the attempt.
4. Announce completion or failure before touching controls again.

At the end of the run, inhibit further action, keep comms and evidence intact, and wait for the judge before disconnecting or packing down.

## Repo links

- `docs/hardware_week_runbook.md`
- `docs/jetson_runtime_profiles.md`
- `docs/mission_evidence_workflow.md`
- `src/lunabot_safety/README.md`
- `src/lunabot_localisation/README.md`
- `src/lunabot_bringup/config/runtime_profiles.yaml`
