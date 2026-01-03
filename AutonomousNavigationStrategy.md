## Autonomous Navigation Strategy

The rulebook makes it quite clear that wall based localisation/navigation is not allowed. This means that traditional "office SLAM" is not an option. Coupled with the fact that the arena is feature poor with a lack of coresponding structures to use as landmarks, we cannot rely on SLAM to provide us with a solid global reference frame.

Instead, we aim for a hybrid approach: dead-reckon locally with a smooth odometry estimate, then periodically correct the global pose using a permitted fixed landmark (the beacon/fiducial mount). This reads like a compromise, because it is, but, it seems, it is also exactly the compromise the arena has been designed to make you take.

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

### Global correction without wall-based SLAM

We are not relying on continuous loop closures against the arena geometry. That would violate both the spirit and the letter of the rules, and it is also brittle in a low-feature environment.

Instead, we take advantage of the navigation beacon mounting point provided near the start zone, facing the construction zone. The rulebook also explicitly allows beacons/fiducials to be mounted there for navigation purposes. That fixed landmark becomes our periodic absolute reference.

Operationally, the rover runs mostly in `odom` (smooth, drifting), and occasionally performs a correction when the fiducial is visible. Conceptually, this means we update `map -> odom` when we have a good landmark measurement, while keeping `odom -> base_link` smooth and continuous for Nav2.

Again, this is not a "loop closure" in the traditional SLAM sense. It is closer to: "drive locally, accept drift, then reset drift when you have a trustworthy absolute measurement".

### Tag-based localisation behaviour

AprilTag detection is not magic and it is not passive. The rover needs an explicit behaviour state for it.

A typical sequence looks like this:

When entering the construction/deposition side, the rover slows down and runs a short search (a controlled scan or slow rotation) to acquire the tag. Once detections are stable for a small window, the rover can optionally square up to reduce pose uncertainty, then it accepts the measurement and applies the global correction (updates `map -> odom`).

If the tag lock fails (obstructed, too far, poor view), we continue on local odometry with reduced speed and more conservative planning, and try again on the next pass.

### Shuttle strategy

The shuttle idea is simple: minimise high-slip manoeuvres, especially in-place 180-degree turns on loose regolith.

We drive forwards towards excavation, then reverse towards deposition/construction. This avoids repeatedly spinning the rover around, which is an easy way to create systematic odometry error through wheel slip and regolith disturbance. Remember that in order to turn, regolith must be pushed aside, which will cause wheels to slip and accumulate error.

Reversing is not necessarily "free" either. It demands rear hazard sensing (hence the rear depth camera), plus a controller and planner that behave sensibly when commanded to drive backwards. But if we build those pieces properly, the trade is worth it: fewer aggressive turns, less accumulated slip, and a more repeatable cycle. If we are to continue with regular steering, we will need to do so in large arcs to ensure we do not slip too much. 

### What we validate early

This strategy is only as good as the assumptions we test.

The non-negotiables to validate in sand are:

Active stereo depth quality at the ranges we actually use for hazard detection, visual odometry stability (if we intend to fuse it) under realistic speed and lighting, drift per traverse between excavation and deposition before and after tag correction, and AprilTag detection reliability from the approach angles we expect during the run.

If those tests go well, VO/VIO may become a meaningful contributor. If they do not, the system still works, but it does lean harder on IMU + wheel and relies more on frequent landmark corrections.