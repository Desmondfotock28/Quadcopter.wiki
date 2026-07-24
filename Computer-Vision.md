# Computer Vision & Autonomous Navigation

> **Status: IN PROGRESS**
>
> RealSense D415 simulation, ROS2 image topics, object detection, and PX4 offboard visual alignment have been implemented for Gazebo Classic SITL. SLAM, dense mapping, and obstacle avoidance remain planned future work.

---

Roadmap and implementation plans for SLAM, object detection and vision-based autonomous navigation capabilities.

## Vision System Objectives

Our computer vision implementation aims to enable:
- **GPS-denied navigation** using visual SLAM techniques
- **Obstacle detection and avoidance** for safe autonomous flight
- **Object tracking and following** for dynamic mission scenarios
- **3D environment mapping** for exploration and inspection tasks

## Sensor Setup

### Intel RealSense Depth Camera Integration


**Sensor Specifications**:
- **Model**: Intel RealSense D415 
- **RGB Resolution**: 1920×1080 @ 90fps
- **Depth Resolution**: 1280×720 @ 30fps  
- **Field of View**: ~65° × 40° (RGB), ~69.4° × 42.5° (depth)
- **Range**: 0.3m - 10m (indoor), up to 10m+ (outdoor)
- **Interface**: USB 3.0 to Raspberry Pi 4B



