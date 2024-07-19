---

# Camera Models
We utilize several OAK-D cameras, primarily the OAK-D Wide. Specifications can be found [here](https://shop.luxonis.com/products/oak-d-w?variant=43905772519647).

# Camera Setup
## Working Range
The minimum depth detection range of the OAK-D Wide is 40cm. Please ensure that objects are positioned at least 40cm away from the camera to ensure accurate measurements.

## Development
[DepthAI](https://docs.luxonis.com/software/) offers a robust API and SDK tailored for our cameras. Support for ROS integration is available [here](https://github.com/luxonis/depthai-ros/tree/foxy), although it should be noted that support for Foxy has been discontinued.

## Object Detection
To utilize the object detection functionality, please first clone the DepthAI-ROS driver:
```bash
git clone https://github.com/luxonis/depthai-ros.git
git checkout foxy
```
Afterwards, execute the following commands in a terminal:
```bash
source /opt/ros/foxy/setup.bash
source depthai-ros/install/setup.bash
ros2 launch depthai_examples yolov6_publisher.launch.py nnName:=yolov6.blob
```
These commands initiate the camera and enable subscribing to the `SpatialDetectionArray` message for detections. For different YOLO model versions, refer to the [model zoo](https://docs.luxonis.com/software/ai-inference/zoo/).

To enable bottle detection, open another terminal and run:
```bash
source /opt/ros/foxy/setup.bash
source MSP-Humanoid-IDA/install/setup.bash
ros2 run camera_pkg test_node
```
Detection information will now be displayed in the terminal.

---