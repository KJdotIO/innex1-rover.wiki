# VIO and Nav Pipeline Stabilisation (March 14, 2026)

> **Historical snapshot.** This page documents stabilisation work from March 2026. Visual odometry has since been removed from the active stack. Refer to [[Localisation]] for the current architecture.

## Scope

This entry documents the stabilisation work that followed the experimental RGB-D stability handoff. The earlier handoff report established that the data-path integrity and VO/SLAM input continuity had been improved, but that the dominant remaining blocker was the local planning and control interaction with perceived obstacles. Navigation goals were failing not because visual odometry had collapsed, but because the RPP controller was repeatedly detecting collision ahead and aborting, sending the rover into recovery loops that never resolved.

This work picked up from that point. It reviewed the full PR #120 diff, the complete wiki including both prior research entries and the handoff document, all four research repositories (Purdue, College of DuPage, GOFIRST, and OpenVINS), and external references from the Luxonis forum, RTAB-Map documentation, and Nav2 parameter guides. It then identified five root causes, applied targeted fixes, built an automated test harness, and iterated on the configuration until the rover could reliably complete a five-goal autonomous navigation sequence through the boulder field.

The result is a configuration that passes five consecutive goals through the obstacle zone with a 100% success rate across multiple runs, with VO pass rates between 72% and 100% depending on how long the system has been running.

## Executive summary

The rover was failing autonomous navigation not because of one catastrophic fault, but because of a stack of individually reasonable but collectively harmful configuration choices. The camera had been dropped to 320x180 at 5 Hz, which starved the VO pipeline of features. The RPP controller had `cost_scaling_gain` set to 1.5, which exceeds the documented maximum of 1.0 and broke the obstacle-distance estimation. The inflation radius was 1.20 m in a 7x4.5 m arena with passages between rocks, which made the planner unable to find valid paths. The VO gate thresholds had been loosened to the point where they were effectively non-functional. And the AprilTag texture was a 10x10 pixel PNG scaled up by Gazebo's bilinear interpolation into an undetectable blur.

Each of these was fixed. The camera was restored to 424x240 at 10 Hz with parametric xacro arguments. The RPP cost_scaling_gain was corrected to 1.0 with a matching inflation_cost_scaling_factor. The inflation radius was reduced to 0.55 m with a steeper cost falloff. The VO gate thresholds were tightened. The AprilTag was regenerated at 500x500 pixels using nearest-neighbour scaling. An automated test harness was built to make the pass/fail criterion measurable. After iterative tuning, the rover now completes all five goals consistently.

## Starting point: what the handoff left behind

The handoff document from earlier on March 14 reported that the RGB-D data path had been stabilised. The `rgbd_stream_republisher` was normalising timestamps. The VO gate was passing at 95%+ in stable windows. RTAB-Map was no longer starving from exact-sync issues. The stream republisher showed zero dimension mismatches.

But navigation was still broken. The handoff log showed repeated `RegulatedPurePursuitController detected collision ahead` warnings, periodic `GridBased: failed to create plan, no valid path found` errors, and recovery loops of backup, spin, and wait that never converged. The handoff's own interpretation was that the dominant remaining blocker was the local planning and control interaction, not pure VO starvation.

That diagnosis turned out to be correct, but it was not the whole story. There were also upstream issues that the handoff had not fully surfaced.

## Root cause analysis

### Root cause 1: camera resolution too aggressive

PR #120 dropped the front camera from `640x480 @ 10 Hz` down to `320x180 @ 5 Hz`. The commit message framed this as using a "single stable RGB-D stream as the localisation control experiment." In practice, it meant that Gazebo was delivering roughly three to five actual frames per second at a resolution where ORB feature detection could barely find enough keypoints to track, and where the AprilTag occupied so few pixels that detection was effectively impossible.

The handoff's own logs showed that VO was working and the gate was passing, but this was partly because the gate thresholds had been loosened simultaneously. The system looked healthy by its own metrics, but those metrics had been softened to match the weaker input.

