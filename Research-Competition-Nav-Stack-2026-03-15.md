# Competition Nav Stack: VO Removal and Arena Rebuild (March 15, 2026)

> **Historical snapshot.** This page captures a point-in-time branch investigation. The changes described here have since been merged and evolved further. Refer to [[SoftwareArchitecture]] and [[Planning]] for the current state.

## Summary

This entry documents the architectural pivot from visual odometry to a competition-proven wheel odom + IMU + AprilTag localisation strategy, and the complete arena rebuild to match the UK Lunabotics 2026 rulebook.

The core insight came from convergent evidence: Purdue's software co-lead confirmed they disable RTAB-Map odometry in simulation and only use it on real hardware. Luxonis's own OAK-D Pro guide explicitly recommends disabling VO for competition. WPI won NASA Lunabotics 2025 using ArUco markers and wheel odometry alone. The pattern is clear: in a 7.9x4.4m arena, wheel odometry drift is manageable, and VO adds failure modes without proportional benefit.

## Evidence for removing VO

### Purdue (Horizons team, 2025 competition veterans)

Direct conversation with their software co-lead:

> "We use a SLAM package called RTABMap that gave us pretty good results without a fiducial marker. RTABMap lets us do RGBD odometry quite well."

But critically:

> "SLAM algorithms rely on good features, so unless you have an extremely detailed sim that looks pretty similar to the real world, it may fail in simulation because there just aren't enough good distinct features to localize on. I would def recommend trying SLAM out in the real world."

And:

> "Yeah pretty much - we test in our school's volleyball sand pits a lot."

Translation: Purdue disables RTAB-Map VO in sim and only enables it on real sand where there are actual visual features.

### Luxonis OAK-D Pro documentation

The official Luxonis getting-started guide for VIO recommends against using visual odometry for competition navigation in small arenas, pointing to wheel odometry + fiducial markers as the proven pattern.

### WPI (2025 NASA Lunabotics winners)

Their public codebase uses ArUco markers for localisation with wheel odometry as the continuous backbone. No visual odometry in their competition configuration.

### Our own data

Over multiple test sessions, RTAB-Map VO in our Gazebo sim showed:
- Quality dropping from 627 inliers at rest to 20-40 during motion
- Consistent drift during turns (skid-steer generates motion blur)
- The flat textured sand plane has essentially zero visual features for matching

## What changed

### Architecture: before and after

**Before (experimental-rgbd-stability-handoff):**
```
wheel odom ──┐
IMU ─────────┤ EKF ── /odometry/filtered
RTAB-Map VO ─┘
AprilTag ────── Global EKF ── map→odom correction
```

**After (feat/competition-nav-stack):**
```
wheel odom ──┐
IMU ─────────┤ EKF ── /odometry/filtered
             └────────────────────────────
AprilTag ────── Global EKF ── map→odom correction
RTAB-Map ────── map building + loop closure only (no VO, no TF)
```

### Removed nodes
- `rgbd_odometry` (RTAB-Map visual odometry)
- `visual_odometry_gate` (quality gating node)
- `odom1` (VO input) from both EKFs

### EKF tuning for competition

The EKF was re-tuned for the realities of skid-steer on sand:

- **Process noise X/Y doubled** (0.05 to 0.10): Skid-steer on sand means wheel odometry drifts significantly during turns. Higher process noise makes the filter less trusting of wheel odom position and more receptive to AprilTag corrections.
- **Process noise Yaw doubled** (0.06 to 0.10): Same reasoning for heading.
- **Initial estimate covariance** added (1.0 for X/Y, 0.5 for Yaw): The rulebook specifies random start position AND direction. The EKF needs to accept the first AprilTag correction immediately without fighting.
- **Rejection threshold raised** (5.0 to 10.0): With random start, the first AprilTag measurement can have a large Mahalanobis distance. Rejecting it means never getting localised.
- **Diagnostics disabled**: The status dashboard now provides this information in a cleaner format.

