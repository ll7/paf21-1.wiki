This Wiki page is loosely intertwined with [CARLA ROS Bridge Tutorial](https://github.com/ll7/paf21-1/wiki/CARLA-ROS-Bridge-Tutorial) but gives an overview on how to work with CARLA, plus first steps on running it and experiencing it the first hand.

## Link To Oficial Carla-Ros-Bridge Repo

[0.9.10.1 Version](https://github.com/carla-simulator/ros-bridge/tree/0.9.10.1)


## Link To Oficial Carla Documentation

[0.9.10 Version](https://carla.readthedocs.io/en/0.9.10/)

## Start Carla
In the terminal go inside carla_0.9.10.1 folder and run the following command to execute the package file and start the simulation: 

```
./CarlaUE4.sh # on Linux
CarlaUE4.exe  # on Windows
```

_CARLA Start Page image_

Internet is full of creative ideas on how to also start CARLA simulator using additional prefixes, that supposedly could give extra functionality, like implicitly specifying number of fps or op OpenGl. 

```
DISPLAY= ./CarlaUE4.sh -opengl -carla-server -benchmark -fps=10
```
Unfortunately or not, in our use case it doesn't run properly, but is really no matter.
if one desires, he could open window with predefined resolution. Hopefully, it is pointless, since window size could be changed any time by drag-and-drop
``` 
./CarlaUE4.sh -windowed -ResX-320 -ResY-240
```

##### Also, CARLA package provides different ready-to-go examples, that allow control over the CARLA world through it's Python API. For instance, span a car to drive it manually

```
# in the carla_0.9.10.1 folder
cd PythonAPI/examples
python3 manual_control.py
```

_Carla Manual Control image_

The are following. controls available:

Use ARROWS or WASD keys for control.

    W            : throttle
    S            : brake
    A/D          : steer left/right
    Q            : toggle reverse
    Space        : hand-brake
    P            : toggle autopilot
    M            : toggle manual transmission
    ,/.          : gear up/down
    CTRL + W     : toggle constant velocity mode at 60 km/h

    L            : toggle next light type
    SHIFT + L    : toggle high beam
    Z/X          : toggle right/left blinker
    I            : toggle interior light

    TAB          : change sensor position
    ` or N       : next sensor
    [1-9]        : change to sensor [1-9]
    G            : toggle radar visualization
    C            : change weather (Shift+C reverse)
    Backspace    : change vehicle

    R            : toggle recording images to disk

    CTRL + R     : toggle recording of simulation (replacing any previous)
    CTRL + P     : start replaying last recorded simulation
    CTRL + +     : increments the start time of the replay by 1 second (+SHIFT = 10 seconds)
    CTRL + -     : decrements the start time of the replay by 1 second (+SHIFT = 10 seconds)

    F1           : toggle HUD
    H/?          : toggle help
    ESC          : quit

## Start Ros-Bridge

The are following features, that Rot-Bridge for CARLA provides:

* Provide Sensor Data (Lidar, Semantic lidar, Cameras (depth, segmentation, rgb, dvs), GNSS, Radar, IMU)
* Provide Object Data (Transforms (via tf), Traffic light status, Visualization markers, Collision, Lane invasion)
* Control AD Agents (Steer/Throttle/Brake)
* Control CARLA (Support synchronous mode, Play/pause simulation, Set simulation parameters)

Launch the first node, that spawns randomly a vehicle and lets us manually control it.
_Hint_ : if you cannot drive, press **B** to allow manually control or address the built-in help message via **H**
```
roslaunch carla_ros_bridge carla_ros_bridge_with_example_ego_vehicle.launch
```
lis all the topics, the above node opens for you:
```
rostopic list
```

Topics are named buses over which nodes exchange messages. Topics have anonymous publish/subscribe semantics, which decouples the production of information from its consumption. In general, nodes are not aware of who they are communicating with. Instead, nodes that are interested in data subscribe to the relevant topic; nodes that generate data publish to the relevant topic. There can be multiple publishers and subscribers to a topic. Topics are intended for unidirectional, streaming communication. 

In other words, topics allow us to push data to or read data from.

One of the topics listed from above command would be of _carla_msgs.CarlaEgoVehicleControl_, which means we can make the car moving.

```
 rostopic pub /carla/ego_vehicle/vehicle_control_cmd carla_msgs/CarlaEgoVehicleControl "{throttle: 1.0, steer: 0.0}" -r 10
```
What this actually says: Rostopic publish (pub stands for publish) to this topic _vehicle_control_cmd_ (cmd stands for command) and then we specify the massage format.
Command above makes the car drive forward with no steering whatsoever.

_Hint_ : If the car doesn't start driving check if you set manually control to auto by pressing **B** again.
