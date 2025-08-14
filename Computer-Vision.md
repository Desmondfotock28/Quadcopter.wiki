# Computer Vision & Autonomous Navigation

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


## SLAM Implementation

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
*[PLACEHOLDER: 3D point cloud visualization from depth camera]*

**Dense reconstruction pipeline**:
1. **Keyframe selection**: Based on motion and visual overlap
2. **Point cloud generation**: RGB-D to 3D point transformation  
3. **Map fusion**: Integrate new observations with existing map
4. **Octomap representation**: Efficient 3D occupancy mapping



## Obstacle Detection & Avoidance

### Real-time Obstacle Detection
*[PLACEHOLDER: Obstacle detection visualization showing depth-based detection]*

**Detection Strategy**:
- **Depth-based detection**: Analyze depth discontinuities
- **Semantic segmentation**: Identify different obstacle types
- **Motion detection**: Track dynamic obstacles
- **Safety zones**: Define keep-out regions around obstacles

```python
class ObstacleDetector:
    def __init__(self, safety_distance=2.0):
        self.safety_distance = safety_distance
        self.obstacle_tracker = KalmanTracker()
        
    def detect_obstacles(self, depth_image, rgb_image):
        """Detect obstacles from depth and RGB data"""
        # Depth-based obstacle detection
        obstacles_depth = self.detect_depth_obstacles(depth_image)
        
        # Semantic segmentation for object classification
        obstacles_semantic = self.segment_objects(rgb_image)
        
        # Fuse detections
        obstacles = self.fuse_detections(obstacles_depth, obstacles_semantic)
        
        # Track obstacles over time
        tracked_obstacles = self.obstacle_tracker.update(obstacles)
        
        return tracked_obstacles
    
    def detect_depth_obstacles(self, depth_image):
        """Detect obstacles based on depth discontinuities"""
        # Apply depth filtering
        depth_filtered = cv2.medianBlur(depth_image, 5)
        
        # Detect edges in depth image
        depth_edges = cv2.Canny(depth_filtered.astype(np.uint8), 50, 150)
        
        # Find contours representing obstacles
        contours, _ = cv2.findContours(depth_edges, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
        
        obstacles = []
        for contour in contours:
            if cv2.contourArea(contour) > 100:  # Filter small detections
                # Extract obstacle properties
                x, y, w, h = cv2.boundingRect(contour)
                depth_roi = depth_filtered[y:y+h, x:x+w]
                avg_depth = np.mean(depth_roi[depth_roi > 0])
                
                obstacles.append({
                    'bbox': (x, y, w, h),
                    'depth': avg_depth,
                    'area': cv2.contourArea(contour)
                })
        
        return obstacles
```

### Path Planning Integration
*[PLACEHOLDER: 3D path planning visualization showing obstacle avoidance]*

**Avoidance Strategies**:
- **Potential field methods**: Attractive goals, repulsive obstacles
- **RRT* planning**: Rapidly-exploring random tree with optimization
- **Dynamic window approach**: Local velocity space planning
- **Integration with NMPC**: Constraints for obstacle avoidance

```python
def plan_obstacle_free_path(start_pose, goal_pose, obstacle_map, drone_radius=0.5):
    """Plan collision-free path using RRT*"""
    planner = RRTStar(
        start=start_pose,
        goal=goal_pose, 
        obstacle_map=obstacle_map,
        robot_radius=drone_radius,
        max_iterations=1000
    )
    
    # Find optimal path
    path, cost = planner.plan()
    
    # Smooth path for drone dynamics
    smooth_path = smooth_path_bspline(path)
    
    return smooth_path
```

## Object Detection & Tracking

### Deep Learning Pipeline
*[PLACEHOLDER: Object detection results showing bounding boxes and classifications]*

**Detection Framework**: **YOLOv5/YOLOv8** for real-time object detection
- **Custom training**: Drone-specific object classes
- **Multi-scale detection**: Various object sizes and distances
- **Tracking integration**: Associate detections across frames
- **3D localization**: Combine 2D detection with depth information