### Arena rebuild

The previous arena used a 13MB mesh that was slow to render. The new arena matches the UK Lunabotics 2026 rulebook exactly:

- 7.9m x 4.4m enclosed arena with plywood walls (mu=0.3)
- Yellow builder's sand ground (mu=0.9) with procedural 1024x1024 texture
- Start zone (2m x 2.2m, top-left), construction zone (2.6m x 1.5m, bottom-left)
- Obstacle zone with slalom layout: 7 boulders + 3 craters
- Excavation zone with 30cm step-down and ramp
- Indoor fluorescent lighting (no harsh shadows)
- Single AprilTag beacon on west wall at (-3.85, 0, 0.12)

### Simulation performance optimisations

The depth camera was the primary GPU bottleneck. Changes:

| Parameter | Before | After | Rationale |
|-----------|--------|-------|-----------|
| Resolution | 640x400 | 240x150 | No VO means depth only for costmap obstacles |
| Frame rate | 15 Hz | 2 Hz | Costmap needs ~1 Hz, not 15 |
| Clip far | 10 m | 4 m | Arena is 7.9 m, 4 m is plenty |
| Physics step | 2 ms (500 Hz) | 4 ms (250 Hz) | Frees CPU for sensor rendering |
| Bridge | Single process | Split (images + point cloud) | Reduces contention |

### Costmap tuning

- `observation_persistence`: 0.3s to 3.0s (keep obstacles visible across sparse point clouds)
- `expected_update_rate`: set to 0.0 (disables the "not updated" warning spam)
- `min_obstacle_height`: 0.10 to 0.08m (catch 10cm crater rims)

### New nodes

- **costmap_ready_gate**: Publishes `/nav/costmap_ready` after 3 point cloud messages. Prevents navigating before the costmap has obstacle data.
- **status_dashboard**: One compact log line every 5s with rates, tag status, costmap state, and pose. Replaces verbose per-node logging.

### Crater model

Replaced flat visual-only circles with octagonal raised rings (8 box segments, 10cm tall, 45cm diameter). Visible to depth camera from any approach angle.

## Re-enabling VO for real hardware

When testing on real sand, re-enabling VO is straightforward:

1. In `ekf.yaml`: uncomment `odom1` (VO source) in both EKFs
2. In `localisation.launch.py`: re-add the `rgbd_odometry` node
3. Optionally: re-add the visual_odometry_gate for quality filtering

RTAB-Map is still running and building maps. The only change is whether its odometry output feeds into the EKF.

## Remaining known issues

1. **Point cloud rate still marginal** (~1-2 Hz actual vs 2 Hz requested): GPU depth rendering in Gazebo Fortress is the bottleneck. Adequate for costmap with 3s persistence.
2. **rviz2 window not appearing**: GPU contention with Gazebo ogre2 on single-GPU instances. rviz2 process starts but window may not render. Workaround: launch rviz2 before Gazebo, or use `ign gazebo -g` for sim visualisation.
3. **AprilTag detection range**: At 240px width, reliable detection only to ~2m. Sufficient since the rover regularly passes the beacon wall during shuttle operations.

## Key references

- Purdue Lunabotics software co-lead (Horizons team), direct conversation March 2026
- Luxonis OAK-D Pro VIO getting-started guide
- WPI 2025 NASA Lunabotics winning codebase (ArUco + wheel odom)
- Nav2 tuning guide: https://docs.nav2.org/tuning/index.html
- robot_localization dual-filter pattern: https://docs.ros.org/en/noetic/api/robot_localization/html/integrating_gps.html
- UCLA LEMUR AprilTag resolution study: https://uclalemur.com/blog/determining-the-ideal-resolution-for-apriltag-detection
- Gazebo sim optimisation: https://www.blackcoffeerobotics.com/blog/gazebo-simulator-5-ways-to-speedup-simulations