### Intel realsense on a Raspberry Pi 4
**Assumption:** Raspberry Pi OS 32-bit (installed via the [Raspberry Pi Imager](https://www.raspberrypi.com/software/)) is already installed and set up on the Raspberry Pi.
#### Prerequisites

- Start with updating, upgrading, and installing dependencies and tools:
```
sudo apt-get update && sudo apt-get dist-upgrade
sudo apt-get install -y automake libtool cmake libusb-1.0-0-dev libx11-dev xorg-dev libglu1-mesa-dev libssl-dev clang llvm libatlas-base-dev python3-opencv
```
- Expand the filesystem by selecting `Advanced Options > Expand Filesystem`, and select yes to rebooting:
```
sudo raspi-config
```

- (not necessary on the 8 GB Raspberry) Increase swap to 2GB by changing the file below to `CONF_SWAPSIZE=2048`:
```
sudo nano /etc/dphys-swapfile
```
- (not necessary on the 8 GB Raspberry) Apply the change: 
```
sudo /etc/init.d/dphys-swapfile restart swapon -s
```
- Clone the realsense repo and create a new `udev` rule:
```
cd ~
git clone https://github.com/IntelRealSense/librealsense.git
cd librealsense
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/ 
```
- Apply the change (needs to be run by root):
```
sudo su
udevadm control --reload-rules && udevadm trigger
exit
```
- Add the following lines to the end of your `.bashrc` file (some of these are first needed at later steps):
```
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

export PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=cpp
export PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION_VERSION=3

export PYTHONPATH=$PYTHONPATH:/usr/local/lib:/home/pi/librealsense/build/wrappers/python
```

- Apply the change:
```
source ~/.bashrc
```
#### Installation

- Install `protobuf` — Google's language-neutral, platform-neutral, extensible mechanism for serializing structured data:
```
cd ~
git clone --depth=1 -b v3.10.0 https://github.com/google/protobuf.git
cd protobuf
./autogen.sh
./configure
make -j4
sudo make install
cd python
export LD_LIBRARY_PATH=../src/.libs
python3 setup.py build --cpp_implementation 
python3 setup.py test --cpp_implementation
sudo python3 setup.py install --cpp_implementation
sudo ldconfig
protoc --version # libprotoc 3.10.0
```
(Running the python tests might throw errors, but the installation still worked fine for me in the end.)

- Install `libtbb-dev` parallelism library for C++:
```
cd ~
wget https://github.com/PINTO0309/TBBonARMv7/raw/master/libtbb-dev_2018U2_armhf.deb
sudo dpkg -i ~/libtbb-dev_2018U2_armhf.deb
sudo ldconfig
rm libtbb-dev_2018U2_armhf.deb
```

- Change default C/C++ compiler to clang ([#9962](https://github.com/IntelRealSense/librealsense/issues/9962))
```
export CC=/usr/bin/clang
export CXX=/usr/bin/clang++
```
- Install RealSense SDK `librealsense`:
```
cd ~/librealsense
mkdir  build  && cd build
cmake .. -DBUILD_EXAMPLES=true -DCMAKE_BUILD_TYPE=Release -DFORCE_LIBUVC=true -DOTHER_LIBS="-latomic"
make -j2
sudo make install
```
- Install RealSense SDK `pyrealsense2` Python bindings for `librealsense`:
```
cd ~/librealsense/build
cmake .. -DBUILD_PYTHON_BINDINGS=bool:true -DPYTHON_EXECUTABLE=$(which python3)
make -j4
sudo make install
```

- Change the default compiler back to gcc
```
unset CC
unset CXX
```
#### Testing

I've included an example script for using the pyrealsense2 library. Tested with a D415. 

- Download the example python script from this repo
```
cd ~
wget https://raw.githubusercontent.com/mathklk/realsense_raspberry_pi4/master/example.py
chmod +x example.py
```
- Run the script (requires a desktop environment to show the image)
```
./example.py
```


## SIL Integration Of RealSense Camera With ROS2 And Gazebo For Object Detection

This section documents the Software-in-the-Loop integration of the custom F450 quadcopter, Intel RealSense D415 camera, Gazebo Classic, PX4 SITL, and ROS2 Humble for object detection and vision-based offboard alignment.

The implemented ROS2 workspace is:

```text
ros2_realsense_ws/
```

The main controller uses the RealSense RGB image to detect the target shape, draws bounding boxes, shows RGB and depth frames, and sends PX4 offboard position setpoints so the drone can hover and align side-to-side/up-down with the selected target.

### Workspace Layout

```text
ros2_realsense_ws/
  src/
    my_drone_vision/
      my_drone_vision/
        realsense_square_detector.py
        realsense_square_offboard_controller.py
      package.xml
      setup.py
    px4_msgs/
    realsense2_description/
    realsense_gazebo_plugin/
    realsense-ros/
```

### Requirements

- Ubuntu 22.04
- ROS2 Humble
- PX4 SITL
- Gazebo Classic
- Micro XRCE-DDS Agent
- OpenCV / `cv_bridge`
- PX4 ROS2 message package matching the PX4-Autopilot checkout

The controller expects the Gazebo Classic quadcopter model to publish these RealSense topics:

```text
/camera/color/image_raw
/camera/aligned_depth_to_color/image_raw
```

It also expects PX4 uORB DDS bridge topics such as:

```text
/fmu/out/vehicle_local_position_v1
/fmu/out/vehicle_status_v1
/fmu/out/vehicle_command_ack
/fmu/in/offboard_control_mode
/fmu/in/trajectory_setpoint
/fmu/in/vehicle_command
```

### Build

From the workspace root:

```bash
cd ~/Quadcopter/ros2_realsense_ws
source /opt/ros/humble/setup.bash
PYTHONNOUSERSITE=1 colcon build --packages-select px4_msgs my_drone_vision --event-handlers console_direct+
```

Source the workspace after building:

```bash
source /opt/ros/humble/setup.bash
source ~/Quadcopter/ros2_realsense_ws/install/setup.bash
```

### Run PX4 SITL

Start the custom F450 quadcopter in the custom Gazebo Classic world from the PX4-Autopilot checkout:

```bash
cd ~/PX4-Autopilot
make px4_sitl gazebo-classic_quad_f450_camera__test_world
```

In another terminal, start the Micro XRCE-DDS Agent:

```bash
MicroXRCEAgent udp4 -p 8888
```

Verify that ROS2 can see the camera and PX4 topics:

```bash
source /opt/ros/humble/setup.bash
source ~/Quadcopter/ros2_realsense_ws/install/setup.bash
ros2 topic list
```

### Run The Controller

```bash
source /opt/ros/humble/setup.bash
source ~/Quadcopter/ros2_realsense_ws/install/setup.bash
ros2 run my_drone_vision realsense_square_offboard_controller
```

The controller will:

- Subscribe to the RealSense RGB and aligned depth images.
- Detect the largest visible target shape.
- Publish annotated detections on `/camera/squares/annotated`.
- Publish bounding boxes on `/camera/squares/bounding_boxes`.
- Publish PX4 offboard position setpoints.
- Auto-request Offboard mode and arm by default.
- Stop publishing offboard heartbeat/setpoints when PX4 leaves Offboard mode, so external landing commands can take control.

### Useful Parameters

Run with ROS2 parameter overrides like this:

```bash
ros2 run my_drone_vision realsense_square_offboard_controller --ros-args -p display_scale:=0.35
```

Common parameters:

```text
image_topic                         /camera/color/image_raw
depth_topic                         /camera/aligned_depth_to_color/image_raw
show_window                         true
display_scale                       0.5
takeoff_height                      -1.5
lateral_local_axis                  y
lateral_axis_sign                   1.0
center_deadband_px                  45.0
max_lateral_velocity                0.08
max_vertical_velocity               0.2
position_limit_enabled              true
position_x_min_m                    -0.35
position_x_max_m                    2.95
position_y_min_m                    -6.70
position_y_max_m                    -0.10
auto_arm                            true
auto_offboard                       true
release_on_external_mode_change     true
```

If the drone moves in the wrong side direction, flip the lateral sign:

```bash
ros2 run my_drone_vision realsense_square_offboard_controller --ros-args -p lateral_axis_sign:=-1.0
```

If the lateral correction is mapped to the wrong PX4 local axis, switch it:

```bash
ros2 run my_drone_vision realsense_square_offboard_controller --ros-args -p lateral_local_axis:=x
```

To run without the OpenCV display window:

```bash
ros2 run my_drone_vision realsense_square_offboard_controller --ros-args -p show_window:=false
```

### Detector-Only Node

The package also includes a detector-only node that publishes annotated images and bounding boxes without commanding PX4:

```bash
source /opt/ros/humble/setup.bash
source ~/Quadcopter/ros2_realsense_ws/install/setup.bash
ros2 run my_drone_vision realsense_square_detector
```

### Landing Behavior

The offboard controller releases control when PX4 leaves Offboard mode. To land from the PX4 shell or QGroundControl, first switch out of Offboard/command land. Once PX4 leaves Offboard, the controller stops sending heartbeat and trajectory setpoints.

Example from the PX4 shell:

```bash
commander land
```

### Implementation Notes

- The controller does not command forward/backward motion. It holds the initial local x/y position and only adjusts the configured lateral axis plus altitude.
- Yaw and yaw speed setpoints are sent as `NaN`, allowing PX4 to keep the current yaw instead of rotating the drone during arming/offboard entry.
- The RealSense optical frame uses image coordinates where x is right, y is down, and depth is forward. This controller uses image-center error for visual servoing and does not convert pixel coordinates into full world coordinates.
- Keep `px4_msgs` synchronized with the PX4-Autopilot version used for SITL.

### Simulation Video

<p align="center">
  <img src="2026-07-2413-38-53-ezgif.com-video-to-gif-converter.gif"
       alt="RealSense D415 Gazebo Classic object detection simulation" width="800"/><br>
  <b>RealSense D415 Gazebo Classic object detection and PX4 offboard visual alignment.</b>
</p>


## SLAM Implementation

> **Status: UNDER DEVELOPMENT**
>
> Initial RTAB-Map RGB-D SLAM integration has been added for simulation testing. Full SLAM-to-PX4/NMPC integration is still under development.

### Initial RGB-D SLAM Implementation

The first SLAM implementation step uses **RTAB-Map RGB-D SLAM** in Gazebo Classic. This is the practical starting point because the simulated RealSense D415 already publishes synchronized RGB, aligned depth, and camera info topics.

Implemented ROS2 launch file:

```text
ros2_realsense_ws/src/my_drone_vision/launch/realsense_rtabmap_slam.launch.py
```

The launch file starts:

- `rtabmap_sync/rgbd_sync`
- `rtabmap_odom/rgbd_odometry`
- `rtabmap_slam/rtabmap`
- `rtabmap_viz/rtabmap_viz`

Default SLAM input topics:

```text
RGB image:       /camera/color/image_raw
Depth image:     /camera/aligned_depth_to_color/image_raw
Camera info:     /camera/color/camera_info
RGB-D sync:      /rtabmap/rgbd_image
Odometry:        /rtabmap/odom
Database:        ~/.ros/rtabmap_f450_realsense.db
```

Run command:

```bash
source /opt/ros/humble/setup.bash
source ~/Quadcopter/ros2_realsense_ws/install/setup.bash
ros2 launch my_drone_vision realsense_rtabmap_slam.launch.py
```

This phase validates mapping and visual odometry in simulation before feeding SLAM odometry into PX4 or the NMPC control pipeline.

### Visual-Inertial SLAM Architecture
<p align="center">
  <img src="assets/SLAM.png" alt="Visual base slam"><br>
  <b>Visual base SLAM</b>
</p>

**Planned SLAM Framework**: **ORB-SLAM3** or **OpenVSLAM**
- **Visual features**: ORB (Oriented FAST and Rotated BRIEF) descriptors
- **IMU integration**: Tight coupling with Pixhawk IMU data  
- **Loop closure**: Bag-of-words based place recognition
- **Map representation**: Sparse keypoint-based 3D map



### Dense Mapping with Depth Information
<!--- 3D point cloud visualization from depth camera --->

**Dense reconstruction pipeline**:
1. **Keyframe selection**: Based on motion and visual overlap
2. **Point cloud generation**: RGB-D to 3D point transformation  
3. **Map fusion**: Integrate new observations with existing map
4. **Octomap representation**: Efficient 3D occupancy mapping



## Obstacle Detection & Avoidance

> **Status: UNDER DEVELOPMENT**
>
> Obstacle detection and avoidance are planned for the next perception-control integration phase. The current implementation focuses on camera simulation, target detection, visual alignment, and initial RGB-D SLAM testing.

### Real-time Obstacle Detection
<p align="center">
  <img src="assets/obstacle_avoidance.png" alt="Obstacle avoidance scheme"><br>
  <b>Obstacle avoidance scheme</b>
</p>

**Detection Strategy**:
- **Depth-based detection**: Analyze depth discontinuities
- **Semantic segmentation**: Identify different obstacle types
- **Motion detection**: Track dynamic obstacles
- **Safety zones**: Define keep-out regions around obstacles



### Path Planning Integration
<!--- 3D path planning visualization showing obstacle avoidance --->

**Avoidance Strategies**:
- **Potential field methods**: Attractive goals, repulsive obstacles
- **RRT* planning**: Rapidly-exploring random tree with optimization
- **Dynamic window approach**: Local velocity space planning
- **Integration with NMPC**: Constraints for obstacle avoidance


### Deep Learning Pipeline
<!--- Object detection results showing bounding boxes and classifications --->

**Detection Framework**: **YOLOv5/YOLOv8** for real-time object detection
- **Custom training**: Drone-specific object classes
- **Multi-scale detection**: Various object sizes and distances
- **Tracking integration**: Associate detections across frames
- **3D localization**: Combine 2D detection with depth information


## Software Architecture

### ROS Node Structure
<!--- ROS node graph showing computer vision nodes and topics --->

```
Vision System ROS Nodes:
├── camera_driver          # RealSense camera interface
├── slam_node             # Visual-inertial SLAM
├── obstacle_detector     # Real-time obstacle detection  
├── object_tracker        # Multi-object tracking
├── path_planner          # Obstacle-aware planning
└── vision_controller     # High-level coordination
```

**Key ROS Topics**:
```python
# Camera data
/camera/color/image_raw         # RGB images
/camera/depth/image_rect_raw    # Depth images  
/camera/color/camera_info       # Camera parameters

# SLAM outputs
/slam/pose                      # Current camera pose
/slam/map_points               # 3D map landmarks
/slam/trajectory               # Estimated trajectory

# Object detection
/objects/detections            # 2D bounding boxes
/objects/tracks_3d             # 3D tracked objects

# Navigation
/obstacles/point_cloud         # Obstacle point cloud
/navigation/waypoints          # Planned waypoints
/navigation/local_costmap      # Local obstacle costs
```

### Integration with Flight Controller
<!--- System integration diagram showing vision-control loop --->


## Performance Requirements

### Computational Targets
<!--- Performance benchmarks showing processing times --->

| Component | Target Frequency | Max Latency | Resource Usage |
|-----------|-----------------|-------------|----------------|
| **SLAM** | 30 Hz | 33 ms | 2 CPU cores, 1GB RAM |
| **Obstacle Detection** | 20 Hz | 50 ms | 1 CPU core, 512MB RAM |
| **Object Tracking** | 15 Hz | 67 ms | GPU acceleration preferred |
| **Path Planning** | 10 Hz | 100 ms | 1 CPU core, 256MB RAM |

### Hardware Optimization
- **GPU acceleration**: NVIDIA Jetson integration (future upgrade)
- **Model optimization**: TensorRT/ONNX for inference speed
- **Memory management**: Efficient buffer handling for image data
- **Parallel processing**: Multi-threading for concurrent tasks

## Testing & Validation

### Simulation Environment
<!--- Gazebo simulation screenshots showing vision-based navigation --->

**Test Scenarios**:
1. **Indoor navigation**: Structured environments with walls, furniture
2. **Outdoor exploration**: Natural environments with trees, rocks
3. **Dynamic obstacles**: Moving objects and people
4. **Lighting variations**: Different illumination conditions

### Validation Metrics


## Future Development

### Phase 1: Basic Visual SLAM (Current Focus)
- [ ] RealSense camera integration and calibration
- [ ] ORB-SLAM3 implementation and tuning
- [ ] Basic obstacle detection using depth data
- [ ] Vision ROS integration with the existing control system

### Phase 2: Advanced Navigation
- [ ] Dense mapping and 3D reconstruction
- [ ] Advanced obstacle avoidance algorithms
- [ ] Multi-sensor fusion (camera + lidar)
- [ ] Outdoor GPS-denied navigation

### Phase 3: Intelligent Behaviors  
- [ ] Object detection and tracking
- [ ] Semantic scene understanding
- [ ] Autonomous mission planning
- [ ] Human-robot interaction capabilities

## Related Documentation

- **[Hardware Setup](Hardware-Setup)** - Camera mounting and integration details
- **[ROS Integration](ROS-Integration)** - Software architecture and communication
- **[NMPC Implementation](NMPC-Implementation)** - Control system integration

## References & Resources

- **ORB-SLAM3**: [Real-time SLAM Library](https://github.com/UZ-SLAMLab/ORB_SLAM3)
- **Intel RealSense SDK**: [Camera drivers and tools](https://github.com/IntelRealSense/librealsense)
- **OpenCV**: [Computer vision library](https://opencv.org/)
- **ROS Navigation Stack**: [Navigation framework](http://wiki.ros.org/navigation)

---

*This computer vision roadmap demonstrates a comprehensive approach to autonomous navigation, combining established SLAM techniques with modern deep learning methods for robust perception in diverse environments.*
