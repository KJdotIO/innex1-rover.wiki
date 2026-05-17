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

- **front depth point cloud** for close-range obstacle and terrain observations
- **OS1-128 LiDAR point cloud** for 360 degree positive-obstacle evidence and safety coverage
- **front RGB image** for AprilTag detection and operator video
- **robot-mounted compressed video** for teleop
- **crater grid** feeding Nav2 costmaps

That is enough to build a credible June stack if the execution is clean. The hardware may be stereo underneath. The software contract does not need to be.

## Current repo state

The code on `main` uses:

- raw `/camera_front/points`, `/camera_rear/points`, and `/ouster/points` as costmap observation sources
- `/crater_grid` as the crater layer input for Nav2 costmaps
- the sim robot still carries left and right mono cameras from the older stereo-first setup
- the older `hazard_detection` path still exists but is not wired into the active costmap profile
- stereo visual odometry has been removed; RTAB-Map SLAM handles global correction

The remaining gap is no longer "wire something into Nav2". The gap is proving that crater detection is good enough on the real rover, with the real camera height, lighting, and terrain.

## The jobs perception actually has

### 1. Operator vision

Teleop is still a core part of the strategy. That means perception must provide operator-facing video that is stable, compressed, and clear enough to drive from without leaning on arena cameras unless that trade-off is genuinely worth it.

This matters as much as autonomy. A bad teleop feed can quietly destroy a run.

### 2. Positive obstacle detection

Boulders are the easy half of the obstacle problem.

A live front point cloud can already do useful work here, and that is why raw `/camera_front/points` has been a sensible temporary costmap source. It is simple, fast enough, and good at telling Nav2 that a rock is in the way.

### 3. Negative obstacle detection

Craters are the hard half.

Standard obstacle marking is not naturally good at negative obstacles. A rover that avoids boulders but drives into craters is still not travel-autonomy ready.

The active repo now has a crater detection path that publishes `/crater_grid` into the Nav2 costmaps. The next question is quality: whether it detects real craters early enough, rejects noise, and stays stable under motion.

### 4. AprilTag detection

AprilTag is a localisation feature with its own perception success conditions:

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

### 6. Wall-region filtering

Perception must not pass wall returns into autonomy consumers. LiDAR and depth-camera data should be filtered so wall-region points are removed before localisation, LIO, mapping, or autonomous obstacle handling sees them.

Use precise language here:

- a crop box filters 3D point-cloud data in a spatial volume;
- a mask may be an image mask, costmap filter, or keepout zone;
- a keepout mask is a planning constraint, not a localisation landmark.

## OAK-D Pro implications

The OAK-D Pro is attractive here for practical reasons:

- active stereo helps depth on low-texture surfaces
- the RGB camera is good enough to be the default AprilTag path in the June baseline
- the mono sensors are still there if later testing shows they genuinely improve tag detection
- onboard encoding helps the teleop bandwidth story
- onboard compute can help later if you want a lightweight onboard detector

That hardware is well suited to a depth-plus-tag baseline, with clear limits.

## AprilTag design guidance

If AprilTag is meant to be a serious global anchor, the perception design should reflect that.

That means:

- prefer a rigid tag board or bundle over a lone tag if the rules allow it
- place the camera so the board is visible from a sensible start-zone routine
- detect from the front RGB stream at a resolution that is actually worth using; `1280x720` at `10-15 Hz` is a sensible starting point
- gather a short window of detections and reject outliers
- fuse only when the measurement is stable enough to earn trust

If later tests show the mono stream is clearly better, swap the detector input and move on. That is a sensor-choice tweak, not an architecture crisis.

A sloppy tag setup will look fine in diagrams and dreadful in reality.

## What the active path should be

The active perception path for June should be easy to explain:

- front and rear point clouds into Nav2 for close-range obstacle handling
- OS1-128 point cloud into Nav2 for 360 degree positive-obstacle evidence
- crater grid into Nav2 for negative-obstacle handling
- AprilTag into RTAB-Map SLAM for start-zone anchoring
- operator video encoded onboard and streamed within the comms budget
- wall-region returns filtered before autonomy consumers

In sim, the honest way to represent that is one generic front RGB-D sensor path with roughly the right field of view and rates. The simulator should match the project-facing topics and timing assumptions.

If a perception component cannot justify its place in that story, it should probably move to the experimental branch rather than the baseline.

## Related pages

- [Localisation](Localisation)
- [Planning](Planning)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)
