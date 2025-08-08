# Installation Guide & Troubleshooting

Essential installation procedures and troubleshooting for the current autonomous drone project setup.

## Overview

This guide covers the installation of components that are currently implemented in the project:
- **Hardware**: F450 frame, Pixhawk, Raspberry Pi 4B
- **Software**: ROS2 Humble, MAVROS2, Python NMPC algorithms
- **Development**: Basic testing and communication setup

## Hardware Installation

### Pixhawk Configuration

**Challenge**: Initial Pixhawk setup and parameter configuration
**Difficulty**: High - Requires understanding of flight control parameters

**Key Steps**:
1. **Firmware Selection**: 
   - Use PX4 firmware (recommended for custom control algorithms)
   - Flash via QGroundControl

2. **Critical Parameters for Development**:
   ```bash
   # Connect to Pixhawk via QGroundControl
   # Essential parameters for testing:
   CBRK_IO_SAFETY: 22027     # Disable safety switch
   SYS_AUTOSTART: 4001       # Generic Quadcopter X
   COM_ARM_WO_GPS: 1         # Allow indoor testing without GPS
   ```

3. **Sensor Calibration**:
   - Accelerometer (level surface)
   - Magnetometer (away from metal)
   - Gyroscope (keep stationary)

**Common Issues**:
- GPS module not detected → Check connector orientation
- Compass interference → Move away from power distribution board
- Won't arm → Check `arm check` in QGroundControl console

### Raspberry Pi - Pixhawk Communication

**Challenge**: Reliable MAVLink communication for ROS2 integration
**Difficulty**: Medium-High - Critical for motor testing code

**UART Configuration on RPi**:
```bash
# Edit /boot/config.txt
sudo nano /boot/config.txt
# Add these lines:
enable_uart=1
dtoverlay=disable-bt

# Edit /boot/cmdline.txt
sudo nano /boot/cmdline.txt
# Remove: console=serial0,115200

# Reboot required
sudo reboot
```

**Wiring Verification**:
- RPi GPIO 14 (TX) → Pixhawk TELEM2 RX
- RPi GPIO 15 (RX) → Pixhawk TELEM2 TX
- Common ground connection

**Test Connection**:
```bash
# Install MAVLink tools
pip3 install pymavlink dronekit

# Test basic communication
python3 -c "
from dronekit import connect
vehicle = connect('/dev/serial0', baud=57600, wait_ready=True)
print(f'Connected: {vehicle.version}')
vehicle.close()
"
```

**Common Issues**:
- Permission denied → `sudo usermod -a -G dialout $USER` (logout/login required)
- No heartbeat → Swap RX/TX wires, check baud rate
- Connection timeout → Verify Pixhawk TELEM2 is enabled

## Software Installation

### ROS2 Humble Setup

**Essential for current motor testing code**

**Installation**:
```bash
# Install ROS2 Humble
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl gnupg lsb-release

# Add ROS2 apt repository
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistrib/master/ros.asc | sudo apt-key add -
sudo sh -c 'echo "deb http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/ros2-latest.list'

# Install ROS2 Humble
sudo apt update
sudo apt install ros-humble-desktop
```

**Workspace Setup**:
```bash
# Create workspace for your drone code
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws

# Source ROS2 in bashrc
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc

# Build workspace
colcon build
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

### MAVROS2 Installation

**Required for motor_test_mavros2.cpp**

```bash
# Install MAVROS2 for ROS2 Humble
sudo apt install ros-humble-mavros ros-humble-mavros-extras

# Install GeographicLib datasets (required for GPS)
sudo /opt/ros/humble/lib/mavros/install_geographiclib_datasets.sh
```

**Test MAVROS2 Connection**:
```bash
# Launch MAVROS2 with serial connection
ros2 launch mavros px4.launch fcu_url:=/dev/serial0:57600
```

### Python Environment for NMPC

**For your algorithm development**

```bash
# Install Python dependencies
pip3 install numpy scipy matplotlib casadi

# For your NMPC algorithms
pip3 install control slycot  # Control systems library

# Development tools
pip3 install ipython jupyter  # For algorithm testing
```

### Acados Installation

**Challenge**: Building Acados with all dependencies and Python interface
**Difficulty**: High - Required for NMPC optimization

**Build Process**:
```bash
# Install build dependencies
sudo apt install cmake build-essential gfortran

