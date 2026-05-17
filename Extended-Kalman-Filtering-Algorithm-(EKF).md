## Theory
The EKF is used in our project as a probabilistic state estimator to smooth sensor noise and limit drift. Without filtering, IMU and odometry errors accumulate over time and local motion quality degrades.

In simple terms, the filter cycles between:
- a **prediction** step from motion inputs, and
- a **correction** step from measurements.

In the current rover stack, we run one EKF:
- **local EKF** for `odom -> base_footprint` (continuous local motion), publishing `/odometry/local`.

Global correction (`map -> odom`) is now handled by RTAB-Map SLAM with AprilTag landmarks, not by a second EKF. The global EKF was removed.

## The Mathematics of the Algorithm 
This algorithm falls under **'control theory'** for accurate state estimation and is a non-linear optimisation model. 
Linear Kalman Filters fail because real world data is non-linear and that is the assumption we make in our model. **State transition probability** and **measurement probability** are taken to be non-linear. 
We linearize the non-linearity by using first order Taylor polynomials which use n-order derivatives of a function to 'get a reasonably close model'. These are used in physics and other disciplines for approximating functions. However, as our states are vectors, we convert the navigation equations/functions into partial-derivatives of vector-valued functions instead. These partial derivatives for x, y, z coordinates, speed etc are stored in a **Jacobian matrix**. 

The derivatives of the cosine function provide better and better approximations of the original functions:

![cosine-and-second-order-approximation](https://github.com/user-attachments/assets/ccea4819-35ca-4b6e-9a14-801424101f2f)

There is a cyclical pattern to the cosine function: 

![cosine-approximation-cyclic-pattern](https://github.com/user-attachments/assets/692caff0-9056-488e-ba6b-f3ed7fabdc1d)

The Jacobian matrix provides a local linearity of a function at a point through the use of partial-derivatives: 

<img width="506" height="420" alt="Jacobian matrix" src="https://github.com/user-attachments/assets/b11174ad-e421-438b-a484-b24d8faf77dc" />

## Pseudocode 
## Flowchart for Sensor Fusion 
The following is a flowchart representation of sensor inputs (wheel odometry and IMU) and the state prediction/correction cycle for the local EKF.

```mermaid
flowchart TD
    wheel["Wheel odometry"]
    imu["IMU angular velocity and acceleration"]
    predict["Predict local rover motion"]
    correct["Correct with measurements"]
    state["Filtered local state"]
    odom["Publish /odometry/local"]
    tf["Publish odom -> base_footprint"]
    nav["Nav2, RTAB-Map, mission checks"]

    wheel --> predict
    imu --> predict
    predict --> correct
    correct --> state
    state --> odom
    state --> tf
    odom --> nav
    tf --> nav
```

The local EKF does not publish the global map correction. `map -> odom` belongs to RTAB-Map, which uses AprilTag landmark information and RGB-D data for global correction.

## Further Reading: 
- A good visual demonstration of how sensor fusion in Kalman Filter can improve state estimation of a robot: https://youtu.be/0yICGqriN3g?si=JFE4LtZgJob5aNJ3
- The mathematics that goes into the development of the state prediction and estimation nodes of the EKF implemented on an autonomous car: https://youtu.be/y2JswR4g9lI?si=iaegRhF9lUL9ZM5u 
- A Jupyter notebook for the derivations of the Jacobian matrix, covariance matrix and a thorough implementation of the EKF: https://github.com/Al-khwarizmi-780/Sensor_Fusion_Tutorials_Python/blob/main/Introduction_Extended_Kalman_Filter.ipynb
- An excellent expository piece on the mathematics of the EKF, code excerpts and performance analytics for its efficiency: https://soulhackerslabs.com/sensor-fusion-with-the-extended-kalman-filter-in-ros-2-d33dbab1829d  
- Official EKF.yaml configuration file in the robot_localization package with detailed description of parameters and data types: https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/params/ekf.yaml
- The most thorough OOP (Object-Oriented Programming) Class Structure I have come across for the implementation of EKF-based SLAM (Simultaneous Localisation and Mapping). 
 It is a valuable resource for the construction of our own class structure: https://github.com/liuji1031/slam_ekf_ros2/blob/main/slam_ekf/slam_ekf/slam_ekf_node.py#L89
