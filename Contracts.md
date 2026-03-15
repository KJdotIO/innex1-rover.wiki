# Interface contracts

Date: 15 March 2026

This page freezes the interface expectations for the June 2026 competition baseline.

The point of a contracts page is not to collect topic names like trading cards. It is to let people work separately without quietly building against different assumptions. That matters even more on this project now that the stack has been cut down for June and the handover risk is real.

If an interface changes on purpose, this page and the CI contract JSON should be updated in the same change set. If code and this page disagree, the mismatch should be called out directly rather than shrugged off.

## How to read this page

This page separates four different things that had started to blur together.

The first is the stable June baseline. That is what new work should target. The second is supporting interfaces. Those are useful, but the baseline should not collapse without them. The third is compatibility baggage on `main`. Those things exist today, but they are not the shape new work should depend on. The fourth is experimental interfaces. They are welcome, but they stay off the critical path until they prove they belong.

There is one naming rule running through the whole page. The project-facing contract should stay functional and hardware-agnostic. Driver and vendor topics can be remapped underneath. The project contract should not force the rest of the stack to care whether the source was sim, an OAK, or something else. The same rule applies to actuation. Custom motors do not change the top-level drive contract. `cmd_vel` is still `cmd_vel`.

## Stable June baseline

The June baseline is built around a small outer shell: IMU, wheel odom, one front camera path, front depth points, fused odometry, a single drive command path, Nav2 travel action, and the two mechanism actions. That is the part of the system other people should be able to assume exists.

The important camera decision for June is this: drop stereo visual odometry from the baseline and go back to a simpler front RGB-D camera contract. AprilTags should use the front RGB image and camera info by default. The left-mono path can come back later if testing proves it is genuinely better, but it should not be the thing that makes the contracts harder to follow now.

### Sensors and front-camera interfaces

| Interface | Type | Producer of record | Minimum useful rate | Freshness rule | Environment | Notes |
|-----------|------|--------------------|---------------------|----------------|-------------|-------|
| `/imu/data_raw` | `sensor_msgs/msg/Imu` | IMU driver or sim IMU bridge | `50 Hz` minimum, higher is better | Treat as stale after `0.2 s` without updates | Both | This is the project IMU contract whether the source is an OAK IMU, a standalone IMU, or sim. Do not expose vendor-specific IMU topics above the adapter layer. |
| `/odom` | `nav_msgs/msg/Odometry` | Wheel odom node or sim drive plugin | `20 Hz` minimum, `50 Hz` preferred | Treat as stale after `0.25 s` without updates | Both | This is the continuous local motion source. It should not jump. |
| `/camera_front/image` | `sensor_msgs/msg/Image` | Front RGB driver or sim bridge | `10 Hz` minimum for AprilTag localisation, `15 Hz` preferred | Treat as stale after `0.5 s` during localisation or teleop | Both | This is the default June image path for AprilTags and for any ROS-side operator view tooling. |
| `/camera_front/camera_info` | `sensor_msgs/msg/CameraInfo` | Front RGB driver or sim bridge | Same timestamp family as the paired image stream | Must accompany the image stream | Both | Stable camera-info contract for the front RGB path. |
| `/camera_front/points` | `sensor_msgs/msg/PointCloud2` | Front depth driver or sim RGB-D bridge | `5 Hz` minimum, `10-15 Hz` preferred | Below `5 Hz` is degraded. Treat as stale after `0.5 s` without updates | Both | This is the current baseline obstacle input for Nav2. New navigation work should assume this exists. |

The current June plan does not require a rear camera, a right mono camera, or a stereo image pair. If any of those return later, they should be added because they earned their place, not because they happened to be available in a driver package.

### Localisation outputs and TF ownership

| Interface | Type | Producer of record | Minimum useful rate | Freshness rule | Environment | Notes |
|-----------|------|--------------------|---------------------|----------------|-------------|-------|
| `/odometry/filtered` | `nav_msgs/msg/Odometry` | Local EKF | `20 Hz` minimum, `50 Hz` preferred | Treat as stale after `0.25 s` without updates | Both | Main local fused odom output for navigation and control. |
| `/odometry/global` | `nav_msgs/msg/Odometry` | Global EKF | `10 Hz` minimum, `20-50 Hz` preferred | Treat as stale after `0.5 s` without updates | Both | Global fused pose used by Nav2 and debugging. It may jump when a tag correction is accepted. |
| `/tag_pose` | `geometry_msgs/msg/PoseWithCovarianceStamped` | AprilTag pose bridge | Event-driven | No periodic rate requirement | Both | Legal global-correction input. One good observation is worth more than a stream of noisy ones. |

