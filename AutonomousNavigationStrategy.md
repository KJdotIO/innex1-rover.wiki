## Autonomous navigation strategy

The rulebook is strict about walls: we cannot use them for localisation, mapping, autonomous navigation, or collision avoidance. That forces a terrain-first strategy.

To achieve full-cycle autonomy, we cannot rely on wheel odometry alone because regolith slip introduces drift quickly. Our strategy therefore runs at three layers:

1. **AprilTag** provides the global anchor, serving as the "Absolute Zero" reference.
2. **Global EKF** applies global correction from AprilTag-derived `/tag_pose` and owns `map -> odom`.
3. **RTAB-Map odometry + local EKF** handle visual odometry and sensor fusion for local smoothness (`odom -> base_footprint`).

### SLAM Strategy: Feature-Poor Does Not Mean Featureless

The Obstacle Zone is dense with 30-40cm boulders and 50cm craters. To a depth camera, these are massive, unique geometric features that provide excellent landmarks.

The key insight is loop closure. As the rover shuttles back and forth, it passes the same rocks repeatedly. RTAB-Map will recognise these features through visual loop closure, snapping the drifting odometry back to truth. This is particularly valuable in the Excavation Zone, which is the furthest point from the Start Zone. Without SLAM, we would be navigating blind at seven metres from the AprilTag, likely obscured by dust. With SLAM, the local terrain map allows precise navigation even when the global anchor is unavailable.

### Sensors and why we chose them

We run the **Luxonis OAK-D Pro** as our primary depth sensor. The OAK-D Pro was selected for its IP66 dust protection, active IR dot projector, and its ability to offload computer vision tasks to its onboard RVC2 chip.

Active stereo matters because passive vision methods are heavily dependent on natural texture. Regolith does not generally offer the sort of sharp, stable features that indoor/warehouse SLAM pipelines utilise, and we cannot just bank on potential interesting features. Active stereo gives us depth via IR projection, which is valuable even if visual odometry ends up being only intermittently useful. It creates artificial texture to help with correspondence finding, which is necessary in a low-feature environment like this one.

LiDAR is no longer part of the active navigation stack.

### What "localisation" means for us

In ROS terms, we keep the standard frame layout `map -> odom -> base_link`.

We use a layered approach with strict job descriptions:

- **Global EKF (`ekf_filter_node_map`)** owns `map -> odom` and fuses AprilTag pose corrections.
- **Local EKF (`ekf_filter_node_odom`)** owns `odom -> base_footprint` and stays smooth for planning and control.
- **RTAB-Map SLAM** builds the map and does not publish `map -> odom`.

The EKFs fuse visual odometry (`/visual_odometry`), IMU, and wheel odometry. Wheel odometry is treated as low-trust on regolith due to slip.

A reminder worth stating explicitly because it will save hours later: high covariance means low trust, low covariance means high trust.

### Visual odometry

Visual odometry is currently provided by RTAB-Map `rgbd_odometry`, publishing `/visual_odometry` for EKF fusion.

### Global correction (AprilTag + global EKF)

AprilTag detection is converted to `/tag_pose` (`PoseWithCovarianceStamped`) and fused by the global EKF. The global EKF then updates `map -> odom`.

We take advantage of the navigation beacon mounting point provided near the start zone, facing the construction zone. The rulebook explicitly allows beacons/fiducials to be mounted there for navigation purposes. That fixed landmark becomes our absolute reference for correcting any residual drift.

RTAB-Map remains responsible for map building and loop-closure support, but it is not the TF owner for `map -> odom`.

### Dual-fixed camera behaviour

While a rotating mast and dual-fixed camera strategies were both discussed, the active software path currently uses the front-facing camera topics.

### Tag-based localisation behaviour

AprilTag detection is not magic and it is not passive. The rover needs an explicit behaviour state for it.

A typical sequence looks like this:

When entering the construction/deposition side, the rover slows down and runs a short search (a controlled scan or slow rotation) to acquire the tag. Once detections are stable for a small window, the rover can optionally square up to reduce pose uncertainty, then it accepts the measurement and applies the global correction (updates `map -> odom`).

If the tag lock fails (obstructed, too far, poor view), we continue on local odometry with reduced speed and more conservative planning, and try again on the next pass.

### Shuttle Strategy

We use a shuttle strategy to minimise wheel slip. Outbound, we drive forward and maintain front hazard coverage. Inbound/reverse handling is a planned extension once rear sensing is fully integrated. This avoids unnecessary in-place turns.

Skid steering on loose regolith causes significant slip and odometry error. By eliminating in-place rotation, we preserve odometry accuracy and reduce disturbance to the surface.

Reverse-path strategy remains a design objective, but rear-camera integration is not active in the current `main` interfaces.

### Validation Metrics

We do not graduate from prototype to competition ready until we prove three things. First, drift baseline: less than 5% error over 10 metres on sand using the EKF only. Second, loop closure: successful RTAB-Map relocalisation using only rock obstacles with the AprilTag covered. Third, reverse safety: ten out of ten successful reverse traverses through the obstacle field without collision.

### References and rationale sources

- UK Lunabotics rule constraints (local file): `/Users/dot/lunabotics-stuff/UKLunabotics_RuleBook_v0.3_20_10_2025.pdf`
- Nav2 docs: https://docs.nav2.org/
- `robot_localization` package overview: https://index.ros.org/p/robot_localization/
- `robot_localization` GPS integration guide: https://docs.ros.org/en/noetic/api/robot_localization/html/integrating_gps.html
- RTAB-Map ROS docs: http://wiki.ros.org/rtabmap_ros
- ROS frame conventions (REP-105): https://www.ros.org/reps/rep-0105.html

If you want the explicit architectural trade-offs behind this strategy, see [Design-decisions](Design-decisions).