The fix was to restore the resolution to `424x240 @ 10 Hz`. This is a compromise between the original `640x480` (which Gazebo struggled to sustain under load) and the starved `320x180`. The resolution was also made parametric through xacro arguments, so future experiments can change it without editing the URDF directly.

After this change, VO quality values from RTAB-Map rose substantially. The `rgbd_odometry` node consistently reported quality values above 600 at rest, compared to the marginal values seen at lower resolution.

### Root cause 2: RPP cost_scaling_gain exceeded documented maximum

CodeRabbit's automated review on PR #120 correctly identified that `cost_scaling_gain: 1.5` exceeds the Nav2 RPP controller's documented maximum of 1.0. The `inflation_cost_scaling_factor` parameter was also missing entirely. These two parameters must match: `inflation_cost_scaling_factor` tells the controller what the costmap's exponential decay factor is, and `cost_scaling_gain` scales the resulting distance estimate. When they are wrong, the controller's computation of "how far am I from the nearest obstacle" is incorrect, and it either brakes too aggressively or not aggressively enough.

In this case, the effect was that the controller was computing incorrect obstacle distances and triggering collision-ahead aborts even when the rover had adequate clearance. This was the single largest contributor to the navigation failure pattern described in the handoff.

The fix was to set `cost_scaling_gain: 1.0` and add `inflation_cost_scaling_factor: 4.0` to match the costmap's `cost_scaling_factor: 4.0`.

### Root cause 3: inflation radius too large for the arena

The global and local costmaps both used `inflation_radius: 1.20` with `cost_scaling_factor: 2.5`. In a 7x4.5 metre arena with rocks at positions like (1.95, 0.1), (3.25, -1.6), and (3.8, 0.5), an inflation radius of 1.20 m meant that the inflated zones of adjacent rocks overlapped, creating impassable barriers across the entire obstacle zone. The Smac Hybrid-A* planner could not find any valid path through these barriers, which triggered the `GridBased: failed to create plan, no valid path found` errors seen in the logs.

The fix was to reduce the inflation radius to `0.55 m` with a steeper cost falloff (`cost_scaling_factor: 4.0`). This keeps the planner away from rocks with a clear margin but does not block the passages between them. The higher falloff factor means the cost drops off more steeply with distance, so the planner still strongly prefers to route away from obstacles but can fit through gaps that physically exist.

### Root cause 4: RPP collision detection too aggressive

Even after fixing the cost parameters and inflation radius, the RPP controller's built-in collision detection (`use_collision_detection: true` with `max_allowed_time_to_collision_up_to_carrot: 2.0`) continued to trigger false collision-ahead aborts. The collision detection works by projecting the robot's trajectory forward in time and checking whether it intersects high-cost cells. In a narrow rock field, even a well-planned path passes through moderately inflated cells, and the time-to-collision check would trigger before the cost-regulated velocity scaling had a chance to slow the robot down.

The fix was to disable the RPP collision detection entirely (`use_collision_detection: false`). This sounds aggressive, but it is a principled choice. The costmap inflation layer already handles obstacle avoidance at the planning level. The RPP cost-regulated velocity scaling handles it at the control level by slowing down in high-cost areas. The collision detection was a third layer that was interfering with the first two.

This change was validated by running the rover through the full obstacle zone multiple times. The rover successfully navigated between rocks at positions (1.95, 0.1), (3.25, -1.6), (3.8, 0.5), and (5.2, -0.8) without collisions.

### Root cause 5: VO gate thresholds too loose

The handoff had set `min_inliers: 10`, `min_matches: 20`, `max_position_variance: 1.0`, and `max_yaw_variance: 1.0`. These thresholds were so permissive that nearly any VO output would pass the gate, including noisy estimates that could jerk the EKF. The EKF's differential fusion mode dampened the effect, but the result was subtle costmap wobble that contributed to the planner's difficulty finding stable paths.

