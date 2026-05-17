# Design decisions

Architecture decisions preserve intent, not just outcomes.

When a design choice is challenged or revisited, add a new decision entry if the context has changed rather than rewriting history.

## DD-001: Use terrain features for autonomy

**Decision**
Arena walls are excluded from mapping, autonomous navigation, and collision avoidance.

**Why**
Competition constraints explicitly prohibit wall-based autonomy methods.

**Consequence**
Perception and localisation must remain reliable from terrain geometry, hazard observations, and permitted fiducials.

**References**
- UK Lunabotics Rulebook (local source): `/Users/dot/lunabotics-stuff/UKLunabotics_RuleBook_v0.3_20_10_2025.pdf`
- Project context and constraints: [AGENTS.md](https://github.com/KJdotIO/innex1-rover/blob/main/AGENTS.md)

## DD-002: Local EKF + RTAB-Map SLAM ownership split

**Decision**
Local EKF owns `odom->base_footprint`, RTAB-Map SLAM owns `map->odom`.

**Why**
This split keeps local motion smooth while allowing global correction. The global EKF was removed because RTAB-Map provides better global correction via AprilTag landmarks and loop closure, eliminating the need for a separate global filter.

**Supersedes**
The original decision used a dual-EKF split (local + global). The global EKF has been replaced by RTAB-Map SLAM.

**Consequence**
Any node that assumes a different TF ownership model will create instability. RTAB-Map is now part of the critical localisation path, not an optional experiment.

**References**
- ROS frame conventions: [REP-105](https://www.ros.org/reps/rep-0105.html)
- `robot_localization` package overview (maintained index): https://index.ros.org/p/robot_localization/
- RTAB-Map ROS documentation: http://wiki.ros.org/rtabmap_ros
- Nav2 guidance for EKF-based odometry: https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html

## DD-003: RTAB-Map owns `map->odom`

**Decision**
RTAB-Map now owns `map->odom` in the active stack, handling global correction via AprilTag landmarks and loop closure.

**Supersedes**
The original decision kept RTAB-Map as a map-building tool only, with the global EKF owning `map->odom`. That split has been replaced.

**Why**
RTAB-Map provides richer global correction (landmarks, loop closure, visual features) than a standalone global EKF fed only by tag pose.

**Consequence**
Configuration must ensure only RTAB-Map publishes `map->odom`. No other node should compete for that transform.

**References**
- RTAB-Map ROS documentation: http://wiki.ros.org/rtabmap_ros
- `robot_localization` GPS integration notes (dual-filter recommendation): https://docs.ros.org/en/noetic/api/robot_localization/html/integrating_gps.html

## DD-004: Move mission orchestration to BT-first

**Decision**
Mission orchestration moves from full custom FSM logic to Behaviour Tree-first sequencing with a small top-level mission phase model.

**Why**
BTs provide clearer recovery composition, explicit retries, and easier runtime introspection for navigation-heavy autonomy.

**Consequence**
State documentation must describe BT behaviour and legacy FSM material as transition context only.

**References**
- Nav2 behaviour tree overview: https://docs.nav2.org/behavior_trees/
- Nav2 BT navigator configuration guide: https://docs.nav2.org/configuration/packages/configuring-bt-navigator.html
- BehaviorTree.CPP project docs: https://www.behaviortree.dev/

## DD-005: Prioritise explainability

**Decision**
Operational decisions, stop conditions, and recovery outcomes must be visible and explainable from logs and telemetry.

**Why**
Competition reliability depends as much on debugging speed and operator trust as on algorithm quality.

**Consequence**
When in doubt, choose the policy that can be explained and verified quickly.

**References**
- ROS 2 logging concepts: https://docs.ros.org/en/humble/Concepts/Intermediate/About-Logging.html
- ROS 2 bagging and replay basics: https://docs.ros.org/en/humble/Tutorials/Advanced/Recording-A-Bag-From-Your-Own-Node-Py.html

## DD-006: Use 2.4 GHz Wi-Fi as the competition link

**Decision**
The competition communications baseline is 2.4 GHz Wi-Fi. The USB controller plugs into the ground-control laptop, and the laptop sends ROS teleop commands over Wi-Fi to the Jetson.

**Why**
The rulebook defines the competition Wi-Fi workflow around an assigned SSID, WPA2/WPA3, a visible network, 20 MHz channel width on 2.4 GHz, no power amplifiers, and a `4,000 Kbps` average data limit. 2.4 GHz also gives better range than 5 GHz at lower data rates, which suits the control and telemetry link better than chasing peak throughput.

**Consequence**
Competition profiles should be designed for 2.4 GHz. Video must be compressed and debug traffic must stay off the link by default. Keep 5 GHz for lab use or emergency fallback only.

**References**
- [Competition-Comms-and-Operations](Competition-Comms-and-Operations)
- Intel Wi-Fi range summary: https://www.intel.com/content/www/us/en/products/docs/wireless/2-4-vs-5ghz.html

## DD-007: Filter wall returns before autonomy consumers

**Decision**
Wall returns must be removed before localisation, LIO, mapping, or autonomy costmaps consume sensor data.

**Why**
The rulebook bans using arena walls for autonomous mapping, navigation, collision avoidance, or sensing. The clean implementation is to reject wall-region data before it becomes a feature, obstacle, landmark, or map update.

**Consequence**
Crop boxes and masks must be described precisely. A crop box filters 3D point-cloud data in a spatial volume. A keepout or costmap mask may guide planning around legal or unsafe regions. It must stay out of the localisation feature path.

**References**
- PCL CropBox reference: https://pointclouds.org/documentation/classpcl_1_1_crop_box.html
- Nav2 keepout filters: https://docs.nav2.org/tutorials/docs/navigation2_with_keepout_filter.html

## DD-008: Use the OS1-128 for 360 degree LiDAR evidence

**Decision**
The Ouster OS1-128 is the planned 360 degree LiDAR. It is used for positive-obstacle evidence, general arena geometry, 360 safety, and future LiDAR-inertial odometry.

**Why**
The OS1-128 gives dense 360 degree point-cloud coverage and an onboard IMU stream. It is a good match for boulders, berm structure, longer-range obstacle shape, and LIO experiments.

**Consequence**
Close-range cameras still stay in the architecture. The OS1 vertical field of view is limited, so a level top mount will have a near-ground blind zone whose size depends on the final mount height. Crater detection and close-range terrain checks remain camera-led unless testing proves otherwise.

**References**
- Ouster OS1 Rev7 datasheet: https://data.ouster.io/downloads/datasheets/datasheet-rev7-v3p1-os1.pdf
- FAST-LIO paper: https://arxiv.org/abs/2010.08196
- FAST-LIO2 paper: https://arxiv.org/abs/2107.06829

## DD-009: Use a Teensy microcontroller for low-level IO

**Decision**
Use a Teensy microcontroller for timing-sensitive low-level IO. The exact Teensy version is still to be confirmed.

**Why**
The Jetson should run ROS, autonomy, perception, navigation, and mission logic. The Teensy should handle encoder counting, watchdog stop behaviour, simple actuator or motor-driver signalling, and low-level telemetry.

**Consequence**
The ROS-facing contracts should treat the Teensy as the embedded IO boundary. The wiki should document the data flow clearly enough that electrical and software can test it together.

**References**
- PJRC Encoder library: https://www.pjrc.com/teensy/td_libs_Encoder.html

## DD-010: Keep hazard memory short-lived

**Decision**
Planning should use live observations plus short-lived obstacle memory, not an unbounded map of everything the rover has ever seen.

**Why**
The rover needs enough memory to avoid stale sensor flicker and remember recently seen hazards, but stale obstacles should clear or decay when the evidence is old. This matches the repo’s Nav2 costmap direction and avoids filling the system with outdated terrain.

**Consequence**
Costmap settings, crater layers, and any future 3D obstacle layer should define how observations are marked, cleared, and expired.

**References**
- Nav2 Obstacle Layer: https://docs.nav2.org/configuration/packages/costmap-plugins/obstacle.html
- Nav2 Voxel Layer: https://docs.nav2.org/configuration/packages/costmap-plugins/voxel.html
- Nav2 STVL tutorial: https://docs.nav2.org/tutorials/docs/navigation2_with_stvl.html

## How to add a new decision

Use this template:

- ID: `DD-XXX`
- Decision
- Why
- Consequence
- Date and owner

Keep entries short and concrete. If it reads like marketing, rewrite it.
