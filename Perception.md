
## Image Recognition


### Traffic Light Detection
**Trafficlight Detection(First Draft)**
<details>
  <summary>Details</summary>
For traffic light detection we use three sensors:

* [RGB Camera](https://carla.readthedocs.io/en/latest/tuto_G_retrieve_data/#rgb-camera)
* [Semantic Camera](https://carla.readthedocs.io/en/latest/tuto_G_retrieve_data/#semantic-segmentation-camera)
* [Depth Camera](https://carla.readthedocs.io/en/latest/tuto_G_retrieve_data/#depth-camera)

With the help of [OpecCV](https://pypi.org/project/opencv-python/) semantic image [1] is used to retrieve traffic lights encountered along the way and group them.
Then, mask is applied on RGB image to find the nearest traffic lights [2] and detect color using brightness [3].



Depth image is used to calculate distance in meters to previously detected traffic lights.

1:

![](https://github.com/ll7/paf21-1/blob/master/imgs/trafficlight_detection_rgb.png)

2:


![](https://github.com/ll7/paf21-1/blob/master/imgs/trafficlight_detection_tl.png) 

3:

![](https://github.com/ll7/paf21-1/blob/master/imgs/trafficlight_detection_brightness.png).

</details>

 TODO 
### Obstical Detection
 TODO 




