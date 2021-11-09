# Summary of Last Year's Project of Team 1
## 1.Solved Tasks
1. Automatically calculating routes
2. Reaching the destination self sufficient
3. Detecting and reacting to STOP-signs, speed limits and traffic lights

## 2.Project architecture and structure

### 2.1 Global Planner
#### 2.1.1 Task
Planning the route, including waypoints, street signs and speed limits. After planning the initial route the planner is in stand by to recalculate the route in case of an emergency
#### 2.1.2 Communication
The global planner communicates with the CARLA-ROS Bridge, the  [local plannern](#Local-Planner) module and internally.
CARLA-ROS:
- Subscribed to:
    - World information ([Documentation](https://carla.readthedocs.io/en/latest/core_map/#landmarks))
        - Landmarks (traffic signs, intersections, traffic lights, stop lines)
        - Map
    - Positional data
        - Position (GPS / NavSatFix Message) ([Documentation](https://docs.ros.org/en/api/sensor_msgs/html/msg/NavSatFix.html))
        - PointCloud (LIDER) ([Documentation](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html))

Internally:
- Subscribed to and publishes:
    - Planning instructions
        - Position of the destination
        - Boolean value if the car should take a u Turn
        - Distance to obstacles in front
        - Distance to obstacles to the left

Local Planner:
- Subscribed to:
    - Obstacle
        - Positions of Obstacles 
- Publishes
    - XRoute
        - Boolean if route is an u turn 
        - Array of all routes  (Lanelets)
        - Checks if route has traffic light, is at an intersection, has a stop sign and if it is a LaneChange
        -  Splits route into an array of route_portions

#### 2.1.3 Modules

Competition Manager:
- launcher
- starts up CARLA
- populates world with npcs
- spawns the car
- defines the goal to reach and the ruleset (E.g traffic rules can be ignored)

Rviz Plugin:
- Plugin to set destination (x, y, z)- coordinates
- Used if not using the Competition Manager 

Map Provider:
- Generates The Map Informations
- Two main tasks:
    - Generate Street Network
    - Populate streets with points of interest (intersections, stop signs etc)

Path Provider:
- Calculates Path from start to finish (Uses shortest path problem, E.g. Stop signs increase cost of vertices/ streets) (Common Road Libary)
- Calculates if u turn is possible and efficient
- Replans route if obstacle interferes with the optimal route
- Provides XRoute fot the Local Planner
Planning Preprocessor
- First thing implemented
- Listens for the car spawn
- Reads Finish-Coordinates
- Checks if car is able to u turn (LIDAR)
- Broadcasts these infromations (Topic: Planning Instructions)

### 2.2 Local Planner
#### 2.2.1 Task
Calculating short term driving instructions (speed, steering angle) based on inputs from the Global Planner and the sensors (Detecting other road users, stop signs and traffic lights). Furthermore the Local Planner evaluates the situation and triggers a recalculation of the Route, executed by the Global Planner
#### 2.2.2 Communication

Global Planner:
- Subscribed to:
    - [XRoute](#2.1.2-Communication)
- Publishes:
    -[Obstacle](#2.1.2-Communication)

Internally:

- Subscribed to and publishes:
    - Traffic Situation
        - Communicates if there is a Traffic Light
        - Distance to the stop line in meters (Infinity if there is none detected0)

#### 2.2.3 Modules
Problems:
1. Calculation using the curve radius
2. Calculation using the front distance to obstacles
3. Calculation using the side distance to obbstacles (Overtaking)
4. Calculation factoring in the traffic sign situation

Global Plan Processing:
- Saves the XRoute locally
- If XRoute was an recalculation it is to be decided if the new route is more efficient or if the current saved local route should be pursued.

Steering Angle Instruction:

- Calculates Steering Angle for current position and a chosen point on the curve that is driven
- Uses [atan2](https://en.wikipedia.org/wiki/Atan2), using the vektor of the car and the vector from car center to the chosen point on the curve
- This results in the steering angle

Curve Maximum Velocity:

- uses velocity <= sqrt(µ_haft * radius * g)
- reference to [Menger_curvature](https://en.wikipedia.org/wiki/Menger_curvature#Definition) to calculate radius

Costmap Ray Tracer:

- uses Raytracing to identify Obstacles in a 180° Radius infront
- To check the status of intersections this will be used twice with a slight delay. Differences between the raytraced results will be interpreted as moving obstacles.
- Creates Costmap of surrounding obstacles

Local Perception

- Prevents collisions by calculating the velocity needed so the distance to the obstacle equals the [breaking distance](https://en.wikipedia.org/wiki/Braking_distance)
- Initiates a lane change in case the calculated velocity is below a chosen threshhold for too long

Over Taking

- Checks if the car lane changes to the left or right
- Calculates obstacles inside a perimeter on the chosen side
- chooses velocity according to the breaking distance 

Local Perception Evaluation

- Communicates with the [Perception](#2.3-Sensor/-Preception) module
- Combines information into a traffic state and fsends it to the State Machine

State Machine

- To enforce traffic rules a state machine is used
- State update based on the infromation given by Local Perception Evaluation and the global plan
- States ([Documentation](https://github.com/ll7/psaf1/tree/master/psaf_ros/psaf_local_planner#state-machine)):
    - Driving
    - STOP_NEAR
    - STOP_Will_Stop
    - STOP_WAITING
    - STOP_GO
    - Traffic_Light_Near
    - Traffic_Light_Go
    - Traffic_LightWill_Stop
    - Traffic_Light_Slow_Down
    - _Traffic_Light_Waiting

### 2.3 Sensor/ Perception
#### 2.3.1 Task
#### 2.3.2 Communication
#### 2.3.3 Modules
### 2.4 Steering
#### 2.4.1 Task
#### 2.4.2 Communication
#### 2.4.3 Modules
