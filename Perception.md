## Perception

The perception layer is where we turn raw sensor streams into the things the rest of the stack can act on: a navigable world model, detected obstacles, and landmarks. This is where the robot starts to have an opinion about the environment instead of just forwarding sensor values.

Perception is not responsible for low-level sensor plumbing (that's Sensors) and not responsible for choosing where to drive (that's Planning). It sits in the middle: it answers "what does the world look like?" and hands that on to localisation and Nav2.


## Competition constraints (read this first)

UK Lunabotics autonomy explicitly bans using the arena walls for mapping, autonomous navigation, and collision avoidance. That includes using the walls as landmarks for SLAM, and includes "brushing" the wall with any sort of contact sensor for avoidance.

This means we can't rely on the usual "indoor robotics cheat codes" (nice straight walls, obvious corners, stable features everywhere). Our perception stack has to work off terrain features (boulders, crater edges, local relief) and artificial landmarks only where permitted (start-zone fiducials/beacon).


## What belongs in "Perception"

Perception runs a few jobs in parallel because they answer different questions:

 - Where am I over time?
    - This is map-building support for localisation and global anchoring. It keeps global drift bounded, but must not use walls as references.
- What is safe to traverse right now?
    - This is hazard detection from depth: finding obstacles above the ground and craters/drop-offs below it.
- Where is a known landmark?
    - This is AprilTag (or similar) detection for artificial landmarks like the start-zone targets allowed by the rulebook.


## Frames and ownership

Perception plugs into the standard ROS frame layout `map → odom → base_link` (see REP-105).

For this project, we use a layered approach with strict job descriptions.

### Current implementation (`main`)

- **Local EKF (`ekf_filter_node_odom`)** publishes `odom → base_footprint` for smooth local motion.
- **Global EKF (`ekf_filter_node_map`)** publishes `map → odom` and applies global correction from `/tag_pose`.
- **RTAB-Map SLAM** runs with TF publishing disabled and is used as a map builder.

Perception itself doesn't usually publish TF. It makes sure all the observations it produces live in sensible frames. For example, hazards and tags can be expressed in `base_link`, `odom`, or `map` when needed, depending on who is consuming them.


## Map-building and odometry

We currently use RTAB-Map odometry (`rgbd_odometry`) plus RTAB-Map SLAM in map-building mode.

### RTAB-Map odometry (`rgbd_odometry`)

`rgbd_odometry` publishes `/visual_odometry`, which both EKFs consume. This is the visual odometry source in the current codebase.

### RTAB-Map

RTAB-Map SLAM subscribes to fused local odometry and depth/RGB streams. It builds the map and supports loop closure, but does not own `map → odom`.

Global correction flows through the global EKF. AprilTag detections are converted into `/tag_pose` by `tag_pose_publisher` and fused by `ekf_filter_node_map`.

Critically, we map obstacles as features. We do not map walls. The boulders and crater edges in the obstacle zone provide the visual landmarks that RTAB-Map uses for loop closure.

SLAM is *not* our collision avoidance system. Immediate collision avoidance comes from hazard detection and costmaps.



## Local hazard detection

Depth cameras are our main "what's in front of me" sensor. Perception takes their 3D structure and turns it into a simple view: "here is where you should not drive". This feeds into Nav2's costmaps for immediate collision avoidance.

For our purposes, we care about positive obstacles (things sticking up out of the surface, like boulders) and negative obstacles (things missing from the surface, like craters or drop-offs).

The current pipeline takes depth clouds from the front camera and applies filtering before costmap integration.

The active IR projection from the OAK-D Pro generates artificial texture, improving depth quality on visually uniform sand. First, a voxel grid filter downsamples the point cloud to a manageable density. Then a Statistical Outlier Removal (SOR) filter removes noise points that would otherwise create phantom obstacles.

The filtered hazard points are published on `/hazards/front` and fed into Nav2 obstacle marking. Clearing uses raytracing from the full front depth cloud (`/camera_front/points`).

This output is deliberately local and reactive: it should be good at "what's unsafe in front of me right now", not at producing a beautiful long-term terrain model.


## YOLO and Advanced Detection

While standard voxel-based depth detection is our baseline for avoiding boulders, YOLO may prove useful for more complex hazard identification, such as distinguishing crater rims from surface noise.

Our approach is to begin with regular depth for obstacle detection. If the standard voxel grid approach proves inefficient or fails to reliably identify negative obstacles, we will transition to a YOLO-based model. We intend to evaluate YOLO by training a custom model for regolith features to run on the OAK-D Pro's onboard RVC2 chip, offloading the inference from the Jetson.


## AprilTag detection (absolute ground truth)

We use artificial landmarks at important locations. Per the rulebook, they are only allowed at the start zone on a designated area/mounting point. The AprilTag provides an absolute anchor to correct accumulated drift.

We use the `apriltag_ros` node for detection. To save compute, detection is only active when the rover is in the Start Zone or Deposition Zone. There is no point running the detector when the tag is not visible.

When a tag is detected, `apriltag_ros` provides detection TF and `tag_pose_publisher` converts this into `PoseWithCovarianceStamped` on `/tag_pose`. The global EKF consumes `/tag_pose` and updates `map → odom` accordingly.


## Costmap inputs (what Nav2 actually drives on)

Nav2 does not plan directly from raw depth or SLAM internals. It plans using costmaps (grids of "how bad is it to be here?").

Perception provides the observation sources those costmaps are built from:

- Depth-derived hazards give terrain-aware obstacles (boulders and crater/drop-off areas) around the rover.
- SLAM's map can be used as global context in the global costmap for long-range planning, if we choose to feed it in.

Roughly:

- The global costmap gets the big-picture structure (from SLAM's map and any static information we decide to add).
- The local costmap gets the current hazards around the rover (from depth).

Critically: costmaps can (and should) work even if SLAM is disabled or unreliable on a given run.


## Further reading

- RTAB-Map ROS 2 package: https://github.com/introlab/rtabmap_ros
- Luxonis OAK-D Pro datasheet: https://docs.luxonis.com/projects/hardware/en/latest/pages/DM9098pro/
