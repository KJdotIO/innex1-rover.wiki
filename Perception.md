## Perception

Perception is where the rover turns raw sensor data into something useful:

- obstacles to avoid
- ground that may not be safe to drive on
- a known landmark that can reset global drift
- operator video that is actually usable in the MCC

That is deliberately broader than "run SLAM". For this competition, perception has to serve teleop, stacked partial autonomy, and any later full-autonomy attempt.

## Competition constraints

UK Lunabotics bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That rules out the usual indoor shortcuts.

The perception stack therefore has to work off:

- terrain geometry
- allowed artificial landmarks in the start zone
- robot-mounted sensing only

## June competition baseline

The perception baseline for June is intentionally plain:

- **front depth point cloud** for live obstacle observations
- **front mono image** for AprilTag detection
- **robot-mounted video** for teleop
- **optional RTAB-Map** as a map-building and analysis tool, not a competition-critical dependency

That is enough to build a credible June stack if the execution is clean.

## Current repo divergence

The code on `main` still reflects an older experimental split:

- stereo visual odometry is still active in localisation
- a `hazard_detection` path still exists in the codebase
- Nav2 costmaps currently consume raw `/camera_front/points` rather than the hazard topic

So the live code is not yet the same thing as the agreed baseline. That is a documentation and integration problem, not proof that the baseline is wrong.

## The jobs perception actually has

### 1. Operator vision

Teleop is still a core part of the strategy. That means perception must provide operator-facing video that is stable, compressed, and clear enough to drive from without leaning on arena cameras unless that trade-off is genuinely worth it.

This matters as much as autonomy. A bad teleop feed can quietly destroy a run.

### 2. Positive obstacle detection

Boulders are the easy half of the obstacle problem.

A live front point cloud can already do useful work here, and that is why raw `/camera_front/points` has been a sensible temporary costmap source. It is simple, fast enough, and good at telling Nav2 that a rock is in the way.

### 3. Negative obstacle detection

Craters are the hard half.

This is the gap the team should stop dancing around. Standard obstacle marking is not naturally good at negative obstacles. A rover that avoids boulders but drives into craters is still not travel-autonomy ready.

That means perception needs a proper crater or traversability path. The exact implementation is still open, but the requirement is not.

### 4. AprilTag detection

AprilTag is not just a localisation feature. It is a perception task with its own success conditions:

- the tag must be physically detectable from the rover geometry you actually build
- the camera used for detection must have enough resolution and enough contrast
- the software must avoid overreacting to single noisy detections

For this project, the tag should be treated as a deliberate start-zone landmarking system, not as a background process that will somehow save everything.

### 5. Optional map building

RTAB-Map still has value, especially when real hardware arrives. It can help with:

- map building
- post-test analysis
- loop-closure experiments on real terrain

What it should not be allowed to do is hold the whole June plan hostage.

## OAK-D Pro implications

The OAK-D Pro is attractive here for practical reasons:

- active stereo helps depth on low-texture surfaces
- the mono sensors are useful for tag work
- onboard encoding helps the teleop bandwidth story
- onboard compute can help later if you want a lightweight onboard detector

That does not mean every problem should be pushed onto the camera. It just means the hardware is well suited to a depth-plus-tag baseline.

## AprilTag design guidance

If AprilTag is meant to be a serious global anchor, the perception design should reflect that.

That means:

- prefer a rigid tag board or bundle over a lone tag if the rules allow it
- place the camera so the board is visible from a sensible start-zone routine
- detect from a mono stream with enough resolution to matter
- gather a short window of detections and reject outliers
- fuse only when the measurement is stable enough to earn trust

A sloppy tag setup will look fine in diagrams and dreadful in reality.

## What the active path should be

The active perception path for June should be easy to explain:

- front point cloud into Nav2 for live obstacle handling
- AprilTag into the global EKF for start-zone anchoring
- operator video encoded onboard and streamed within the comms budget
- RTAB-Map optional and non-blocking

If a perception component cannot justify its place in that story, it should probably move to the experimental branch rather than the baseline.

## Further reading

- [Localisation](Localisation)
- [Planning](Planning)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)
