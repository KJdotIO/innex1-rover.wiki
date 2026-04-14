# Experimental RGB-D Stability Handoff (March 14, 2026)

> **Historical snapshot.** This page records the state of the stack at the time of writing. The localisation architecture has since changed (stereo VO removed, RTAB-Map SLAM now owns `map->odom`). Refer to [[Localisation]] and [[SoftwareArchitecture]] for the current state.

## Scope and intent
This report captures the current state of the camera-only autonomy stabilization effort, what was changed, what was observed in logs, and what should be done next.

Code branch pushed:
- `experimental-rgbd-stability-handoff`
- repo: `https://github.com/KJdotIO/innex1-rover`
- head commit at handoff: `42c2215`

Date context:
- Work session on **March 14, 2026 (UTC)**.

## What was changed

### 1) RGB-D data-path hardening
Files:
- `src/lunabot_localisation/launch/localisation.launch.py`
- `src/lunabot_localisation/lunabot_localisation/rgbd_stream_republisher.py`
- `src/lunabot_simulation/launch/moon_yard.launch.py`

Changes:
- Added `rgbd_stream_republisher` node to normalize front camera timestamps and republish:
  - `/camera_front/image_sync`
  - `/camera_front/depth_image_sync`
  - `/camera_front/camera_info_sync`
- Removed direct reliance on old bursty point-cloud bridge and shifted nav obstacle source to derived cloud.
- Added `rtabmap_util/point_cloud_xyz` path producing `/camera_front/points_nav`.
- Kept dedicated camera RGB-D bridge in sim (`camera_info`, `image`, `depth_image`) and removed extra raw points bridge path from active nav use.

### 2) VO/SLAM subscription simplification
Files:
- `src/lunabot_localisation/launch/localisation.launch.py`
- `src/lunabot_localisation/config/rtabmap.yaml`

Changes:
- Removed `rgbd_sync` from the critical VO/SLAM path.
- Switched `rgbd_odometry` and `rtabmap` to direct approximate sync on:
  - `/camera_front/image_sync`
  - `/camera_front/depth_image_sync`
  - `/camera_front/camera_info_sync`
- Enabled direct RGB+Depth subscription mode in `rtabmap.yaml`:
  - `subscribe_rgb: true`
  - `subscribe_depth: true`
  - `subscribe_rgbd: false`
- Kept approximate sync enabled for both VO and SLAM (`approx_sync: true`).

### 3) VO gate + health watchdog robustness
Files:
- `src/lunabot_localisation/lunabot_localisation/visual_odometry_gate.py`
- `src/lunabot_localisation/lunabot_localisation/topic_health_watchdog.py`
- `src/lunabot_localisation/launch/localisation.launch.py`

Changes:
- VO gate improvements:
  - startup optimistic sensor-health initialization
  - timeout handling
  - summary counters
- Set gate to **not require sensor-health contract for fusion gating** by default in launch:
  - `require_sensor_health: false`
  - still publishes health diagnostics
- Watchdog improvements:
  - parameterized thresholds
  - optional stamp-delta enforcement (`enforce_stamp_deltas`, default false)
  - continued rate/staleness monitoring

### 4) Nav2 tuning for clearance and deadlock reduction
File:
- `src/lunabot_navigation/config/nav2_params.yaml`

Changes:
- Obstacle input moved to `/camera_front/points_nav`.
- Adjusted obstacle filtering:
  - `observation_persistence` lowered to `0.2`
  - `min_obstacle_height` raised to `0.12`
  - `obstacle_min_range` raised to `0.35`
  - `raytrace_min_range` raised to `0.30`
- Inflation adjusted from very conservative/no-path state to a still conservative but more traversable state:
  - `inflation_radius: 1.20`
  - `cost_scaling_factor: 2.5`
- Controller target speed remains conservative (`desired_linear_vel: 0.20`).

### 5) Clean shutdown hardening
Files:
- `src/lunabot_localisation/lunabot_localisation/visual_odometry_gate.py`
- `src/lunabot_localisation/lunabot_localisation/tag_pose_publisher.py`

Changes:
- Added RuntimeError shutdown guards for intermittent:
  - `RuntimeError: Unable to convert call argument to Python object`
- This was observed during Ctrl-C shutdown under heavy pub/sub churn; now exits cleanly.

## Key observations from logs

## Stable / improved
- No stale multi-launch contamination after process cleanup.
- `rgbd_stream_republisher` stable dimensions observed:
  - `expected=424x240`
  - `stream_dim_mismatch=0`
  - `info_dim_mismatch=0`
- `rgbd_odometry` became consistently active after startup with sustained nonzero quality when stationary.
- `rtabmap` no longer showed the previous repeated exact-sync starvation pattern in this configuration.
- VO gate pass rate reached high values in stable windows (for example 95%+ in later windows).
- Local costmap sensor-origin-out-of-bounds warnings were removed in active test runs after map window/frame updates.

## Still problematic
- During movement and navigation attempts, Nav2 still shows behavior-loop failure patterns:
  - repeated `RegulatedPurePursuitController detected collision ahead`
  - periodic planner failure:
    - `GridBased: failed to create plan, no valid path found`
    - `Planning algorithm GridBased failed to generate a valid path`
  - recovery loops (`backup`, `spin`, `wait`) triggered repeatedly in some trials.
- VO quality can still degrade under motion in more difficult segments (inlier/quality drops), though this is improved from earlier severe starvation/loss cycles.
- Occasional startup watchdog warnings still appear in first window; they are now non-blocking for VO gating due `require_sensor_health: false`.

## Interpretation
- Dominant improvement achieved: **data-path integrity and VO/SLAM input continuity**.
- Dominant remaining blocker: **local planning/control interaction with perceived obstacles near route**, not pure VO starvation.

## Current state at handoff
- Code changes are committed and pushed on:
  - `experimental-rgbd-stability-handoff`
- Runtime sessions were explicitly terminated before handoff.
- No additional tests were run after this final handoff preparation request.

## Recommended next steps (priority order)

1. Run short deterministic nav trials with fixed start/goal set and record recoveries per goal.
   - Capture: success/fail, time-to-goal, number_of_recoveries, first failure reason.

2. If collision-ahead loops persist, tune controller/costmap as a pair:
   - Start by reducing near-field false positives further (range + height gates) only if safe.
   - Then tune RPP collision lookahead and cost-regulation together.

3. Add explicit instrumentation topic/log for:
   - obstacle cell count in local costmap around footprint
   - nearest obstacle distance in controller frame
   This will make “too conservative vs too noisy” decisions measurable.

4. Validate AprilTag reliability separately once nav loop is stable.
   - Keep tag updates in global correction path; avoid coupling tag instability into local control loop.

5. Build a hard acceptance gate for branch merge:
   - N consecutive goal runs without planner/controller abort loop
   - VO health above threshold during motion
   - no persistent costmap-origin or sync starvation warnings

## Notes
- There is an untracked `.factory/` directory in the main repo that was intentionally not included in commit.
- If you open a PR from `experimental-rgbd-stability-handoff`, use this report as PR context.