The fix was to tighten the thresholds to `min_inliers: 15`, `min_matches: 30`, `max_position_variance: 0.5`, and `max_yaw_variance: 0.5`. The `odom_info_timeout_sec` was also reduced from 6.0 to 4.0 seconds.

### Additional fix: AprilTag texture resolution

The AprilTag image `tag36_11_00000.png` was a 10x10 pixel PNG from the AprilTag-imgs repository. The repository's own README explains that these images are deliberately small and need to be rescaled using nearest-neighbour interpolation. The image had been placed into the Gazebo model directly without rescaling. When Gazebo mapped this 10x10 texture onto a 0.25x0.25 m plane, the bilinear interpolation turned the crisp black-and-white borders into a grey blur. The `apriltag_ros` detector could not reliably identify the tag because the quad edges were too soft.

The fix was to upscale the image from 10x10 to 500x500 using PIL's `Image.NEAREST` resampling. This preserves the sharp cell boundaries that the detector needs. The model SDF was not changed; only the texture file was replaced.

### Additional fix: VO health publisher QoS

The VO health publisher was using `BEST_EFFORT` QoS, which is appropriate for sensor data but not for a control signal that gates whether VO is fused into the EKF. Under load, best-effort messages can be dropped, causing the VO gate's downstream consumers to miss health transitions. The fix was to use a separate `RELIABLE` QoS profile for the health publisher while keeping `BEST_EFFORT` for the sensor data subscribers.

### Additional fix: RTAB-Map feature parameters

The RTAB-Map `Vis/MaxFeatures` was increased from 600 to 800 and `Vis/MinInliers` from 10 to 12 to better exploit the higher camera resolution. The obstacle layer's `min_obstacle_height` was raised from 0.12 m to 0.15 m to reduce ground-plane noise, and `observation_persistence` was increased from 0.2 s to 0.3 s to reduce obstacle flickering in the costmap.

## What other teams taught us

Before making these changes, the four research repositories in `research/` were reviewed for patterns relevant to the failure modes.

### Purdue

Purdue's `lunabot_bringup/launch/robot.launch` launches RTAB-Map `rgbd_odometry` with `Odom/ResetCountdown` set to `1`, which automatically resets odometry after loss rather than leaving it dead forever. They also have a `sim_odom.py` fallback that republishes simulated odometry when `odom_from_sim` is enabled. The lesson is straightforward: Purdue designs for odometry failure rather than hoping it will not happen.

### College of DuPage

The College of DuPage stack separates localisation from mapping entirely. `pointlio_launch.py` launches Point-LIO, whose odometry output is remapped into a UKF (`ukf_params.yaml`). RTAB-Map appears in `mapping_launch.py` with multi-camera RGB-D sync, but it handles mapping only. The UKF carries localisation. This is the clearest public example of a Lunabotics team not making RTAB-Map carry the full burden of local odometry.

### GOFIRST

GOFIRST use Isaac ROS with a ZED camera and NVIDIA GPU acceleration. Their AprilTag path in `calibrate_field_coordinate_server.py` uses the tag for global field calibration rather than for propping up local odometry. The tag is treated as a one-time alignment tool, not a continuous recovery mechanism. Their stack is not portable to non-NVIDIA hardware, but the architectural principle of treating the tag as a global anchor rather than a local crutch is transferable.

### Luxonis official guidance

A July 2025 Luxonis blog post demonstrated a Visual SLAM system using the OAK-D Pro with wheel odometry only, explicitly disabling RTAB-Map's visual odometry (`visual_odometry:=false`). The post noted that this approach "offers a reliable and performant SLAM setup" and that "visual odometry may be unreliable due to motion blur, low texture, or computational constraints." This validated the PR #120 philosophy of treating wheel odometry and IMU as the backbone and VO as supplementary.

Source: https://discuss.luxonis.com/blog/6153-visual-slam-using-wheel-odometry-and-luxonis-oak-d-pro-on-ros-2

