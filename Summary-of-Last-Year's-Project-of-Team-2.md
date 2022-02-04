# Summary of Last Year's Project of Team 2

Source: [https://github.com/ll7/psaf2](https://github.com/ll7/psaf2)

# Structure



The structure of team 2 is basically divided into three categories:
1. Perception 
2. Planning
3. Acting

![](https://github.com/ll7/psaf2/blob/main/documentation/package_overview.svg)

## 1. Perception
Various sensors are used to receive the surroundings.
* RGB camera (x=2.0, y=0.0, z=2.0)
* RGB camera (x=-4.5, y=0.0, z=2.8)
* Lidar (x=0.0, y=0.0, z=0.5)
* Lidar (x=0.0, y=0.0, z=2.4)
* Radar (x=2.0, y=0.0, z=0.5)
* Semantic segmentation camera (x=2.0, y=0.0, z=2.0)
* Semantic segmentation camera (x=2.0, y=0.0, z=2.0) (andere Auflösung)
* Depth camera (x=2.0, y=0.0, z=2.0)
* Direct Vision Standard (DVS) camera (x=2.0, y=0.0, z=2.0) 
* Global Navigation Satellite System (GNSS) (x=1.0, y=0.0, z=2.0)
* Inertial Measurement Unit (IMU) (x=2.0, y=0.0, z=2.0)
* Collision sensor(x=0.0, y=0.0, z=0.0)
* Lane Invasion Detector (x=0.0, y=0.0, z=0.0)

The complete sensor configuration can be found [here](https://github.com/ll7/psaf2/blob/main/Acting/ego_vehicle/config/sensors.json).

Other possible sensors can be found under the following [Link](https://carla.readthedocs.io/en/latest/ref_sensors/).


The camera with semantic segmentation was used to recognize traffic lights and street signs in order to detect the positions of recognized objects. These positions were then used to cut out the corresponding image from the RGB camera and then they used OCR-Text recognition to get the speed litmits and signs. The traffic lights were recognized with the help of the dominant color.

### OCR
OCR stands for optical character recognition and it is used to recognize characters in pictures. It has three major steps.
1. Pre-processing: In this step the images are preprocessed: individual pixels are deleted, missing pixels can be added or the image is converted from color to black-and-white. This step increases the chance for recognition.
2. Text recognition: This step is the core of the OCR algorithmn and it generates a ranked list of candidates. In this implementaion the Python package "pytesseract" is used. Python-tesseract is a wrapper for Google's Tesseract-OCR engine.
3. Post-proccesing: In this step the OCR accuracy can be increased by using a lexicon. The lexicon is a list of words that are allowed to occur in a document.

The implementation can be found [here](https://github.com/ll7/psaf2/blob/main/Perception/street_object_detector/src/street_object_detector/street_object_detector.py).

## 2. Planning 
Planning is divided into the local planner and the global planner. In the global planner, the map is divided into many street sections (lanelets). A road section always consists of only one lane. The route is calculated in the global planner using the Dijkstra algorithm. The local planner calculates the route within a street section using the current sensor information (e.g. lane change, avoiding an obstacle, staying in lane).

In addition, the planning contains the behavior tree. With this it is possible to decide between the different actions based on the current situation. The advantages of a behavior tree are the modular structure, the hierarchical structure, the graphic representation, the simplicity and the explicit handling of sequences, fallbacks and interruptions. The detailed structure of the behavior tree can be found [here](https://github.com/ll7/psaf2/tree/main/Planning/behavior_agent). 


## 3. Acting
The structure for controlling the vehicle is shown in the following picture.
![](https://github.com/ll7/psaf2/blob/main/documentation/wiki/path-tracking/information-flow-pathtracking.svg)

The structure shows that the control for the accelerator and brake pedal is implemented using a PID controller. The steering angle is calculated using the [Stanley method](https://github.com/ll7/psaf2/wiki/Path-Tracking-Algorithmen#stanley-modus). In this method, the vehicle is limited to the dynamics of a bicycle for the sake of simplicity. In this method, the further the vehicle is from the actual route, the greater the steering angle. A point on the route in front of the vehicle is selected that will being tried to approach. The distance of the point is chosen depending on the speed. 

This paper serves primarily as literature: [Automatic Steering Methods for Autonomous Automobile Path Tracking](https://www.ri.cmu.edu/pub_files/2009/2/Automatic_Steering_Methods_for_Autonomous_Automobile_Path_Tracking.pdf).


# Conclusion
* Core Nodes (Planner, Radar, Vehicle Control) work well together. They are simple and very effective.
* Behavior Tree is a good choice as it helps debugging and understanding the system and gives structure.
* Line-Detection works okay, but horizontal lines appear very late on the semantic segmentation camera. That makes stopping at a line hard.

# Literature
No further literature is given.

# Our conclusion
* No uniform readme / wiki concept.
* Better preparation of the results is necessary
* Getting started for a system without prior configuration (step-by-step explanation)--> do not know how to start the project correctly instantly..
* Specify coordinates as an example
* Simple image recognition is possible with the segmentation camera and the RGB camera

-> This project should not necessarily be pursued further.


