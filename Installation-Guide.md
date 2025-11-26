# Installation Guide

Clear setup guide showing what runs where in this project.

## System Overview

**Local Development PC**: Algorithm development and testing (Python NMPC)
**Raspberry Pi 4B** (on drone): Motor control and hardware interface (ROS2/MAVROS2)

---

## Part 1: Local PC Setup (Algorithm Development)

### Purpose
Develop and test NMPC algorithms before deployment. No hardware needed.

### Installation
```bash
# Install Python dependencies
pip3 install -r requirements.txt
# Main packages: numpy, casadi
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

*This guide separates local algorithm development from on-drone hardware control.*