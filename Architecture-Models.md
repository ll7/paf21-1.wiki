# Relevant components
This section lists the core components for the autonomous vehicle:

- Sensing
    - RGB camera
    - Depth camera
    - Segmentation camera
    - Lidar
    - GPS
    - Map 
    - Inertial Measurement Unit (IMU)
- Localization
    - Position
    - Orientation
- Perception
    - Traffic Sign Detection
    - Traffic Light Detection
    - Static Obstacle Detection
    - Dynamic Obstacle Detection
    - Collision Detection 
    - Lane Detection
- Path Planning
    - Global Planner
    - Local Planner
    - Decision Making
- Control
    - Lateral Control (Steering)
    - Longitudinal Control 
- System Management
    - Human Machine Interface (HMI)
    - Driving Mode Management
    - Fault Management
    - Power Management


# Architecture Drafts
In the following, different architecture models are shown. The models include the relevant components elaborated from previous issues and literature.


## 1.Draft:  
![](https://github.com/ll7/paf21-1/blob/master/imgs/architecture1.png)

## 2. Draft
![](https://github.com/ll7/paf21-1/blob/master/imgs/architecture2.png)

## 3. Draft


# Comparison of drafts


# List of Approaches
## Localization
- Orientation can be calculated with 2 GPS sensors at two different positions on the car.
- You could use the IMU sensor to have a comparsion to the GPS sensor. -> Increase accuracy


## Image recognition
- YOLO v3
- Lidar point cloud
- Segmentation camera
- Collision Detection: 
    - Metrics such as Time-To-Collision, Time-To-React, Distance-To-Collision.
    - Time-of-Zone-Clearance: The TZC is the time that elapses between the first vehicle leaving potential collision zone and the second vehicle entering this area.
- Traffic sign detection with HoG (Histogram of Gradients) possible


## State decision
- Finite-state machine
- Behaviour tree
- Markov Desicon Process


## Steering
- Stanley method [1](https://dingyan89.medium.com/three-methods-of-vehicle-lateral-control-pure-pursuit-stanley-and-mpc-db8cc1d32081), 
[2](https://journals.sagepub.com/doi/full/10.1177/1729881420974852)
- Model-Based Predictive Control (MPC), in which a cost function is optimized along a predefined time horizon 

## Train Methods
- RL : Rainbow-IQN Ape-X w/ Resnet-18

# Literature 

- [Development of Autonomous Car—Part I](https://ieeexplore.ieee.org/document/6809196)
- [Development of Autonomous Car—Part II](https://ieeexplore.ieee.org/document/7056521)
- Winners of First CARLA Autonomous Driving Challenge
    - [Team LRM-B](https://arxiv.org/pdf/2010.12598.pdf)
    - [Team Marln](https://arxiv.org/pdf/1911.10868v2.pdf)
- [Motion Planning for Automated Vehicles in Mixed Traffic](https://arxiv.org/pdf/1708.06962.pdf)