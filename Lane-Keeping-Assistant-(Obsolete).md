# Lane Keeping Assistant

We don't use it because from the global planner we get way-points that are completely in the middle of the lane.

## First Draft Local Planner

<details>
  <summary>Details</summary>

### Route Planner: 
Receives global route from Global Planner and manipulates it according to the perceived surroundings. The route planner regularly checks which part of the route the car is driving at the moment and removes parts preceding waypoints from the route. In addition to that this class also calls other modules to callculate short term route changes, e.g. overtaking, readjusting the lane, driving ideal line. 

### Lane Detection: 
Detects road surface markings (RSM) with semantic camera images. To achieve this goal this module is based mainly on den [Hough Line Detection](https://docs.opencv.org/3.4/d9/db0/tutorial_hough_lines.html) and the [Canny Edge Detection](https://docs.opencv.org/3.4/da/d22/tutorial_py_canny.html).
While there was some success in detecting the lines on the RGB-camera images, the absence of noise (e.g shadows
, different lighting) made it alot easier to mask out and detect the RSM. 
The Algorithm forward each image received by the camera to a pipeline. This pipeline consists of image preprocessing, cutting out a region of interest (ROI), filtering out lines and calculating projections of the relevant two lines. The augment_image_with_lines exists mainly for visualisation purpose. 
The next part explains the functionality of the pipeline methods:

#### _preprocess_image:
Applys a mask on the HSV representation to filter out the road. We dont filter out RSM as a color, because we found that we dont necessarily have RSM to detect so we might also have to detect edge of the street. The currently used Mask for the street in the Segmentation Camera has an lower bound of (150, 100, 100) and an upper bound of (151, 150, 150). These values arent fixed and should be optimised. Finally the Canny Algorithm is applied to create an image of all the lines
![](https://github.com/ll7/paf21-1/blob/master/imgs/Mask.PNG)
#### _cut_roi_patch:
Creates a black polygon with a cutout and layers it infront of our image. We use this to eliminate unnecessary information. At this point the cutout are 55% of the bottom image.

#### _preprocess_lines:
This function applies the Hough Line Detection algorithm and returns the lanes in an array and where each lane is represented by [x_1, y_1, x_2, y_2] with [x_1, y_1] being the start and [x_2, y_2] being the endpoint.
![](https://github.com/ll7/paf21-1/blob/master/imgs/Hue_Filter.PNG)
#### _filter_relevant_lines:
This function receives all detected lines and applies a heuristic to get lines that might be the RSM. We choose to select all lines within an angle threshold. For this we set the image bottom line as reference line. This heuristic should be discussed and refined because it currently seems to be highly subsceptible to error.

#### _get_lane_boundary_projections:
This function chooses the lines closest to the middle of the image at y = image_height and interpolates them so we can draw a long projection into the original image. The criteria of choosing the closest lines as lane boundaries is up for discussion.
![](https://github.com/ll7/paf21-1/blob/master/imgs/PointCalculation.png)


### Inputs
- GPS
- Perception 
- Route Info (Position, ...)

### Output
- Route Info Batch (Position, ...)
</details>