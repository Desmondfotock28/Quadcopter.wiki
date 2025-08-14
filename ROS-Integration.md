# ROS Integration

ROS2 implementation for drone control and testing.

## Overview

The project uses ROS2 Humble with MAVROS2 for communication between the companion computer and flight controller. The current implementation provides a foundation for motor control and system testing.

## Package Structure

```
src/drone_control/
├── CMakeLists.txt
├── package.xml
└── cpp_nodes/
    └── motor_test_mavros2.cpp
```

## Motor Test Node

A C++ ROS2 node that validates the communication chain and tests motor control through a timed sequence.

### Functionality

- Establishes connection with flight controller
- Executes automated test sequence
- Implements safety features and timeouts
- Provides system status feedback

### Architecture

The node follows standard ROS2 patterns:
- **Publishers** for sending control commands
- **Subscribers** for monitoring system state
- **Service clients** for system commands
- **Timer-based** execution loop

## Building and Running

### Build Process

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select drone_control
source install/setup.bash
```

### Execution

Helper scripts are provided for simplified operation:
- Launch scripts for MAVROS2 connection
- Motor test execution scripts
- Automated cleanup procedures

## System Communication

The communication flow:
```
ROS2 Node → MAVROS2 → MAVLink → Flight Controller → Motors
```

## Safety Considerations

- Conservative control parameters
- Automatic timeouts
- Proper startup/shutdown sequences
- Always remove propellers during testing

## Development Foundation

This implementation provides:
- Validated communication pathway
- ROS2 package structure
- Testing framework
- Base for control algorithm integration

---

*Core ROS2 infrastructure for the autonomous quadcopter project.*