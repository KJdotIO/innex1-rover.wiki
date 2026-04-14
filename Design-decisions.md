# Design decisions

This page records the decisions that shape the architecture. The goal is to preserve intent, not just outcomes.

Use this page when a design choice is challenged or revisited. If the context has changed, add a new decision entry rather than rewriting history.

## DD-001: Use terrain features, not walls, for autonomy

**Decision**
We do not use arena walls for mapping, autonomous navigation, or collision avoidance.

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

## DD-005: Prioritise explainability over cleverness

**Decision**
Operational decisions, stop conditions, and recovery outcomes must be visible and explainable from logs and telemetry.

**Why**
Competition reliability depends as much on debugging speed and operator trust as on algorithm quality.

**Consequence**
When in doubt, choose the simpler policy that can be explained and verified quickly.

**References**
- ROS 2 logging concepts: https://docs.ros.org/en/humble/Concepts/Intermediate/About-Logging.html
- ROS 2 bagging and replay basics: https://docs.ros.org/en/humble/Tutorials/Advanced/Recording-A-Bag-From-Your-Own-Node-Py.html

## How to add a new decision

Use this template:

- ID: `DD-XXX`
- Decision
- Why
- Consequence
- Date and owner

Keep entries short and concrete. If it reads like marketing, rewrite it.
