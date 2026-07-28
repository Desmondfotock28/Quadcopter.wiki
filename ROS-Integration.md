# ROS Integration

ROS2 implementation for drone control, NMPC trajectory tracking, and system testing.

## Overview

The project uses ROS2 Humble with two main workspaces:
1. **`nmpc_px4_ros2_ws/`** - NMPC controller for SITL simulation and development
2. **`drone_control_ros2_ws/src/`** - Deployment packages for Raspberry Pi hardware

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
└── drone_control_ros2_ws/                        # Hardware deployment workspace
    └── src/
        └── drone_control/ 
                └── cpp_nodes/ 
                    └──  motor_test_mavros2.cpp     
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
drone_control_ros2_ws/src/drone_control/
├── CMakeLists.txt
├── package.xml
└── cpp_nodes/
    └── motor_test_mavros2.cpp
```

### Motor Test Node

A C++ ROS2 node that validates the Raspberry Pi -> MAVROS2 -> Pixhawk -> motor communication chain through a timed motor sequence.

**Functionality:**
- Establishes connection with flight controller
- Runs each motor for a 10 second test interval
- Drops to minimum throttle for 0.5 seconds before disarming
- Implements safety timeouts and a controlled shutdown sequence
- Provides connection and test status feedback

**Architecture:**
- **Publishers** for sending control commands
- **Subscribers** for monitoring system state
- **Service clients** for system commands
- **Timer-based** execution loop

### Building and Running

Run these commands on the Raspberry Pi from the hardware deployment workspace:

```bash
cd ~/Quadcopter/drone_control_ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-select drone_control
source install/setup.bash
```

Before running the motor test, verify the Pixhawk serial device is available:

```bash
hostname
ls -l /dev/ttyAMA0
```

If `/dev/ttyAMA0` exists, start MAVROS2 in one terminal:

```bash
cd ~/Quadcopter/drone_control_ros2_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 run mavros mavros_node --ros-args -p fcu_url:=/dev/ttyAMA0:921600
```

In a second terminal, confirm MAVROS2 is connected:

```bash
source /opt/ros/humble/setup.bash
source ~/Quadcopter/drone_control_ros2_ws/install/setup.bash
ros2 topic echo /mavros/state --once
```

Only proceed when the state output reports `connected: true`.

With propellers removed and the frame secured, run:

```bash
ros2 run drone_control motor_test_mavros2
```

Do not use `scripts/run_mavros2_motor_test.sh` until its shell escaping and shutdown behavior have been verified.

### Motor Test Outcome

The hardware test confirms that MAVROS2 can command the Pixhawk and that the motors respond to the timed sequence.

<p align="center">
  <img src="motor_test.gif" alt="Motor test outcome" width="800"/><br>
  <b>Motor test outcome on the hardware platform, using the first 7 seconds of the test clip.</b>
</p>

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

### Installation

For installation steps (dependencies, building, copying Gazebo models), see [Installation Guide - SITL Simulation Setup](Installation-Guide#part-3-sitl-simulation-setup).

### Running the Simulation

Once installed, run in three separate terminals:

**Terminal 1: PX4 SITL**
```bash
cd ~/PX4-Autopilot
make px4_sitl gz_quad_f450_camera
```

**Terminal 2: MicroXRCEAgent**
```bash
MicroXRCEAgent udp4 -p 8888
```

**Terminal 3: NMPC Flight Mode**
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws
source install/setup.bash
ros2 launch nmpc_px4_ros2_bringup bringup.launch.py
```

**In QGroundControl:** Arm the drone, takeoff, and select **NMPC Flight Mode** from available flight modes.

### Optional: Regenerate Solver

If you modify system parameters or want different solver options:
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws/src/nmpc_px4_ros2/scripts
python3 nmpc_flight_mode.py
```
Then rebuild the workspace and update CMakeLists.txt paths to your Acados installation.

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