```python
class ObjectDetectionTracker:
    def __init__(self, model_path, confidence_threshold=0.5):
        # Load pre-trained YOLO model
        self.model = YOLO(model_path)
        self.confidence_threshold = confidence_threshold
        
        # Initialize multi-object tracker
        self.tracker = DeepSort()
        
    def detect_and_track(self, rgb_image, depth_image, camera_pose):
        """Detect and track objects in 3D space"""
        # Run object detection
        detections = self.model(rgb_image)
        
        # Filter by confidence
        filtered_detections = []
        for det in detections:
            if det.confidence > self.confidence_threshold:
                filtered_detections.append(det)
        
        # Update tracker
        tracked_objects = self.tracker.update(filtered_detections, rgb_image)
        
        # Convert 2D detections to 3D positions
        objects_3d = []
        for obj in tracked_objects:
            bbox = obj['bbox']
            depth_roi = self.extract_depth_roi(depth_image, bbox)
            position_3d = self.project_to_3d(bbox, depth_roi, camera_pose)
            
            objects_3d.append({
                'id': obj['track_id'],
                'class': obj['class'],
                'position_3d': position_3d,
                'confidence': obj['confidence']
            })
        
        return objects_3d
```

## Software Architecture

### ROS Node Structure
*[PLACEHOLDER: ROS node graph showing computer vision nodes and topics]*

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
*[PLACEHOLDER: System integration diagram showing vision-control loop]*

```python
class VisionNavigationController:
    def __init__(self):
        # Initialize ROS subscribers
        self.slam_sub = rospy.Subscriber('/slam/pose', PoseStamped, self.slam_callback)
        self.obstacles_sub = rospy.Subscriber('/obstacles/point_cloud', PointCloud2, self.obstacles_callback)
        
        # Initialize publishers  
        self.waypoint_pub = rospy.Publisher('/navigation/waypoints', Path, queue_size=10)
        
        # NMPC controller interface
        self.nmpc_controller = NMPCController()
        
    def slam_callback(self, pose_msg):
        """Process SLAM pose updates"""
        current_pose = pose_msg.pose
        
        # Update NMPC with current state
        self.nmpc_controller.update_state(current_pose)
        
        # Check if replanning needed
        if self.replan_required():
            self.plan_new_trajectory()
    
    def obstacles_callback(self, cloud_msg):
        """Process obstacle point cloud"""
        # Convert ROS point cloud to numpy
        obstacles = self.pointcloud_to_numpy(cloud_msg)
        
        # Update obstacle constraints in NMPC
        self.nmpc_controller.update_obstacles(obstacles)
```

## Performance Requirements

### Computational Targets
*[PLACEHOLDER: Performance benchmarks showing processing times]*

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
*[PLACEHOLDER: Gazebo simulation screenshots showing vision-based navigation]*

**Test Scenarios**:
1. **Indoor navigation**: Structured environments with walls, furniture
2. **Outdoor exploration**: Natural environments with trees, rocks
3. **Dynamic obstacles**: Moving objects and people
4. **Lighting variations**: Different illumination conditions

### Validation Metrics
```python
def evaluate_vision_system(ground_truth, estimated):
    """Comprehensive vision system evaluation"""
    metrics = {}
    
    # SLAM accuracy
    metrics['pose_rmse'] = compute_pose_rmse(ground_truth.poses, estimated.poses)
    metrics['map_accuracy'] = evaluate_map_quality(ground_truth.map, estimated.map)
    
    # Detection performance
    metrics['detection_precision'] = compute_precision(ground_truth.objects, estimated.objects)
    metrics['detection_recall'] = compute_recall(ground_truth.objects, estimated.objects)
    
    # Navigation success
    metrics['path_completion'] = compute_path_completion_rate(ground_truth.path, estimated.path)
    metrics['obstacle_collisions'] = count_collisions(estimated.trajectory, ground_truth.obstacles)
    
    return metrics
```

## Future Development

### Phase 1: Basic Visual SLAM (Current Focus)
- [ ] RealSense camera integration and calibration
- [ ] ORB-SLAM3 implementation and tuning
- [ ] Basic obstacle detection using depth data
- [ ] ROS integration with existing control system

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
- **[Testing Results](Testing-Results)** - Vision system validation data

## References & Resources

- **ORB-SLAM3**: [Real-time SLAM Library](https://github.com/UZ-SLAMLab/ORB_SLAM3)
- **Intel RealSense SDK**: [Camera drivers and tools](https://github.com/IntelRealSense/librealsense)
- **OpenCV**: [Computer vision library](https://opencv.org/)
- **ROS Navigation Stack**: [Navigation framework](http://wiki.ros.org/navigation)

---

*This computer vision roadmap demonstrates a comprehensive approach to autonomous navigation, combining established SLAM techniques with modern deep learning methods for robust perception in diverse environments.*