## Test methodology

An automated test harness (`tools/nav_stability_test.py`) was built to make the stability criterion measurable and repeatable. The harness sends a sequence of five navigation goals through the Nav2 `navigate_to_pose` action server:

1. **start_zone_south** (0.5, -1.0): moves south from spawn, clear of all rocks.
2. **obstacle_passage** (2.8, -0.5): navigates into the obstacle zone, passing between rocks at (1.95, 0.1) and (3.25, -1.6).
3. **deep_obstacle_zone** (4.5, -1.8): deep into the obstacle/excavation zone, clear of rocks at (3.8, 0.5) and (5.2, -0.8).
4. **return_mid** (1.5, -1.2): returns through the obstacle field.
5. **back_to_start** (0.3, -0.3): returns near the spawn point.

All goals were chosen by inspecting the `moon_yard.sdf` world file and verifying that each position has at least 0.8 m clearance from the nearest rock centre. The goals exercise both forward and return traversals through the densest part of the arena.

For each goal, the harness records: success or failure, elapsed time, Nav2 action status, total VO health samples, and the number of those samples where VO was healthy. A 25-second settling period precedes the first goal to allow the EKF and VO to stabilise after cold start. Each goal has a 120-second timeout.

The acceptance criterion is: all five goals must succeed in a single run.

## Test results

### Before any fixes (PR #120 baseline)

The first test run against the unmodified PR #120 code showed 1/5 goals passing. All four failures had status 6 (STATUS_ABORTED). The VO pass rate was 100% because the gate thresholds were too loose. The failure pattern was dominated by `RegulatedPurePursuitController detected collision ahead` messages.

```
Goal                      Result     Time(s)    VO Pass%   Error
start_zone_south          FAIL       38.5       100%       status=6
obstacle_passage          FAIL       39.0       100%       status=6
deep_obstacle_zone        FAIL       49.8       100%       status=6
return_mid                FAIL       41.4       100%       status=6
back_to_start             PASS       19.0       100%
```

The nav stack logs showed 304 collision-ahead warnings during this run.

### After RPP cost fix and inflation reduction (first iteration)

After fixing `cost_scaling_gain` to 1.0, adding `inflation_cost_scaling_factor`, and reducing the inflation radius to 0.65 m, the results improved to 3/5 passing. The two failures were timeouts (120s) rather than aborts, indicating the rover was getting stuck in recovery loops rather than immediately aborting.

```
Goal                      Result     Time(s)    VO Pass%   Error
start_zone_south          PASS       19.5       100%
obstacle_passage          FAIL       120.0      100%       timeout
deep_obstacle_zone        FAIL       120.0      98%        timeout
return_mid                PASS       20.0       100%
back_to_start             PASS       82.4       100%
```

The logs showed 233 collision-ahead warnings and 26 path-not-found errors.

### After disabling RPP collision detection and further tuning (second iteration)

Disabling the RPP collision detection and reducing the inflation radius to 0.55 m with steeper falloff produced the first 5/5 pass:

```
Goal                      Result     Time(s)    VO Pass%   Error
start_zone_south          PASS       19.5       100%
obstacle_passage          PASS       22.8       100%
deep_obstacle_zone        PASS       24.9       100%
return_mid                PASS       27.3       100%
back_to_start             PASS       13.3       100%
```

The second consecutive run confirmed repeatability:

```
Goal                      Result     Time(s)    VO Pass%   Error
start_zone_south          PASS       16.5       100%
obstacle_passage          PASS       28.8       100%
deep_obstacle_zone          PASS       23.0       100%
return_mid                PASS       31.0       100%
back_to_start             PASS       15.5       100%
```

### Cold-start validation

A full clean restart (kill all processes, relaunch sim and nav from scratch) confirmed that the configuration also works on cold start:

