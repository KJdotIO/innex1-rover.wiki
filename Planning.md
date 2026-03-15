## Planning

Planning is the layer that turns "we are here" and "this looks unsafe" into actual rover motion. It should not care whether the data came from simulation, real sand, or an operator-selected target. Its job is to produce a path and follow it without doing anything stupid.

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

## Costmaps and the current reality

Nav2 does not drive on aspiration. It drives on costmaps.

For the current baseline, the important input is still the live front point cloud. On `main`, the active costmap path is raw `/camera_front/points` rather than the older `/hazards/front` semantic path.

That is a perfectly reasonable temporary choice for boulders. It is not a complete answer for craters.

### Positive obstacles

Positive obstacles are the easier half:

- boulders
- crater rims that stand proud enough to appear as raised geometry
- anything else sticking up above the local ground estimate

A raw obstacle layer can do useful work here.

### Negative obstacles

Negative obstacles are the hard half:

- craters
- depressions
- sudden loss of support under the wheels

Standard obstacle layers are weak at this. If we can avoid rocks but still drive into craters, that does not mean Nav2 is broken. It means the traversability layer is unfinished.

That is the biggest planning and perception gap in the current stack.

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

## Current repo divergence

The repo on `main` still uses the stock Nav2 `navigate_to_pose` behaviour tree. The mission BT shell exists, but it is not the active default.

So the planning stack today is best described as:

- solid Nav2 foundations
- active obstacle costmaps from raw front depth
- mission orchestration still in transition

That is not a disaster. It just means the next work should be focused and not romantic.

## What matters next

The planning priorities should be:

1. make the lightweight arena and simple rover model the default sim path
2. get reliable boulder avoidance back under that lighter setup
3. add a crater or traversability path that Nav2 can actually consume
4. only then spend time on higher-order autonomy flow

## Further reading

- [SoftwareArchitecture](SoftwareArchitecture)
- [Perception](Perception)
- [StateManagement](StateManagement)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
