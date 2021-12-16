## Image Recognition (First Draft)

### Trafficlight Detection

For traffic light detection we use three sensors:

* [RGB Camera](https://carla.readthedocs.io/en/latest/tuto_G_retrieve_data/#rgb-camera)
* [Semantic Camera](https://carla.readthedocs.io/en/latest/tuto_G_retrieve_data/#semantic-segmentation-camera)
* [Depth Camera](https://carla.readthedocs.io/en/latest/tuto_G_retrieve_data/#depth-camera)

With the help of [OpecCV](https://pypi.org/project/opencv-python/) semantic image [1] is used to retrieve traffic lights encountered along the way and group them.
Then, mask is applied on RGB image to find the nearest traffic lights [2] and detect color using brightness [3].

Depth image is used to calculate distance in meters to previously detected traffic lights.