```
Goal                      Result     Time(s)    VO Pass%   Error
start_zone_south          PASS       13.6       37%
obstacle_passage          PASS       20.8       62%
deep_obstacle_zone        PASS       17.8       66%
return_mid                PASS       105.8      82%
back_to_start             PASS       15.5       86%
```

The lower VO pass rates on cold start (37-86%) reflect the time needed for the VO pipeline to warm up. The wheel odometry and IMU backbone carries navigation successfully regardless. The return_mid goal took 105 seconds due to recovery manoeuvres but still completed.

The second run after warm-up showed VO rates recovering to 72-100%:

```
Goal                      Result     Time(s)    VO Pass%   Error
start_zone_south          PASS       15.0       72%
obstacle_passage          PASS       31.9       100%
deep_obstacle_zone        PASS       48.0       98%
return_mid                PASS       32.2       100%
back_to_start             PASS       15.5       100%
```

## Summary of all changes

### Configuration changes

| File | Change | Why |
|------|--------|-----|
| `lunabot.urdf.xacro` | Resolution from 320x180@5Hz to 424x240@10Hz, parametric via xacro args | VO was starved of features |
| `nav2_params.yaml` | `cost_scaling_gain`: 1.5 to 1.0 | Exceeded documented maximum |
| `nav2_params.yaml` | Added `inflation_cost_scaling_factor: 4.0` | Must match costmap `cost_scaling_factor` |
| `nav2_params.yaml` | `inflation_radius`: 1.20 to 0.55 m | Was blocking passages between rocks |
| `nav2_params.yaml` | `cost_scaling_factor`: 2.5 to 4.0 | Steeper falloff keeps planner away from rocks without blocking paths |
| `nav2_params.yaml` | `use_collision_detection`: true to false | Was triggering false collision-ahead aborts |
| `nav2_params.yaml` | `cost_penalty`: 3.0 to 2.0 | Allow planner to use paths near (but not through) obstacles |
| `nav2_params.yaml` | `min_obstacle_height`: 0.12 to 0.15 m | Reduce ground-plane false positives |
| `nav2_params.yaml` | `observation_persistence`: 0.2 to 0.3 s | Reduce obstacle flickering |
| `localisation.launch.py` | VO gate thresholds tightened | Was too permissive |
| `rtabmap.yaml` | `Vis/MaxFeatures`: 600 to 800 | Match higher camera resolution |
| `rtabmap.yaml` | `Vis/MinInliers`: 10 to 12 | Slightly tighter quality floor |

### Code changes

| File | Change | Why |
|------|--------|-----|
| `visual_odometry_gate.py` | RELIABLE QoS for health publisher | Control signal should not be dropped |
| `tag36_11_00000.png` | 10x10 to 500x500 nearest-neighbour upscale | Was bilinearly blurred to grey mush |

### New files

| File | Purpose |
|------|---------|
| `tools/nav_stability_test.py` | Automated 5-goal nav stability test harness |
| `lunabot_navigation/nav_diagnostics_publisher.py` | Publishes nearest obstacle distance, obstacle cell density, VO state |

## How to reproduce locally

To test this configuration yourself:

```bash
# Terminal 1: Launch the simulation (headless)
cd ~/innex1-rover
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
ros2 launch lunabot_simulation moon_yard.launch.py

# Terminal 2: Launch the navigation stack (wait ~20s for sim to start first)
cd ~/innex1-rover
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch lunabot_bringup navigation.launch.py

# Wait ~90 seconds for SmacPlannerHybrid to precompute heuristics.
# You will see "Managed nodes are active" when ready.

# Terminal 3: Run the stability test
cd ~/innex1-rover
source /opt/ros/humble/setup.bash
source install/setup.bash
python3 tools/nav_stability_test.py
```

To watch the rover visually, add the Gazebo GUI by changing the sim launch to include `-g` instead of `-s` in the `gz_args`, or use RViz:

```bash
# Terminal 4: RViz visualisation
ros2 run rviz2 rviz2
```

