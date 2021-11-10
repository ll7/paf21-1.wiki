This Wiki page is loosely intertwined with [CARLA ROS Bridge Tutorial](https://github.com/ll7/paf21-1/wiki/CARLA-ROS-Bridge-Tutorial) and also give an overview on how to work with CARLA,= and gives first steps on running it and experiencing it the first hand.

## Link To Oficial Carla-Ros-Bridge Repo

[0.9.10.1 Version](https://github.com/carla-simulator/ros-bridge/tree/0.9.10.1)


## Link To Oficial Carla Documentation

[0.9.10 Version](https://carla.readthedocs.io/en/0.9.10/)

## Step 1 : Start Carla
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

### Also, CARLA package provides different ready-to-go examples, that allow control over the CARLA world through it's Python API. For instance, span a car to drive it manually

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

## Step 2 : Ros-Bridge
```
roslaunch carla_ros_bridge carla_ros_bridge.launch
```