## Planning

Planning is the layer that turns "we're here, the world looks like this" into "we'll go there, along this path". It does not talk to hardware directly. It works in poses, costmaps, and velocity commands.

We use Nav2 for planning, which gives us a standard split between global planning (overall route) and local control (following that route while dodging trouble), all wrapped in a behaviour tree.


## Competition constraints (what changes vs normal Nav2)

UK Lunabotics autonomy bans using the arena walls for mapping, autonomous navigation, and collision avoidance. So the classic "static map + AMCL + global plan that hugs walls" approach is off the table.

Planning must assume:
- The world changes run-to-run (random obstacles).
- The global frame may drift (wheel slip), with corrections provided by SLAM loop closures on terrain features and the start-zone AprilTag anchor.
- The only thing we really trust moment-to-moment is the local hazard picture.


## What Planning does

Planning owns:

- Turning high-level goals (e.g. "go to this pose") into paths.
- Continuously updating those paths as costmaps change.
- Running navigation behaviours (go to pose, follow waypoints, recover) through a behaviour tree.

It assumes:

- Localisation is publishing a smooth `odom → base_footprint`.
- Perception is feeding Nav2 with obstacle and hazard observations for costmaps.
- `map → odom` may exist (from SLAM or anchoring), but planning must still function if it is absent or unreliable.


## Costmaps: what Nav2 actually uses

Nav2 does not plan directly from raw depth or SLAM internals. It plans using costmaps (grids of "how bad is it to be here?").

For us, the costmaps are built primarily from live observations:

- Hazard point cloud (`/hazards/front`): terrain-aware obstacle marking.
- Front depth cloud (`/camera_front/points`): raytrace clearing of stale obstacles.

SLAM's occupancy grid can be fed into the global costmap as extra context, but it is not required for basic navigation. A pretty global map is nice; not hitting rocks is nicer.


## Nav2 in our stack

Nav2 takes in:

- The TF tree (`map`, `odom`, `base_footprint`, `base_link`).
- A global costmap (big-picture view).
- A local costmap (nearby hazards).
- Robot footprint and motion limits, which are used to avoid obstacles and stay within the robot's physical constraints.

Nav2 then:

- Uses a global planner plugin to compute a path (typically in `map` frame if available).
- Uses a controller plugin to follow that path (typically in `odom`/`base_link`).
- Uses a behaviour tree to orchestrate "compute path → follow path → recover if needed".

Planning's visible output is a stream of `cmd_vel` commands; everything else is internal wiring and configuration.


## Goal setting (semi-autonomous vs fully autonomous)

Nav2 will happily drive to a goal pose, but it won't decide which goal pose makes sense for the mission. That decision lives above planning (state management).

We support two practical modes:

- Semi-autonomous: an operator provides a goal (e.g. click a pose in the excavation zone), then Nav2 runs the travel.
- Fully autonomous: the mission manager selects goals automatically (typically from a small set of pre-defined waypoints / zones), then sends them to Nav2 without human input.

For "hands-free" attempts, anything that counts as sending commands (including "click-to-goal") must be treated carefully: either it happens before the hands-free period starts, or it is done entirely by the robot.


## Failure and recovery (what we expect Nav2 to do)

Nav2 includes recovery behaviours for when planning or control fails (clear costmap, replan, rotate in place, etc.). We should assume these will happen in the obstacle field and design for it.

The recovery strategy should be time-boxed. If the rover spends half the run spinning and clearing costmaps, it's not "robust", it's just sightseeing.


## Further reading

- Introduction to Nav2: https://docs.nav2.org/index.html
- REP-105 frames: https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst
