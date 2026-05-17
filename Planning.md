## Planning

Planning turns "we are here" and "this looks unsafe" into actual rover motion. The source can be simulation, real sand, or an operator-selected target; the planner still has to produce a path and follow it within the rover's safety and motion limits.

We use Nav2 for this, but the competition changes what "good" looks like.

## Competition constraints

UK Lunabotics autonomy bans using the arena walls for mapping, autonomous navigation, and collision avoidance. The obstacle field is randomised and the judges are explicit that travel automation must require actual slalom-like navigation rather than a single straight dash.

That means planning must assume:

- the obstacle layout changes between runs
- local hazard data matters more than a pretty global map
- the rover may have global drift between anchor updates
- crater handling matters, not just boulder handling

## June competition baseline

For June 2026, planning should be built around four practical behaviours:

- robust teleop travel
- robust travel automation
- excavation automation in a bounded local area
- dump automation in a bounded local area

Full-cycle autonomy remains a stretch goal. Planning should not be shaped as if full-cycle autonomy is already solved.

## What Planning owns

Planning owns:

- turning goal poses into paths
- replanning when the local picture changes
- following the path within rover kinematic limits
- bounded recovery when a plan or controller run fails

Planning does not own:

- hazard extraction
- global anchoring
- mechanism control
- judge callouts or autonomy scoring logic

## Safety layers in the velocity pipeline

Nav2's velocity output passes through two safety layers before reaching the drivetrain:

1. **Collision monitor** — Nav2's built-in last-resort velocity filter. Configured with stop and slowdown polygons fed by front camera, rear camera, and lidar point clouds. Remaps `/cmd_vel` → `/cmd_vel_safe`.
2. **Velocity gate** — zeros velocity when the drivetrain is faulted, E-stopped, or motion is inhibited. Remaps `/cmd_vel_safe` → `/cmd_vel_gated`.

## Localisation readiness gate

`navigate_to_pose_gate` sits between the mission manager and Nav2's `/navigate_to_pose` action. It rejects travel goals unless start-zone localisation is confirmed ready (based on `LocalisationStartZoneStatus`). The mission manager sends goals to `/navigate_to_pose_gate`, which forwards accepted goals to Nav2's `/navigate_to_pose` internally.

## Costmaps and the current reality

Nav2 drives on costmaps.

For the current baseline, the important inputs are live point clouds and the crater grid. On `main`, the active costmap path uses raw camera and LiDAR observations rather than the older `/hazards/front` semantic path.

That is a reasonable shape for boulders and 360 safety. Crater handling now has a costmap input path, but it still needs real-world validation.

### Positive obstacles

Positive obstacles are the easier half:

- boulders
- crater rims that stand proud enough to appear as raised geometry
- anything else sticking up above the local ground estimate

A raw obstacle layer can do useful work here.

The OS1-128 should improve this once it is mounted, because it gives 360 degree positive-obstacle coverage. It still needs wall-region filtering before autonomy consumers use the cloud.

### Negative obstacles

Negative obstacles are the hard half:

- craters
- depressions
- sudden loss of support under the wheels

Standard obstacle layers are weak at this. If we can avoid rocks but still drive into craters, Nav2 is only seeing half the problem.

The repo now feeds `/crater_grid` into the costmaps. The work left is validation and tuning: detection range, false positives, clearing behaviour, and how much inflation a crater should receive.

## Short-lived hazard memory

The rover should remember recently seen hazards long enough to avoid flicker, but stale evidence should clear or decay.

Nav2 obstacle and voxel layers support marking, clearing, observation persistence, and expected update rates. Any crater layer or future 3D layer should follow the same principle: keep recent evidence, expire old evidence, and make the timing explicit in config.

## Global map versus live observations

A global map from RTAB-Map can still be useful for context, but the competition baseline must not depend on it.

For June, planning should still function if:

- RTAB-Map is disabled
- loop closure is unavailable
- the only reliable inputs are fused odom, AprilTag correction, and live depth obstacles

That is the right bias for this project.

## Goal setting and autonomy attempts

Nav2 will happily execute a goal. It will not decide which goal is legally allowed for the current scoring attempt.

That decision belongs one layer above planning.

The practical split is:

- **Teleop or semi-autonomous modes**: the operator can set up the next motion before the hands-free period begins.
- **Hands-free travel, excavate, and dump attempts**: the rover must already know what it is trying to do before autonomy is declared, or the mission supervisor must choose the next goal internally.

If the operator needs to click something once hands-free has begun, the scoring story gets shaky fast.

## Recovery policy

Recoveries are normal. Infinite recoveries are not.

Planning recoveries should be:

- few in number
- easy to explain
- time-boxed
- measurable in logs

If Nav2 spends the run spinning, backing up, and clearing costmaps, the mission supervisor should end the attempt rather than pretending that this counts as robustness.

## Current repo state

The planning stack on `main` now includes:

- Nav2 foundations with tuned costmap inflation and lean costmap publishing
- Active obstacle costmaps from front camera, rear camera, and OS1 point clouds
- `/crater_grid` wired into the global and local costmaps
- Collision monitor as the last cmd_vel safety layer
- `navigate_to_pose_gate` for localisation readiness gating
- `mission_manager` driving the shuttle-cycle FSM with bounded retries

The remaining gap is proving the perception quality on real hardware.

## What matters next

The planning priorities should be:

1. make the lightweight arena and simple rover model the default sim path
2. get reliable boulder avoidance back under that lighter setup
3. add a crater or traversability path that Nav2 can actually consume
4. only then spend time on higher-order autonomy flow

## Related pages

- [SoftwareArchitecture](SoftwareArchitecture)
- [Perception](Perception)
- [StateManagement](StateManagement)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
