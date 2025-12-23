## Planning

Planning is the layer that turns "we're here, the world looks like this" into "we'll go there, along this path". It does not talk to hardware directly. It works in poses, costmaps, and velocity commands.

We use Nav2 for planning, which gives us a standard split between global planning (overall route) and local control (following that route while dodging trouble), all wrapped in a behaviour tree.


## What Planning does

Planning owns:

- Turning high-level goals (e.g. "go to this pose in `map`") into paths.
- Continuously updating those paths as costmaps change.
- Running navigation behaviours (go to pose, follow waypoints, dock/align) through a behaviour tree.

It assumes:

- Localisation is publishing a smooth `odom → base_link`.
- SLAM is keeping `map → odom` reasonable over time.
- Perception is feeding Nav2 with obstacle and hazard observations for costmaps.


## Nav2

Nav2 takes in:

- The TF tree (`map`, `odom`, `base_link`).
- A global costmap (big-picture view)
- A local costmap (nearby hazards)
- Robot footprint and motion limits, which are used to avoid obstacles and stay within the robot's physical constraints

Nav2 then:

- Uses a global planner plugin to compute a path in `map` frame.
- Uses a controller plugin to follow that path in `odom`/`base_link`.
- Uses a behaviour tree to orchestrate "compute path → follow path → recover if needed".

Planning's visible output is a stream of `cmd_vel` commands; everything else is internal wiring and configuration.


## Further reading

- Introduction to Nav2: [Introduction to Nav2](https://docs.nav2.org/index.html)
