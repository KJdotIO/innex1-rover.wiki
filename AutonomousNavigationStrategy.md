## Autonomous Navigation Strategy
The rulebook makes it quite clear that wall-based localisation is not allowed. However, it does not forbid using terrain features such as boulders, crater edges, and berm geometry as landmarks. This distinction is crucial to our approach.

To achieve the 600-point Full Autonomy requirement (two or more complete cycles), we cannot rely solely on odometry, which drifts significantly on loose regolith. Our strategy therefore operates on three levels:

1. **AprilTag** provides the global anchor, serving as the "Absolute Zero" reference.
2. **RTAB-Map** uses the internal obstacles (rocks, craters) as visual landmarks to continuously correct drift when the AprilTag is not visible. It owns the `map -> odom` transform.
3. **cuVSLAM + EKF** handle high-frequency visual odometry and sensor fusion for local smoothness. The EKF owns the `odom -> base_link` transform.

### SLAM Strategy: Feature-Poor Does Not Mean Featureless

The Obstacle Zone is dense with 30-40cm boulders and 50cm craters. To a depth camera, these are massive, unique geometric features that provide excellent landmarks.

The key insight is loop closure. As the rover shuttles back and forth, it passes the same rocks repeatedly. RTAB-Map will recognise these features through visual loop closure, snapping the drifting odometry back to truth. This is particularly valuable in the Excavation Zone, which is the furthest point from the Start Zone. Without SLAM, we would be navigating blind at seven metres from the AprilTag, likely obscured by dust. With SLAM, the local terrain map allows precise navigation even when the global anchor is unavailable.

### Sensors and why we chose them

We run the Orbbec Gemini 2 XL as our primary depth sensor, mounted on a 180° rotating mast. This configuration allows the camera to maintain a continuous lock on the AprilTag regardless of the rover's chassis orientation. The 100mm baseline provides accurate depth at the 7-meter range required to resolve tags from the excavation zone.

A potential secondary depth sensor (RealSense D455 or equivalent) is mounted rear-facing to enable the shuttle strategy. The Unitree L1 LiDAR provides 360° situational awareness for emergency stops and personnel detection, though it is not the centrepiece of localisation and most likely not going to be used.

Active stereo matters because passive vision methods are heavily dependent on natural texture. Regolith does not generally offer the sort of sharp, stable features that indoor/warehouse SLAM pipelines utilise, and we cannot just bank on potential interesting features. Active stereo gives us depth via IR projection, which is valuable even if visual odometry ends up being only intermittently useful. It creates artificial texture to help with correspondence finding, which is necessary in a low-feature environment like this one.

LiDAR stays in the stack for near-field obstacle confirmation. It is not the centrepiece of localisation, but it is very good at answering "is there definitely something right there" when depth cameras are in their least helpful range (very close, odd angles, dust).

### What "localisation" means for us

In ROS terms, we keep the standard frame layout `map -> odom -> base_link`.

We use a layered approach with strict job descriptions:

- **RTAB-Map** owns `map -> odom`. It builds the global map and handles loop closure. It also integrates AprilTag detections to provide global resets.
- **`robot_localization` (EKF)** owns `odom -> base_link`. It fuses cuVSLAM visual odometry, IMU, and wheel encoders. This transform must stay smooth and continuous because planning and control depend on it for local motion.

The EKF fuses cuVSLAM visual odometry, IMU, and wheel odometry. Wheel odometry is treated as low-trust on regolith due to slip. In practical terms: wheel encoders help with short-term velocity estimation, but we do not pretend they provide reliable position over repeated manoeuvres in loose soil.

A reminder worth stating explicitly because it will save hours later: high covariance means low trust, low covariance means high trust.

### cuVSLAM

Visual odometry is provided by Isaac ROS cuVSLAM running on the Jetson Orin Nano Super. The GPU-accelerated pipeline achieves 90-120 FPS at 720p, leaving CPU headroom for Nav2 and motion control.

cuVSLAM publishes visual odometry which the EKF consumes. It does not own `map -> odom`. Its job is to track the thousands of IR-projected features on the sand and tell the EKF exactly how many centimetres the rover just moved.

Active stereo (IR projection from the Gemini 2 XL) provides trackable texture on visually uniform sand. If VSLAM degrades (dust on lens, extreme lighting), the EKF continues on IMU + wheel odometry.

### Global correction (RTAB-Map)

RTAB-Map subscribes to the fused odometry from the EKF and the depth images from the Gemini 2 XL. It builds the global 3D map and provides continuous loop closures using terrain features (rocks, craters).

RTAB-Map owns `map -> odom`. When it detects the AprilTag or recognises a previously-seen landmark, it calculates the accumulated drift and shifts the `map -> odom` transform to snap the rover back to its true global position.

We take advantage of the navigation beacon mounting point provided near the start zone, facing the construction zone. The rulebook explicitly allows beacons/fiducials to be mounted there for navigation purposes. That fixed landmark becomes our absolute reference for correcting any residual drift.

RTAB-Map has a dedicated "Landmark" input specifically designed for AprilTag-based resets. This would require significant custom C++ work to replicate in cuVSLAM.

### Rotating mast behaviour

The primary camera is mounted on a mast that rotates independently of the chassis. This allows the rover to maintain a visual lock on the AprilTag throughout the entire traverse, regardless of chassis orientation.

During outbound travel to the excavation zone, the mast tracks forward. During the return trip (reversing), the mast rotates and will have the AprilTag in view. This provides continuous global correction even when the chassis is oriented away from the anchor.

### Tag-based localisation behaviour

AprilTag detection is not magic and it is not passive. The rover needs an explicit behaviour state for it.

A typical sequence looks like this:

When entering the construction/deposition side, the rover slows down and runs a short search (a controlled scan or slow rotation) to acquire the tag. Once detections are stable for a small window, the rover can optionally square up to reduce pose uncertainty, then it accepts the measurement and applies the global correction (updates `map -> odom`).

If the tag lock fails (obstructed, too far, poor view), we continue on local odometry with reduced speed and more conservative planning, and try again on the next pass.

### Shuttle Strategy

We use a shuttle strategy to minimise wheel slip. Outbound, we drive forward with the mast-mounted camera active. Inbound, we drive in reverse with the rear camera feeding the local costmap. This avoids 180-degree turns entirely.

Skid steering on loose regolith causes significant slip and odometry error. By eliminating in-place rotation, we preserve odometry accuracy and reduce disturbance to the surface.

The rear camera does not need to match the primary sensor's capabilities. It only needs to confirm that the reverse path is clear of obstacles.

### Validation Metrics

We do not graduate from prototype to competition ready until we prove three things. First, drift baseline: less than 5% error over 10 metres on sand using the EKF only. Second, loop closure: successful RTAB-Map relocalisation using only rock obstacles with the AprilTag covered. Third, reverse safety: ten out of ten successful reverse traverses through the obstacle field without collision.
