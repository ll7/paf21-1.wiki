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
Internet is full of creative ideas on how to also start CARLA simulator using additional prefixes, that supposedly could give extra functionality, like implicitly specifying number of fps or op OpenGl. 

```
DISPLAY= ./CarlaUE4.sh -opengl -carla-server -benchmark -fps=10
```
Unfortunately or not, in our use case it doesn't run properly, but is really no matter.
if one desires, he could open window with predefined resolution. Hopefully, it is pointless, since window size could be changed any time by drag-and-drop
``` 
./CarlaUE4.sh -windowed -ResX-320 -ResY-240
```