# Clone and build Acados
git clone https://github.com/acados/acados.git
cd acados
git submodule update --recursive --init

mkdir build
cd build
cmake -DACADOS_WITH_QPOASES=ON -DACADOS_WITH_HPIPM=ON ..
make install -j$(nproc)

# Python interface
cd ..
pip3 install -e interfaces/acados_template

# Set environment variables
echo 'export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:~/acados/lib' >> ~/.bashrc
echo 'export ACADOS_SOURCE_DIR=~/acados' >> ~/.bashrc
source ~/.bashrc
```

**Common Issues**:
- Missing Fortran compiler → Install gfortran
- Python interface import errors → Check PYTHONPATH and LD_LIBRARY_PATH
- Solver convergence issues → Tune initial guess and constraints

## Building Your Current Code

### ROS2 Package Build

```bash
# Navigate to your workspace
cd ~/ros2_ws

# Copy your src/ directory to workspace
cp -r /path/to/your/Quadcopter/src/* ~/ros2_ws/src/

# Install dependencies
rosdep install --from-paths src --ignore-src -r -y

# Build your drone_control package
colcon build --packages-select drone_control

# Source the workspace
source install/setup.bash
```

### Test Motor Control Node

```bash
# After building, test your motor control
ros2 run drone_control motor_test_mavros2

# In another terminal, check topics
ros2 topic list
ros2 topic echo /mavros/state
```

## Python Algorithm Testing

### NMPC Development Environment

```bash
# Test your NMPC algorithms
cd ~/Quadcopter/algorithms/nmpc

# Run single shooting NMPC
python3 single_shooting_nmpc.py

# Run multiple shooting NMPC
python3 multiple_shooting_nmpc.py
```

**Common Issues**:
- `ImportError: casadi` → `pip3 install casadi`
- Solver convergence failures → Check initial conditions and constraints
- Performance issues → Verify algorithm parameters

## Basic Testing Procedures

### Communication Test

```bash
# 1. Verify Pixhawk connection
ls -la /dev/serial0  # Should show device

# 2. Test MAVROS2 connection
ros2 launch mavros px4.launch fcu_url:=/dev/serial0:57600

# 3. Check heartbeat in another terminal
ros2 topic echo /mavros/state
# Should show connected: True
```

### Motor Test Preparation

```bash
# Safety checklist before motor testing:
# [ ] Props removed
# [ ] Battery connected
# [ ] Pixhawk armed via QGroundControl
# [ ] MAVROS2 connected

# Run motor test node
ros2 run drone_control motor_test_mavros2
```

## Development Workflow

### Recommended Development Process

1. **Algorithm Development**: Test NMPC algorithms in Python first
2. **Simulation**: Use software-in-the-loop when available  
3. **Hardware Testing**: Start with motor testing (props off)
4. **Integration**: Combine control algorithms with ROS2 nodes

### Safety for Current Setup

**Ground Testing Only**:
- Always remove propellers during development
- Have manual RC control ready
- Monitor battery voltage
- Test communication before motor commands

## Troubleshooting Current Issues

### Motor Test Won't Run

**Check List**:
1. MAVROS2 connected: `ros2 topic list | grep mavros`
2. Vehicle armed: `ros2 topic echo /mavros/state`
3. Node built properly: `colcon build --packages-select drone_control`
4. Permissions: User in dialout group

### NMPC Algorithm Issues

**Performance Problems**:
- Check solver convergence in console output
- Verify constraint formulation
- Test with simpler reference trajectories
- Monitor solve times

### Communication Dropouts

**Diagnostic Steps**:
1. Check physical connections (loose wires)
2. Monitor serial port: `dmesg | grep tty`
3. Test baud rate: Try 115200 instead of 57600
4. Check for interference from power systems

## Next Steps

As you add more components, this guide will expand to include:
- Intel RealSense camera setup (when computer vision is implemented)
- Advanced ROS2 nodes and launch files
- Flight testing procedures (when ready for flight)
- Additional sensor integration

## Related Documentation

- **[Hardware Setup](Hardware-Setup)** - Component specifications and connections  
- **[ROS Integration](ROS-Integration)** - System architecture details
- **[NMPC Implementation](NMPC-Implementation)** - Algorithm documentation

---

*This installation guide focuses on the essential setup needed for current project development and testing.*