The TF ownership rules should stay simple. `map -> odom` belongs to the global EKF. `odom -> base_footprint` belongs to the local EKF. `base_footprint -> base_link` belongs to the URDF and `robot_state_publisher`. Sensor frames below `base_link` also belong to the URDF and `robot_state_publisher`. Exactly one subsystem should own each of those links. If two nodes both think they publish the same link, that is not "redundancy". It is a bug.

### Planning and drive-control interfaces

| Interface | Type | Producer of record | Minimum useful rate | Freshness rule | Environment | Notes |
|-----------|------|--------------------|---------------------|----------------|-------------|-------|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | One final command arbiter, or one single active source if no arbiter exists yet | When actively driving, refresh at `10 Hz` or higher | The drive side should safe-stop if commands go stale for about `0.25 s` | Both | The top-level drive contract stays `Twist` even with custom motors. Wheel-level motor details belong below this boundary. |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | Nav2 | Action contract, not a streaming topic | Not applicable | Both | Travel-automation contract for the mission layer and operators. |
| `/joint_states` | `sensor_msgs/msg/JointState` | Robot driver or sim drive plugin | `20 Hz` minimum | Treat as stale after `0.5 s` without updates | Both | Required for `robot_state_publisher` and basic model-state tooling. |

If a command mux or arbiter exists, it owns `/cmd_vel`. If no arbiter exists yet, launch still needs to guarantee that only one subsystem is writing the final drive command at a time. Teleop and autonomy should not be allowed to fight over the same topic and hope timing sorts it out.

### Mechanism action contracts

| Interface | Type | Producer of record | Environment | Notes |
|-----------|------|--------------------|-------------|-------|
| `/mission/excavate` | `lunabot_interfaces/action/Excavate` | Mechanism action server | Both | The action definition in `lunabot_interfaces` is already a sensible contract. New mechanism implementations should conform to it rather than inventing parallel versions. |
| `/mission/deposit` | `lunabot_interfaces/action/Deposit` | Mechanism action server | Both | Same rule as excavation. The result and feedback fields are already useful and generic enough to survive mechanism redesign. |

These two actions are stronger than they look. They already carry modes, timeouts, reason codes, and useful feedback. That is exactly the sort of thing worth preserving because it makes handover and debugging less miserable.

## Camera operating profiles

The camera contract is only half the story. For async work and real tuning, people also need a sane starting point for resolution and rate.

For travel and obstacle avoidance, the baseline should stay modest. Front depth feeding `/camera_front/points` should start around `640x400` or `640x480` equivalent depth at `10-15 Hz`. Pushing that higher before the compute budget is proven is usually a good way to make everything worse at once.

For AprilTag start localisation, the priority is tag reliability rather than raw frame rate. A good starting point is front RGB at around `1280x720` and `10-15 Hz`, then only pushing higher if the board size and stand-off distance genuinely demand it. The robot is allowed to move within the start zone to localise, so this acquisition step does not need to be optimised for fast-motion tag tracking.

For operator streaming, the target should be a separate compressed transport concern rather than a promise that the ROS image topic itself will be perfect for teleop. Start around `848x480` or `960x540` at `15 Hz`, compress properly, and keep the average comms budget comfortable rather than flirting with the `4,000 Kbps` cap.

For RTAB-Map or other RGB-D experiments, start conservative. Something like `640x400` or `640x480` at `10 Hz` is a better first test than assuming the machine will happily chew through higher resolutions just because the camera can produce them.

These are starting points, not commandments. The point is to stop the camera discussion from collapsing into "max everything and see what breaks".

## Supporting interfaces

These interfaces are useful and will probably remain in the repo, but the June baseline should not depend on them in order to claim it works.

| Interface | Type | Why it is support rather than bedrock |
|-----------|------|----------------------------------------|
| `/camera_front/depth_image` | `sensor_msgs/msg/Image` | Useful for RGB-D consumers and experiments, but the agreed June navigation baseline is built around `/camera_front/points`, not the raw depth image. |
| `/follow_waypoints` | `nav2_msgs/action/FollowWaypoints` | A useful Nav2 tool, but not a hard June dependency. The mission layer should not quietly assume it exists unless it really needs it. |
| Rear camera topics | camera streams | Desirable for shuttle behaviour and teleop, but not frozen yet. |

## Compatibility baggage and current mismatches on `main`

This section exists because `main` still carries a few interfaces and assumptions that do not match the agreed June direction. Pretending they already match only makes async work more confusing.

