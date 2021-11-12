## About
This tutorial shows how to run ROS nodes inside a Docker container
that are requiring GUI access. Therefore we'll be mapping the x11
server socket into the Docker container and allow accessing it.

## Prerequisites
We're expecting you to run a Ubuntu 20.04 OS with Docker installed.

## Example ROS Node with GUI
For testing a ROS node that requires GUI access, we'll be launching
the official ROS Docker image of the *Open Source Robotics Foundation*.
This organization provides several pre-built Docker images that are
open to use. Particularly we'll be using their osrf/ros:noetic-desktop-full-focal
image and launch the standard *rqt* application which requires a GUI.

Create a file named *docker-compose.yml* and write following content into it.

```yml
version: "2"
services:
  ros_ui_rqt_example:
    image: osrf/ros:noetic-desktop-full-focal
    command: ["rqt"]
    environment:
      DISPLAY: ${DISPLAY}
    volumes:
      - /tmp/.X11-unix:/tmp/.X11-unix
```

This pulls the Docker image *osrf/ros:noetic-desktop-full-focal* from DockerHub,
synchronizes the DISPLAY environment variable with the host system and maps
the x11 server socket file */tmp/.X11-unix* into the container.

Now, before you launch the Docker container, you need to allow the x11
server on the host system to be accessed by the rqt application inside
the Docker container like this:

```sh
xhost +
```

Finally, launch the compose file with following commands. Note that the
Docker container automatically quits once the *rqt* application is terminated.

```sh
docker-compose up -d
```
