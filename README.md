# ros2-vision

A ROS 2 node that detects an **orange ball** with a camera and publishes its estimated distance. Detection uses OpenCV (HSV color segmentation and the Hough circle transform).

## Overview

| Item | Value |
| --- | --- |
| Package | `ball_det_package` (`ament_python`) |
| Executable | `ball_det_node` |
| Node name | `ball_detector` |
| Published topic | `vision/ball_distance` (`std_msgs/msg/Float64`, meters) |
| Input | Camera index 0, read directly with OpenCV |

A message is published only for frames in which a ball is detected.

## Requirements

- Ubuntu 24.04
- ROS 2 Jazzy ([installation guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html))
- A webcam

Install the other dependencies:

```bash
sudo apt update
sudo apt install python3-colcon-common-extensions python3-opencv python3-numpy \
                 ros-jazzy-cv-bridge ros-jazzy-sensor-msgs ros-jazzy-std-msgs
```

Use the NumPy and OpenCV packages from `apt`, to stay compatible with `cv_bridge`.

## Build

The repository root is a colcon workspace.

```bash
git clone https://github.com/DrakinoTora/ros2-vision.git
cd ros2-vision
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
```

## Run

```bash
ros2 run ball_det_package ball_det_node
```

In a second terminal, read the distance:

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic echo /vision/ball_distance
```

Press `Ctrl+C` to stop.

If you use WSL, note that it does not give access to a webcam without extra setup.

### Using a video file

The package includes `sample3.mp4`, but the node reads from the camera by default. To test with the video, change this line in `main()`:

```python
cap = cv2.VideoCapture('/full/path/to/ros2-vision/src/ball_det_package/ball_det_package/sample3.mp4')
```

The node stops when the video ends.

## How Detection Works

1. Create an orange mask for the ball (HSV `[1, 120, 110]` to `[25, 255, 255]`).
2. Blur the mask and find circles with `HoughCircles` (radius 10–100 pixels).
3. For each circle, measure the width of the orange pixels along its center row.
4. Estimate the distance:

```
distance (m) = (0.13 × 700) / diameter in pixels
```

`0.13` is the ball diameter in meters and `700` is the focal length in pixels. Adjust both, and the HSV ranges, for your ball, camera, and lighting.

## Structure

```
ros2-vision/
└── src/
    └── ball_det_package/
        ├── ball_det_package/
        │   ├── ball_det_node.py
        │   └── sample3.mp4
        ├── resource/
        ├── test/
        ├── package.xml
        ├── setup.cfg
        └── setup.py
```

## Known Issues

- **The field check is not applied.** A field mask and the field and ball ratios are computed, but never used to reject circles. An orange circle on any background is reported as a ball.
- **The distance can be infinite.** If the measured width is 0 pixels, the node publishes `inf`.
- **Balls near the image edge can be missed with NumPy 2**, because unsigned integer subtraction wraps around.
- **The preview window does not update.** `cv2.imshow` is called only when no ball is found, and there is no `cv2.waitKey`.
- **Image publishing is unfinished.** `publish_frame()` is empty.
- **`package.xml` is incomplete.** Only `std_msgs` is listed as a runtime dependency. Add:

  ```xml
  <exec_depend>rclpy</exec_depend>
  <exec_depend>sensor_msgs</exec_depend>
  <exec_depend>cv_bridge</exec_depend>
  ```

- The package description and license are still `TODO`.
