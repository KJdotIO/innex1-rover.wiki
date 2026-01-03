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


## SLAM (rtabmap) — and what it is *not*

SLAM (Simultaneous Localisation and Mapping) is the part that builds a map while keeping track of where we are in it.

We use RTAB‑Map as our SLAM system in ROS 2, via `rtabmap_ros`.

At a high level, RTAB‑Map typically consumes:

- Depth from the cameras (point clouds and/or depth images/rgb).
- The matching camera calibration (`CameraInfo`).
- Optional IMU or odometry to help short-term tracking.

It produces:

- A map of the environment (internal graph, plus optional occupancy/grid outputs).
- The `map → odom` transform that corrects odometry drift over time.

SLAM is *not* our collision avoidance system. It does not stop us hitting the rock directly in front of us at this instant. That's hazards + costmaps.

Given the "no wall usage" rule, SLAM should be treated as opportunistic: useful when it can track on non-wall features and/or when we have an allowed anchor (start-zone fiducials), but not something the entire autonomy strategy depends on. The primary global reference is the AprilTag beacon at the start zone. SLAM may provide additional loop closures if terrain features permit, but the system does not depend on it.



## Hazards

Depth cameras are our main "what's in front of me" sensor. Perception takes their 3D structure and turns it into a simple view: "here is where you should not drive".

For our purposes, we care about:

- **Positive obstacles**: things sticking up out of the surface, like boulders.
- **Negative obstacles**: things missing from the surface, like craters or drop-offs.

The hazards part of perception:

- Subscribes to depth data (and may use LiDAR).
- Uses depth and height information to estimate where the ground is.
- Looks for patterns that mean "solid object above the ground" or "sudden drop away from the ground".
- Outputs a set of hazard points/regions that Nav2's costmaps can treat as non-traversable.

This output is deliberately local and reactive: it should be good at "what's unsafe in front of me right now", not at producing a beautiful long-term terrain model. For craters, we'll start with obvious drop-offs and tune it with simulation and arena testing as we see how the depth cameras behave in sand.


## AprilTag / beacon detection (start-zone anchors)

We use artificial landmarks at important locations. Per the rulebook, they're only allowed at the start zone on a designated area/mounting point.

Perception does the following:

- Runs an AprilTag detector on an RGB image stream from one of the cameras.
- Produces detections that can be turned into poses in known frames (e.g. tag pose in `camera_link`, then expressed in `base_link`, `odom`, or `map`).

Tags give us geometric "anchors" in the world. These can be used for:

- Alignment at the start (so we know what "forward" is after random placement).
- Optional localisation correction when tags are visible.

Exactly how we feed tag information into behaviour or localisation is flexible, but the constraint is not: we only get anchors where the rules allow them.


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