| Current interface or behaviour | What it means now | How to treat it |
|--------------------------------|-------------------|-----------------|
| `/camera_front_left` and related mono topics | Still present in sim and localisation launch because of the older stereo VO path. | Treat these as compatibility baggage for now, not as part of the stable June contract. |
| `/camera_front_left/camera_info_synthetic` | The current localisation launch still uses a synthetic camera-info publisher for the left mono stream. | Temporary shim only. New code should not depend on this topic. |
| `/visual_odometry` and `/visual_odometry/gated` | `main` still launches stereo visual odometry and still fuses gated VO into both EKFs. | Legacy baseline baggage for now. Do not build new core features on the assumption that VO will stay in the critical path. |
| `/visual_odometry/healthy` | Published by the VO gate. | Same treatment as the rest of the VO stack. Useful for experiments, not part of the stable June shell. |
| `/hazards/front` | Still published by `hazard_detection.py`. | Do not make new baseline navigation work depend on this. The active Nav2 path already consumes `/camera_front/points` directly. |

The aim here is not to deny reality. These things do exist on `main`. The point is to stop new work quietly baking them in as if they were settled June requirements.

## Experimental interfaces

Experiments are welcome. They just should not become hidden dependencies.

| Interface | Type | Why it stays experimental |
|-----------|------|---------------------------|
| `/visual_odometry` | `nav_msgs/msg/Odometry` | Could still prove useful on real hardware, but has not earned a permanent June role. |
| `/visual_odometry/gated` | `nav_msgs/msg/Odometry` | Same reason as above. |
| `/visual_odometry/healthy` | project-defined status topic | Useful if VO is under test, but not part of the stable outer shell. |
| `/map` | `nav_msgs/msg/OccupancyGrid` | Helpful context, but travel automation should not collapse without a live map topic. |
| `/hazards/front` | `sensor_msgs/msg/PointCloud2` | A plausible future contract for crater-aware or semantic hazards, but the current implementation is not the stable June navigation path. |
| `/nav/costmap_ready` | readiness topic | Useful if a proper readiness gate lands, but not yet stable on `main`. |
| Future crater or traversability outputs | likely point cloud, grid, or semantic mask | Very likely needed eventually, but the message shape should be chosen after the approach is proven, not before. |

The rule here is simple. Experiments can feed logs, dashboards, and side-by-side testing. They should not quietly become a hard dependency for competition behaviour until this page is updated and the rest of the stack is shown to work with them.

## Mission status should be simpler than it was heading

The old page was drifting towards half a dozen separate scalar mission topics: state, mode, attempt type, time remaining, cycle count, and failure reason. I do not think that is the right direction.

For async work, one structured mission-status message is cleaner than a small cloud of loosely related topics. The next proper step should be a single `lunabot_interfaces/msg/MissionStatus` published on `/mission/status`. That message should carry the current run mode, current attempt type, current phase, time remaining, cycle count, a small readiness summary, and the last failure code or text. One message is easier to log, easier to display, and much harder to desynchronise.

Until that message exists, the mission supervisor should still conceptually distinguish at least `TELEOP_ALLOWED`, `LOCALISE_START`, `AUTO_TRAVEL_ACTIVE`, `AUTO_EXCAVATE_ACTIVE`, `AUTO_DUMP_ACTIVE`, `SAFE_STOP`, and `RUN_COMPLETE`. What it should not do is spawn a new scalar topic every time somebody wants one more dashboard light.

## Rates and freshness are part of the contract

One of the weaker parts of the older contract page was that it gave names and types, but not much sense of timing. For async work, rate and freshness matter. A topic that technically exists but only wakes up when it feels like it is not a healthy dependency.

The rate numbers in this page are not meant to be dogma. They are meant to be the minimum level at which another person can build against the interface without stepping on a trap door. If a subsystem temporarily runs below those numbers in a test, fine. It should still be treated as degraded rather than normal.

## CI enforcement gap

The current CI contract JSON is still too small for the real system, and it is still enforcing one of the wrong things first. It should be expanded to cover the stable June baseline rather than the leftovers.

At minimum, CI should eventually enforce:

- `/imu/data_raw`
- `/odom`
- `/camera_front/image`
- `/camera_front/camera_info`
- `/camera_front/points`
- `/odometry/filtered`
- `/odometry/global`
- `/tag_pose`
- `/cmd_vel`
- `/navigate_to_pose`
- `/joint_states`
- `/mission/excavate`
- `/mission/deposit`
- `TF map -> odom`
- `TF odom -> base_footprint`
- `TF base_footprint -> base_link`

Once the small competition supervisor lands, `/mission/status` should move from planned to enforced. What should not remain in pride of place is `/hazards/front` as if that were still the centre of the baseline.

## Practical contract decision

The important decision is not a naming detail. It is this: the June baseline should freeze around a small set of interfaces that support teleop, travel automation, excavation automation, and dump automation. Everything else should be treated as support, compatibility baggage, or experiment until it proves it belongs.

That is not glamorous work. It is still worth doing, because clear contracts are one of the few things that genuinely make handover easier instead of just sounding organised.
