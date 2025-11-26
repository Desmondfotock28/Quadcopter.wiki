# ROS Integration

ROS2 implementation for drone control, NMPC trajectory tracking, and system testing.

## Overview

The project uses ROS2 Humble with two main workspaces:
1. **`nmpc_px4_ros2_ws/`** - NMPC controller for SITL simulation and development
2. **`src/drone_control/`** - Deployment packages for Raspberry Pi hardware

## Workspace Architecture

```
Quadcopter/
├── nmpc_px4_ros2_ws/           # SITL/Simulation workspace
│   └── src/
│       ├── nmpc_px4_ros2/              # NMPC flight mode node
│       ├── nmpc_px4_ros2_utils/        # Trajectory publisher, odometry tools
│       ├── nmpc_px4_ros2_interfaces/   # Custom message definitions
│       ├── px4_msgs/                   # PX4 message definitions
│       ├── px4-ros2-interface-lib/     # PX4-ROS2 interface library
│       └── 3rd_party/                  # Dependencies
│
└── src/                        # Hardware deployment workspace
    └── drone_control/
        └── cpp_nodes/
            └── motor_test_mavros2.cpp
```

---

## NMPC ROS2 Workspace (`nmpc_px4_ros2_ws/`)

The main development workspace for NMPC-based trajectory tracking with PX4 SITL.

### NMPC Flight Mode Node

Real-time NMPC controller using Acados solver for trajectory tracking.

**Key Features:**
- Trajectory tracking with TRACK/HOLD states
- Acados-based optimization (real-time capable)
- Direct integration with PX4 offboard control
- Configurable parameters via YAML

**Subscriptions:**
- Vehicle odometry (position, velocity, attitude)
- Reference trajectory

**Publications:**
- Actuator commands (thrust + torques)

### Reference Trajectory Node

Generates and publishes reference trajectories for the NMPC controller.

**Available Trajectories:**
- Circle
- Spiral
- Figure-8
- Straight line
- Static hover

### Building and Running

```bash
cd nmpc_px4_ros2_ws
source /opt/ros/humble/setup.bash
colcon build
source install/setup.bash

# Launch NMPC controller
ros2 launch nmpc_px4_ros2 bringup.launch.py
```

### Configuration

Parameters in `nmpc_px4_ros2/config/nmpc_params.yaml`:
```yaml
mass: 1.65              # kg
gravity: 9.8066         # m/s^2
thrust_weight_ratio: 2.85
thrust_coefficient: 1.28627e-05
max_omega: 900.0        # rpm
```

---

## Hardware Deployment (`src/drone_control/`)

Packages for deployment on the Raspberry Pi companion computer.

### Package Structure

```
src/drone_control/
├── CMakeLists.txt
├── package.xml
└── cpp_nodes/
    └── motor_test_mavros2.cpp
```

### Motor Test Node

A C++ ROS2 node that validates the communication chain and tests motor control through a timed sequence.

**Functionality:**
- Establishes connection with flight controller
- Executes automated test sequence
- Implements safety features and timeouts
- Provides system status feedback

**Architecture:**
- **Publishers** for sending control commands
- **Subscribers** for monitoring system state
- **Service clients** for system commands
- **Timer-based** execution loop

