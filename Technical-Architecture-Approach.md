## Approach Sketch

### 1) Deploy each ROS node as a separate Docker container
**Issues with ROS:**
- ROS build process is really complicated, it's almost impossible to get everything right when hacking all the ROS catkin commands into the console manually
- ROS deployment is a real mess, there are binaries all over the place that need to be registered into the bash console, etc.
- it's hard to decouple the components from each other -> modularity without modules being independently deployable is useless!!!

**Upsides of ROS:**
- everything about ROS is properly Linux-scriptable
- ROS nodes can be connected across host machine boundaries via TCP -> loose coupling

**Solution with Docker:**
- deploy each ROS node as a "service" running inside a Docker container (each container has a single purpose)
- glue the containers together by launching a container serving as ROS master (execute *roscore* as entrypoint)
- automate all this container launching using one or more docker-compose files

### 2) Use the GitHub Workflows to Create Docker Image Releases
**Issues with Docker:**
- having to build images locally is really annoying and takes lots of time before finally launching the image
- various versions of the source code for each component need to be managed to work together
- this kind of version management can get really messy quickly

**Solution with GitHub Workflows:**
- each commit into GitHub triggers a build pipeline to run the CI/CD with GitHub workflows
- purpose of the CI/CD pipeline: determine whether the software is releasable
- pipeline steps:
  - take the source code and build it into Docker images
  - run all tests against the Docker images to make sure everything is working properly
  - this can include unit tests, integration tests, performance tests, etc. (-> ensure that the system is "good enough")
  - in case all checks pass, the Docker image can be released by pushing it to a registry
- in case of GitHub workflows, the Docker images can be published into GitHub's Docker registry
- that means, nobody needs to actually build the Docker images locally, they can be pulled from GitHub instead
- if a single test fails, none of the images get published until the system fulfills the requirements

### 3) Experiments with Docker-Compose
**Issues with Multi-Component Experiment Setups:**
- launching the experiment is really fragile, depends largely on the host system
- non-automated launch procedures can fail for reasons like not having configured the components correctly, etc.

**Define Experiments as Docker-Compose:**
- all components can be defined in a infrastructure-as-code like style
- it forces developers to specify everything the system needs very explicitly, so it can run on any PC
- the Docker images are built and evaluated server-side by GitHub, so just pull the latest version of each

## Possible Implementation

### Architecture Diagram
![](https://github.com/ll7/paf21-1/blob/master/imgs/paf_architecture.png)

### GitHub Repository Structure
**Top-Level:**
- experiments
  - experiment 1
  - experiment 2
  - ...
- ros-nodes
  - integration-tests
  - node 1
  - node 2
  - ...
- README.md

**Experiment:**
- config
  - some_settings.yml
  - some_launchfile.launch
  - ...
- docker-compose.yml
- README.md

**Dockerized ROS Node:**
- node
  - common ROS node file structure ...
- Dockerfile
- requirements.txt
- ros_entrypoint.sh
- README.md

## Notes
- rename "experiment" with "scenario"