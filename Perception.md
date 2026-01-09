## Perception

The perception layer is where we turn raw sensor streams into the things the rest of the stack can act on: a navigable world model, detected obstacles, and landmarks. This is where the robot starts to have an opinion about the environment instead of just forwarding sensor values.

Perception is not responsible for low-level sensor plumbing (that's Sensors) and not responsible for choosing where to drive (that's Planning). It sits in the middle: it answers "what does the world look like?" and hands that on to localisation and Nav2.


## Competition constraints (read this first)

UK Lunabotics autonomy explicitly bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That includes using the walls as landmarks for SLAM, and includes "brushing" the wall with any sort of contact sensor for avoidance.

This means we can't rely on the usual "indoor robotics cheat codes" (nice straight walls, obvious corners, stable features everywhere). Our perception stack has to work off terrain features (boulders, crater edges, local relief) and artificial landmarks only where permitted (start-zone fiducials/beacon).


## What belongs in "Perception"

Perception runs a few jobs in parallel because they answer different questions:

- Where am I over time?
    - This is SLAM and/or global anchoring. It keeps our global position reasonable, but in this competition it must not use walls as references.
- What is safe to traverse right now?
    - This is hazard detection from depth and LiDAR: finding obstacles above the ground and craters/drop-offs below it.
- Where is a known landmark?
    - This is AprilTag (or similar) detection for artificial landmarks like the start-zone targets allowed by the rulebook.


## Frames and ownership

Perception plugs into the standard ROS frame layout `map → odom → base_link` (see REP-105).

For this project:

- AprilTag-based global correction publishes `map → odom`. This transform shifts when we detect the beacon and apply a global pose correction.

- `robot_localization` publishes `odom → base_link`. This transform stays smooth and is what Nav2/control use for local motion.

Perception itself doesn't usually publish TF. It makes sure all the observations it produces live in sensible frames. For example, hazards and tags can be expressed in `base_link`, `odom`, or `map` when needed, depending on who is consuming them.


## SLAM (rtabmap) — global mapping and drift correction

SLAM (Simultaneous Localisation and Mapping) is the part that builds a map while keeping track of where we are in it. Its purpose is long-term localisation and drift correction.

We use RTAB‑Map as our SLAM system in ROS 2, via `rtabmap_ros`, running in RGB-D mode (visual plus depth). The front RGB-D camera and odometry feed into RTAB‑Map, which extracts SURF or ORB features from the scene. Memory management is important for long runs: we enable the Working Memory (WM) versus Long-Term Memory (LTM) system to prevent CPU overload as the map grows.

RTAB‑Map produces the `map → odom` transform that corrects odometry drift over time. Critically, we map obstacles as features. We do not map walls. The boulders and crater edges in the obstacle zone provide the visual landmarks that RTAB‑Map uses for loop closure.

SLAM is *not* our collision avoidance system. It does not stop us hitting the rock directly in front of us at this instant. That's hazards and costmaps.



## Local hazard detection

Depth cameras are our main "what's in front of me" sensor. Perception takes their 3D structure and turns it into a simple view: "here is where you should not drive". This feeds into Nav2's costmaps for immediate collision avoidance.

For our purposes, we care about positive obstacles (things sticking up out of the surface, like boulders) and negative obstacles (things missing from the surface, like craters or drop-offs).

The pipeline takes depth clouds from both the front and rear cameras and applies filtering before costmap integration. First, a voxel grid filter downsamples the point cloud to a manageable density. Then a Statistical Outlier Removal (SOR) filter removes noise points that would otherwise create phantom obstacles.

The filtered points feed into the Nav2 obstacle layer. Marking adds new obstacles to the costmap as they are detected. Clearing uses raytracing to remove obstacles that are no longer present, which is important as the rover moves and the scene changes. The inflation layer then expands obstacles by a tuned radius of 0.35 metres (robot radius plus buffer) with aggressive cost decay to ensure we do not hug rocks too closely.

This output is deliberately local and reactive: it should be good at "what's unsafe in front of me right now", not at producing a beautiful long-term terrain model.


## AprilTag detection (absolute ground truth)

We use artificial landmarks at important locations. Per the rulebook, they are only allowed at the start zone on a designated area/mounting point. The AprilTag provides our absolute "ground truth" reset, correcting any drift that has accumulated.

We use the `apriltag_ros` node for detection. To save compute, detection is only active when the rover is in the Start Zone or Deposition Zone. There is no point running the detector when the tag is not visible.

When a tag is detected, `apriltag_ros` produces a `pose_with_covariance` which feeds into `robot_localization`. This is treated as a discontinuous jump rather than a smooth correction, effectively resetting the global pose to match the known tag location.


## Costmap inputs (what Nav2 actually drives on)

Nav2 does not plan directly from raw depth or SLAM internals. It plans using costmaps (grids of "how bad is it to be here?").

Perception provides the observation sources those costmaps are built from:

- 2D LiDAR gives fast, near-field obstacle detections in a single plane.
- Depth-derived hazards give terrain-aware obstacles (boulders and crater/drop-off areas) around the rover.
- SLAM's map can be used as global context in the global costmap for long-range planning, if we choose to feed it in.

Roughly:

- The global costmap gets the big-picture structure (from SLAM's map and any static information we decide to add).
- The local costmap gets the current hazards around the rover (from LiDAR and depth).

Critically: costmaps can (and should) work even if SLAM is disabled or unreliable on a given run.


## Further reading

- RTAB‑Map ROS wrapper overview: http://wiki.ros.org/rtabmap_ros
- RTAB‑Map ROS 2 package source: https://github.com/introlab/rtabmap_ros
