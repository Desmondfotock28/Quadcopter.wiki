# Installation Guide

Clear setup guide showing what runs where in this project.

## System Overview

**Local Development PC**: Algorithm development and testing (Python NMPC)
**Raspberry Pi 4B** (on drone): Motor control and hardware interface (ROS2/MAVROS2)

---

## Part 1: Local PC Setup (Algorithm Development)

### Purpose
Develop and test NMPC algorithms before deployment. No hardware needed.

### Prerequisites
- Python 3.10+
- [Acados](https://docs.acados.org/installation/) (required for real-time NMPC variants)

### Installation
```bash
# Install Python dependencies
pip3 install -r requirements.txt
# Main packages: numpy, casadi, acados_template
```

### Running NMPC Algorithms
```bash
# Navigate to algorithms folder
cd Quadcopter/algorithms/nmpc

# Test single shooting NMPC
python Multiple_Single_shooting/single_shooting_nmpc.py

# Test multiple shooting NMPC
python Multiple_Single_shooting/multiple_shooting_nmpc.py

# Test active subspace methods
python active_subspace/single_shooting_active_subspace.py
```

These are standalone Python scripts for algorithm development - they don't connect to any hardware.

---

## Part 2: Raspberry Pi Setup (Drone Control)

### Purpose
Run motor control on actual drone hardware via Pixhawk connection.

### Prerequisites
- Raspberry Pi 4B mounted on drone
- Connected to Pixhawk via UART pins
- SSH access to RPi

### Installation on Raspberry Pi

```bash
# SSH into your Raspberry Pi
ssh [username]@[rpi-ip-address]

# Install ROS2 Humble
sudo apt update
sudo apt install ros-humble-desktop

# Install MAVROS2 
sudo apt install ros-humble-mavros ros-humble-mavros-extras
sudo /opt/ros/humble/lib/mavros/install_geographiclib_datasets.sh

# Clone the project
cd ~/
git clone https://github.com/Desmondfotock28/Quadcopter.git

# Build ROS2 package
cd ~/Quadcopter
source /opt/ros/humble/setup.bash
colcon build --packages-select drone_control
source install/setup.bash
```

### Running Motor Control on Raspberry Pi

```bash
# SSH into RPi
ssh [username]@[rpi-ip-address]

cd ~/Quadcopter

# Option 1: Run with helper script
./scripts/run_mavros2_motor_test.sh

# Option 2: Manual start (two terminals)
# Terminal 1:
./scripts/start_mavros2.sh

# Terminal 2:
ros2 run drone_control motor_test_mavros2
```

** Safety: Always remove propellers when testing!**

---

## Quick Reference

| Task | Where to Run | Command |
|------|--------------|---------|
| NMPC algorithm testing | Local PC | `python algorithms/nmpc/*.py` |
| Motor control | Raspberry Pi (SSH) | `./scripts/run_mavros2_motor_test.sh` |
| Build ROS2 package | Raspberry Pi (SSH) | `colcon build --packages-select drone_control` |

---

## Part 3: SITL Simulation Setup

Run NMPC trajectory tracking in Gazebo simulation with PX4.

### Prerequisites

Install the following (follow official guides):
- [ROS2 Humble](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [PX4 Autopilot](https://docs.px4.io/main/en/dev_setup/building_px4.html)
- [PX4 ROS2 Setup](https://docs.px4.io/main/en/ros2/user_guide.html) (includes MicroXRCEAgent)
- [Acados](https://docs.acados.org/installation/)
- [QGroundControl](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/getting_started/index.html)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Desmondfotock28/Quadcopter.git
cd Quadcopter
```

2. Build the ROS2 workspace:
```bash
cd nmpc_px4_ros2_ws
source /opt/ros/humble/setup.bash
colcon build
source install/setup.bash
```

3. Copy custom Gazebo models to PX4:
```bash
cd ~/Quadcopter/model
cp -r quad_f450_camera quad_f450_camera_base ~/PX4-Autopilot/Tools/simulation/gz/models/
cd ~/Quadcopter/model/airframes
cp 22000_gz_quad_f450_camera 22000_gz_quad_f450_camera.post ~/PX4-Autopilot/ROMFS/px4fmu_common/init.d-posix/airframes/
```

For running the simulation, see [ROS Integration - SITL Simulation Setup](ROS-Integration#sitl-simulation-setup).

---

*This guide separates local algorithm development from on-drone hardware control.*