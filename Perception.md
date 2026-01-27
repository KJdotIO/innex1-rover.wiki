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

For this project, we use a layered approach with strict job descriptions:

- **RTAB-Map** publishes `map → odom`. This is the global SLAM layer. It builds the long-term map and handles loop closure. It also integrates AprilTag detections to provide global resets. This transform jumps when we relocalise.

- **`robot_localization` (EKF)** publishes `odom → base_link`. This fuses cuVSLAM visual odometry, IMU, and wheel encoders. This transform stays smooth and is what Nav2/control use for local motion.

Perception itself doesn't usually publish TF. It makes sure all the observations it produces live in sensible frames. For example, hazards and tags can be expressed in `base_link`, `odom`, or `map` when needed, depending on who is consuming them.


## SLAM — layered approach with cuVSLAM and RTAB-Map

SLAM (Simultaneous Localisation and Mapping) builds a map while keeping track of where we are in it. We use a layered approach with two systems that have strict job descriptions.

### cuVSLAM

NVIDIA Isaac ROS Visual SLAM (cuVSLAM) runs on the Jetson Orin Nano Super. It offloads feature extraction, tracking, and bundle adjustment to the GPU, achieving 90-120 FPS at 720p with less than 15% CPU usage.

cuVSLAM publishes high-frequency visual odometry which the EKF consumes. It does not own `map → odom`. Its job is to track the thousands of IR-projected features on the sand and tell the EKF exactly how many centimetres the rover just moved.

The OAK-D Pro's active IR projection generates texture on visually uniform sand, providing trackable features where passive stereo would struggle.

### RTAB-Map

RTAB-Map subscribes to the fused odometry from the EKF and the depth images from the OAK-D Pro. It builds the global 3D map and handles loop closure when it recognises terrain features (boulders, crater edges).

RTAB-Map owns `map → odom`. When it detects the AprilTag or recognises a previously-seen landmark, it calculates the accumulated drift and shifts the `map → odom` transform to snap the rover back to its true global position.

RTAB-Map has a dedicated "Landmark" input specifically designed for AprilTag-based resets. This would require significant custom C++ work to replicate in cuVSLAM.

Critically, we map obstacles as features. We do not map walls. The boulders and crater edges in the obstacle zone provide the visual landmarks that RTAB-Map uses for loop closure.

### Why both?

If we only used cuVSLAM, we would have great odometry but no easy way to integrate the AprilTag for the "Absolute Zero" fix. If we only used RTAB-Map, the CPU would be so bogged down tracking features that the rover would react to a crater after it had already fallen into it.

By using both, we use the GPU for fast local motion and the CPU for long-term memory and tag-matching.

SLAM is *not* our collision avoidance system. It does not stop us hitting the rock directly in front of us at this instant. That's hazards and costmaps.



## Local hazard detection

Depth cameras are our main "what's in front of me" sensor. Perception takes their 3D structure and turns it into a simple view: "here is where you should not drive". This feeds into Nav2's costmaps for immediate collision avoidance.

For our purposes, we care about positive obstacles (things sticking up out of the surface, like boulders) and negative obstacles (things missing from the surface, like craters or drop-offs).

The pipeline takes depth clouds from the dual-fixed cameras and applies filtering before costmap integration. To optimise compute and bandwidth, we only enable the relevant camera for the current travel direction: the front camera for `OUTBOUND` travel (navigation and excavation) and the rear camera for `INBOUND` travel (reversing to dump).

The active IR projection from the OAK-D Pro generates artificial texture, improving depth quality on visually uniform sand. First, a voxel grid filter downsamples the point cloud to a manageable density. Then a Statistical Outlier Removal (SOR) filter removes noise points that would otherwise create phantom obstacles.

The filtered points feed into the Nav2 obstacle layer. Marking adds new obstacles to the costmap as they are detected. Clearing uses raytracing to remove obstacles that are no longer present, which is important as the rover moves and the scene changes. The inflation layer then expands obstacles by a tuned radius of 0.35 metres (robot radius plus buffer) with aggressive cost decay to ensure we do not hug rocks too closely.

This output is deliberately local and reactive: it should be good at "what's unsafe in front of me right now", not at producing a beautiful long-term terrain model.


## YOLO and Advanced Detection

While standard voxel-based depth detection is our baseline for avoiding boulders, YOLO may prove useful for more complex hazard identification, such as distinguishing crater rims from surface noise.

Our approach is to begin with regular depth for obstacle detection. If the standard voxel grid approach proves inefficient or fails to reliably identify negative obstacles, we will transition to a YOLO-based model. We intend to evaluate YOLO by training a custom model for regolith features to run on the OAK-D Pro's onboard RVC2 chip, offloading the inference from the Jetson.


## AprilTag detection (absolute ground truth)

We use artificial landmarks at important locations. Per the rulebook, they are only allowed at the start zone on a designated area/mounting point. The AprilTag provides our absolute "ground truth" reset, correcting any drift that has accumulated.

We use the `apriltag_ros` node for detection. To save compute, detection is only active when the rover is in the Start Zone or Deposition Zone. There is no point running the detector when the tag is not visible.

When a tag is detected, `apriltag_ros` produces a `pose_with_covariance` which feeds into RTAB-Map's landmark input. RTAB-Map then shifts the `map → odom` transform to snap the rover back to its true global position.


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

- Isaac ROS Visual SLAM documentation: https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_visual_slam/index.html
- RTAB-Map ROS 2 package: https://github.com/introlab/rtabmap_ros
- Luxonis OAK-D Pro datasheet: https://docs.luxonis.com/projects/hardware/en/latest/pages/DM9098pro/