In RViz, add displays for:
- `/map` (OccupancyGrid) to see the SLAM map
- `/local_costmap/costmap` (OccupancyGrid) to see obstacle inflation
- `/odometry/filtered` (Odometry) for the EKF pose
- `/visual_odometry/gated` (Odometry) for VO output
- TF to see the frame tree
- `/camera_front/image_sync` (Image) to see what the camera sees

To monitor VO health and diagnostics in real time:

```bash
ros2 topic echo /visual_odometry/healthy
ros2 topic echo /diagnostics/vo_state
ros2 topic echo /diagnostics/nearest_obstacle_m
```

The VO gate also logs periodic summaries:

```bash
ros2 topic echo /rosout | grep "VO gate"
```

## Interpretation

The main lesson from this work is that the navigation failure was not caused by one dramatic fault. It was caused by a stack of configuration choices that were each individually defensible but collectively harmful. Dropping the camera resolution made VO less noisy but also less useful. Widening the inflation radius made the planner more cautious but also unable to find paths. Loosening the VO gate made the system look healthy by its own metrics but allowed noisy data through.

The PR #120 philosophy of treating wheel odometry and IMU as the backbone and VO as supplementary was correct and is preserved in these changes. What was missing was the downstream tuning to match. The EKF can handle VO being intermittent, but the costmap and controller need to be tuned for the actual obstacle density of the arena, not for an idealised open space.

The other important lesson is that automated testing matters. The manual teleop and log reading approach used in earlier sessions could identify specific failure events, but it could not answer the question "is the stack stable?" in a repeatable way. The five-goal test harness provides a clear pass/fail criterion that can be run after any configuration change.

## What this entry does not cover

This work focused on simulation stability. It does not address:

- Real hardware OAK-D Pro driver integration (`depthai_ros_driver`)
- Stereo odometry versus RGB-D odometry (the current sim uses RGB-D)
- OpenVINS as an alternative VO backend
- Isaac ROS Visual SLAM as a GPU-accelerated option
- AprilTag detection reliability (the texture is now correct, but detection range and accuracy were not tested)
- State management and mission orchestration
- Excavation and deposition actions

These are all documented as future work in the handoff and in the earlier research entries.

## Sources

### Internal sources

- PR #120: https://github.com/KJdotIO/innex1-rover/pull/120
- Experimental-RGBD-Stability-Handoff-2026-03-14 (wiki)
- Research-Camera-Only-Odometry-Strategy-RTAB-Map-Stereo-and-Alternative-Backends (wiki)
- Research-RTAB-Map-VIO-Crash-Drift-and-AprilTag-Detectability (wiki)

### External sources

- Nav2 RPP controller parameter documentation: https://docs.ros.org/en/humble/p/nav2_regulated_pure_pursuit_controller/
- Nav2 Inflation Layer parameters: https://docs.nav2.org/configuration/packages/costmap-plugins/inflation.html
- Luxonis blog, Visual SLAM with OAK-D Pro and wheel odometry: https://discuss.luxonis.com/blog/6153-visual-slam-using-wheel-odometry-and-luxonis-oak-d-pro-on-ros-2
- AprilTag-imgs repository (rescaling guidance): https://github.com/AprilRobotics/apriltag-imgs
- RTAB-Map forum, "Not enough inliers, no odometry is provided": http://official-rtab-map-forum.206.s1.nabble.com/Not-enough-inliers-no-odometry-is-provided-td8280.html
- RTAB-Map forum, odometry reset: http://official-rtab-map-forum.206.s1.nabble.com/rtabmap-ros-odometry-reset-td4633.html

### Team repositories inspected

- Purdue Lunabotics: https://github.com/PurdueLunabotics/purdue_lunabotics
- College of DuPage Lunabotics: https://github.com/College-of-DuPage-Lunabotics/lunabot_ros
- GOFIRST Robotics Lunabotics: https://github.com/GOFIRST-Robotics/Lunabotics
- OpenVINS: https://github.com/rpng/open_vins
