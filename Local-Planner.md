# Global Planner

## First Draft Local Planner
The Local planner  
![](https://github.com/ll7/paf21-1/blob/master/imgs/Global%20Planer.png)

### Route Planner: 
Receives global route from Global Planner and manipulates it according to the perceived surroundings. The route planner regularly checks which part of the route the car is driving at the moment and removes parts preceding waypoints from the route. In addition to that this class also calls other modules to callculate short term route changes, e.g. overtaking, readjusting the lane, driving ideal line. 

### Lane Detection: 
Detects road surface markings with semantic camera images. To achieve this goal this module is based mainly on den (Canny Algorithm)[https://docs.opencv.org/3.4/d9/db0/tutorial_hough_lines.html] and the Hugh Line Detection.

### Inputs
- GPS
- Perception 
- Route Info (Position, ...)

### Output
- Route Info Batch (Position, ...)
