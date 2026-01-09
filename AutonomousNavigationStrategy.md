## Autonomous Navigation Strategy
The rulebook makes it quite clear that wall-based localisation is not allowed. However, it does not forbid using terrain features such as boulders, crater edges, and berm geometry as landmarks. This distinction is crucial to our approach.

To achieve the 600-point Full Autonomy requirement (two or more complete cycles), we cannot rely solely on odometry, which drifts significantly on loose regolith. Our strategy therefore operates on three levels. The Start Zone AprilTag provides our global anchor, serving as the "Absolute Zero" reference. RTAB-Map then uses the internal obstacles (rocks, craters) as visual landmarks to continuously correct drift when the AprilTag is not visible. Finally, the EKF (IMU plus wheel encoders) handles high-frequency control loops for local smoothness.

### SLAM Strategy: Feature-Poor Does Not Mean Featureless

The Obstacle Zone is dense with 30-40cm boulders and 50cm craters. To a depth camera, these are massive, unique geometric features that provide excellent landmarks.

The key insight is loop closure. As the rover shuttles back and forth, it passes the same rocks repeatedly. RTAB-Map will recognise these features through visual loop closure, snapping the drifting odometry back to truth. This is particularly valuable in the Excavation Zone, which is the furthest point from the Start Zone. Without SLAM, we would be navigating blind at seven metres from the AprilTag, likely obscured by dust. With SLAM, the local terrain map allows precise navigation even when the global anchor is unavailable.

### Sensors and why we chose them

We will run two active stereo depth cameras, one facing forwards and one facing backwards.

The forward camera exists for the obvious reason: we need reliable near-to-mid-range geometry for hazard detection while driving through the obstacle zone and into excavation, and from excavation into the construction/deposition zone. The rear camera is what makes reversing a real option for allowing our rover to reverse without bumping or falling into any hazards, while also allowing for a shuttel strategy to be implemented potentially.

Active stereo matters because passive vision methods are heavily dependent on natural texture. Regolith does not generally offer the sort of sharp, stable features that indoor/warehouse SLAM pipelines utilise, and we cannot just bank on potential interesting features. Active stereo gives us depth via IR projection, which is valuable even if visual odometry ends up being only intermittently useful. It creates artificial texture to help with correspondence finding, which is necessary in a low-feature environment like this one.

LiDAR stays in the stack for near-field obstacle confirmation. It is not the centrepiece of localisation, but it is very good at answering "is there definitely something right there" when depth cameras are in their least helpful range (very close, odd angles, dust).

### What "localisation" means for us

In ROS terms, we keep the standard frame layout `map -> odom -> base_link`.

The localisation layer owns `odom -> base_link` using an EKF (via `robot_localization`). This transform must stay smooth and continuous because planning and control depend on it for local motion.

The EKF fuses IMU and wheel odometry, with the important caveat that wheel odometry is treated as low-trust on regolith due to slip. In practical terms: wheel encoders help with short-term velocity estimation, but we do not pretend they provide reliable position over repeated manoeuvres in loose soil.

A reminder worth stating explicitly because it will save hours later: high covariance means low trust, low covariance means high trust.

Visual odometry (VO/VIO) is an optional input. Active stereo increases the odds it can work (because the IR pattern provides trackable structure in the IR stream), but we do not write the strategy as if it is guaranteed. If VO is stable in our sand tests, we fuse it. If it drops out, the EKF continues on IMU + wheel.

### Global correction

RTAB-Map provides continuous loop closures using terrain features (rocks, craters) as described above. The AprilTag at the start zone provides the absolute global reference when visible.

We take advantage of the navigation beacon mounting point provided near the start zone, facing the construction zone. The rulebook explicitly allows beacons/fiducials to be mounted there for navigation purposes. That fixed landmark becomes our absolute reference for correcting any residual drift that SLAM cannot resolve.

Operationally, RTAB-Map continuously corrects `map -> odom` using terrain loop closures, while the AprilTag provides a hard reset when visible. The EKF keeps `odom -> base_link` smooth and continuous for Nav2.

### Tag-based localisation behaviour

AprilTag detection is not magic and it is not passive. The rover needs an explicit behaviour state for it.

A typical sequence looks like this:

When entering the construction/deposition side, the rover slows down and runs a short search (a controlled scan or slow rotation) to acquire the tag. Once detections are stable for a small window, the rover can optionally square up to reduce pose uncertainty, then it accepts the measurement and applies the global correction (updates `map -> odom`).

If the tag lock fails (obstructed, too far, poor view), we continue on local odometry with reduced speed and more conservative planning, and try again on the next pass.

### Shuttle Strategy

To minimise wheel slip, we are considering two approaches.

The first is a true shuttle strategy. Outbound, we drive forward with the front camera active. Inbound, we drive in reverse with the rear camera active. This avoids 180-degree turns entirely. This strategy is only viable because we have a rear-facing active stereo camera. We do not reverse blindly on odometry. The rear camera feeds the local costmap, ensuring we do not back into a crater or rock during the return trip.

The second approach accepts that we will turn around at each end of the cycle, but we do so in large sweeping arcs rather than tight skid-steering rotations. Turning in place on loose regolith forces the wheels to push material aside, which causes significant slip and odometry error. Wide arcs keep the wheels rolling forward through the turn, reducing both slip and the disturbance to the surface. 

### Validation Metrics

We do not graduate from prototype to competition ready until we prove three things. First, drift baseline: less than 5% error over 10 metres on sand using the EKF only. Second, loop closure: successful RTAB-Map relocalisation using only rock obstacles with the AprilTag covered. Third, reverse safety: ten out of ten successful reverse traverses through the obstacle field without collision.