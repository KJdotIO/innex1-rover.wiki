## Theory
The EKF is being used in our project as a kind of _probabilistic, trajectory-correcting algorithm_ to smooth out the errors and uncertainities accumulated in the IMU data. These errors when integrated over time means our rover would veer off course and only raw sensor data being fed into controls without any feedback loop. 
The EKF is a subgroup of Bayesian Filters which are used for 'pose estimation' and their simple principle relies on having a _'predictive state'_ and a _'corrective state'_. Initially, it assigns every cell in a grid occupancy map the same probability and moves in the world to get a 'reading'. This new data allows it to assign new probabilities to each 'cell'. It repeats this process for improved predictions. In our case, the Apriltag detection will allow us to find 'the correct path' in an otherwise uncharted territory hence stopping the corrective loop of the algorithm. (theoretically, until Apriltags are implemented) 

## The Mathematics of the Algorithm 
This algorithm falls under **'control theory'** for accurate state estimation and is a non-linear optimization model. 
Linear Kalman Filters fail because real world data is non-linear and that is the assumption we make in our model. **State transition probability** and **measurement probability** are taken to be non-linear. 
We linearize the non-linearity by using first order Taylor polynomials which use n-order derivatives of a function to 'get a reasonably close model'. These are used in physics and other disciplines for approximating functions. However, as our states are vectors, we convert the navigation equations/functions into partial-derivatives of vector-valued functions instead. These partial derivatives for x, y, z coordinates, speed etc are stored in a **Jacobian matrix**. 
## Pseudocode 
## Flowchart for Sensor Fusion 
The following is a flowchart representation of the sensor data supplied from the RGB-D camera and IMU and the 'state correction' and 'state prediction' subsystems of the EKF filter. 

## Further Reading: 
- A good visual demonstration of how sensor fusion in Kalman Filter can improve state estimation of a robot: https://youtu.be/0yICGqriN3g?si=JFE4LtZgJob5aNJ3
- An excellent expository piece on the mathematics of the EKF, code excerpts and performance analytics for its efficiency: https://soulhackerslabs.com/sensor-fusion-with-the-extended-kalman-filter-in-ros-2-d33dbab1829d  
- Official EKF.yaml configuration file in the robot_localization package with detailed description of parameters and data types: https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/params/ekf.yaml
- The most thorough OOP (Object-Oriented Programming) Class Structure I have come across for the implementation of EKF-based SLAM (Simultaneous Localization and Mapping). It is a valuable resource for the construction of our own class structure: https://github.com/liuji1031/slam_ekf_ros2/blob/main/slam_ekf/slam_ekf/slam_ekf_node.py#L89