### Building and Running

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select drone_control
source install/setup.bash
```

Helper scripts are provided in `scripts/` folder:
- `scripts/start_mavros2.sh` - Launch MAVROS2 connection
- `scripts/run_mavros2_motor_test.sh` - Run motor test
- `scripts/stop_mavros2.sh` - Cleanup

---

## SITL Simulation Setup

Software-in-the-Loop (SIL) validation with ROS2, Gazebo, and PX4.

![Status](https://img.shields.io/badge/Status-Experimental-orange)
[![ROS 2 Compatible](https://img.shields.io/badge/ROS%202-Humble-blue)](https://docs.ros.org/en/humble/index.html)
[![PX4 Compatible](https://img.shields.io/badge/PX4-Autopilot-pink)](https://github.com/PX4/PX4-Autopilot)
[![Solver: ACADOS](https://img.shields.io/badge/Solver-ACADOS-brightgreen)](https://github.com/acados/acados)

This ROS2 package implements a nonlinear model predictive control (NMPC) pipeline for trajectory tracking of aerial vehicles running PX4 Autopilot. It uses ACADOS to define and solve the optimal control problem (OCP). The package uses the PX4 ROS2 Interface library developed by [Auterion](https://github.com/Auterion/px4-ros2-interface-lib).

<p align="center">
  <img src="https://raw.githubusercontent.com/Desmondfotock28/Quadcopter/main/nmpc_px4_ros2_ws/src/media/nmpc_px4_ros2_clip.gif"
       alt="Simulation GIF" width="800"/><br>
  <b>NMPC closed-loop trajectories with PX4 and ROS2.</b>
</p>

### Features

1. **System Dynamics and Solver Setup** - Utility script to define system dynamics, constraints, and solver options. Automatically generates C code using ACADOS.
2. **Trajectory Generation** - Utility script to generate common trajectories (helix, circle, etc.)
3. **Trajectory Tracking Node** - ROS2 node using generated C solver for direct actuator control
4. **Odometry Republisher Node** - Converts PX4 odometry to standard ROS2 messages for RViz
5. **External State Estimation Integration** - Fuses external state estimation (mocap, VIO, LIO) with PX4
6. **Utility Library** - NED/ENU and FRD/FLU coordinate transformations

### Requirements

- **ROS2 Humble:** [Installation Guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- **PX4 Autopilot Source:** [Building PX4](https://docs.px4.io/main/en/dev_setup/building_px4.html)
- **ROS2 PX4 Setup:** [User Guide](https://docs.px4.io/main/en/ros2/user_guide.html)
- **ACADOS:** [Installation](https://docs.acados.org/installation/)
- **QGroundControl Daily Build:** [Getting Started](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/getting_started/index.html)

### Installation

It is assumed that ACADOS is already installed.

1. Clone the repository:
```bash
git clone https://github.com/Desmondfotock28/Quadcopter.git
```

2. Navigate to the acados python script:
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws/src/nmpc_px4_ros2/scripts
```

3. (Optional) Generate C code for custom model/solver:
> **Note:** This step is optional since the model/solver are already defined for a standard F450 frame. Only needed if you change system parameters or want different solver options. Update the CMakeLists.txt paths to your acados installation.

```bash
python3 nmpc_flight_mode.py
```

4. Build ROS2 packages:
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws
colcon build
```

5. Launch PX4 simulation with custom F450 model:
```bash
cd ~/Quadcopter/model
cp -r quad_f450_camera quad_f450_camera_base ~/PX4-Autopilot/Tools/simulation/gz/models/
cd ~/Quadcopter/model/airframes
cp 22000_gz_quad_f450_camera 22000_gz_quad_f450_camera.post ~/PX4-Autopilot/ROMFS/px4fmu_common/init.d-posix/airframes/
cd ~/PX4-Autopilot
make px4_sitl gz_quad_f450_camera
```

6. Start MicroXRCEAgent:
```bash
MicroXRCEAgent udp4 -p 8888
```

7. Launch NMPC Flight Mode:
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws
source install/setup.bash
ros2 launch nmpc_px4_ros2_bringup bringup.launch.py
```

8. In QGroundControl: Arm the drone, takeoff, and select **NMPC Flight Mode** from available flight modes.

For algorithm details and performance analysis, see [NMPC Implementation](NMPC-Implementation).

---

## System Communication

### SITL (Simulation)
```
NMPC Node → PX4-ROS2 Interface → PX4 SITL → Gazebo
```

### Hardware (Raspberry Pi)
```
ROS2 Node → MAVROS2 → MAVLink → Pixhawk → Motors
```

## Safety Considerations

- Conservative control parameters
- Automatic timeouts
- Proper startup/shutdown sequences
- Always remove propellers during testing

## Related Documentation

- **[NMPC Implementation](NMPC-Implementation)** - Algorithm details and performance
- **[Control Theory](Control-Theory)** - Mathematical foundations
- **[Hardware Setup](Hardware-Setup)** - Physical integration

---

*ROS2 infrastructure for NMPC-based autonomous quadcopter control.*
