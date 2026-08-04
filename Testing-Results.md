# Testing Results

Validation record for the autonomous F450 quadcopter project. This page documents the deployment framework, completed tests, test procedures, observations, and results collected during simulation and hardware validation.

> **Status: In Progress**
>
> The deployment framework, SIL validation, and motor communication test are documented here as the baseline for upcoming hardware and flight tests.

## Deployment Framework

The deployment architecture separates the onboard autonomy software from the flight controller safety layer. The NMPC ROS2 node runs on the Raspberry Pi 4B companion computer. The Pixhawk handles low-level motor output through PWM outputs and keeps the RC transmitter available as a safety fallback.

<p align="center">
  <img src="deployment_framework1.png" alt="F450 quadcopter deployment framework" width="900"/><br>
  <b>Hardware deployment framework for Raspberry Pi, Pixhawk, and F450 motor-output validation.</b>
</p>

### NMPC Hardware Path

```text
Laptop -> SSH -> Raspberry Pi 4B -> NMPC ROS2 Node -> Micro XRCE-DDS / PX4 ROS2 -> Pixhawk -> PWM Outputs -> ESCs/Motors
```

This is the path used for deploying the NMPC controller. The laptop is only used for SSH, launch control, logging, monitoring, and QGroundControl. The real-time controller must run on the Raspberry Pi 4B.

### Motor Test Path

```text
Laptop -> SSH -> Raspberry Pi 4B -> MAVROS2 -> MAVLink -> Pixhawk -> PWM Outputs -> ESCs/Motors
```

This is the path already validated by the motor command test. It confirms the Raspberry Pi to Pixhawk to motor output chain, but it is separate from the PX4 ROS2 NMPC controller path.

### Safety Path

```text
RC Transmitter -> Pixhawk -> PWM Outputs -> ESCs/Motors
```

The safety path is independent of the Raspberry Pi and ROS2 stack, allowing the Pixhawk and RC transmitter to remain available for fallback control during hardware testing.

## Test Matrix

| Test Area | Environment | Status | Evidence |
|-----------|-------------|--------|----------|
| NMPC numerical validation | Local PC / Raspberry Pi benchmark | Completed | Tracking plots and solver timing |
| PX4/Gazebo SIL trajectory tracking | ROS2 + PX4 SITL + Gazebo | Completed | Simulation GIF and ROS integration notes |
| RealSense object detection SIL | ROS2 + PX4 SITL + Gazebo Classic | Completed | Detection/alignment GIF |
| Raspberry Pi to Pixhawk motor command test | Hardware bench test | Completed | Motor test GIF/video |
| Real-world NMPC flight test | Physical F450 platform | Pending | To be recorded |
| Vision-assisted flight test | Physical F450 platform | Pending | To be recorded |

## Completed Validation

### NMPC Controller Performance

The NMPC controller variants were validated through trajectory tracking tests and solver performance measurements. The existing results compare multiple-shooting NMPC and feedback-linearized MPC using Acados-generated solvers.

Related page: [NMPC Implementation](NMPC-Implementation)

### Software-in-the-Loop Trajectory Tracking

The PX4/Gazebo SIL setup validates the ROS2 NMPC flight-mode integration before hardware deployment. The controller receives vehicle state feedback, tracks reference trajectories, and commands PX4 through the ROS2 integration layer.

Related pages:

- [ROS Integration](ROS-Integration)
- [NMPC Implementation](NMPC-Implementation)

### RealSense Vision SIL

The RealSense D415 simulation validates RGB/depth topic publishing, object detection, annotated image output, and PX4 offboard visual alignment in Gazebo Classic.

Related page: [Computer Vision](Computer-Vision)

### Motor Command Validation

The motor test validates the Raspberry Pi to MAVROS2 to Pixhawk to motor communication chain. The test confirms that the Pixhawk receives commands from the companion computer and produces the expected motor output sequence.

Related page: [ROS Integration](ROS-Integration)

## Hardware Testing

This section defines the setup procedure for the first real-time NMPC hardware test using the deployment framework. The first tests must be bench tests with propellers removed.

### Test Objective

Validate that the NMPC controller can be deployed on the Raspberry Pi 4B, receive PX4 state feedback, publish controller output through the PX4 ROS2 interface, and remain blocked by the required safety gates until the operator intentionally enables actuator output.

### Required Hardware State

- F450 frame secured on the bench.
- Propellers removed.
- Pixhawk mounted and powered correctly.
- Raspberry Pi 4B powered and connected to the Pixhawk.
- RC transmitter bound to the receiver.
- Pixhawk safety switch connected, visible, and reachable.
- Battery connector physically accessible for immediate disconnect.
- QGroundControl connected and able to show arming, safety, and preflight status.

### Software To Run On The Raspberry Pi

The NMPC hardware test must be built and launched on the Raspberry Pi 4B, not on the laptop.

```bash
ssh [username]@[rpi-ip-address]
cd ~/Quadcopter/nmpc_px4_ros2_ws
source /opt/ros/humble/setup.bash
PYTHONNOUSERSITE=1 colcon build --packages-up-to nmpc_px4_ros2 nmpc_px4_ros2_bringup --allow-overriding px4_msgs
source install/setup.bash
```

### Start PX4 ROS2 Bridge

Start the Micro XRCE-DDS Agent on the Raspberry Pi using the serial device connected to the Pixhawk:

```bash
MicroXRCEAgent serial --dev /dev/ttyAMA0 -b 921600
```

If the Pixhawk is connected through another device, replace `/dev/ttyAMA0` with the correct serial device.

### Read-Only Preflight Check

Run the preflight check before launching the NMPC controller:

```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws
./scripts/preflight_nmpc_hardware_check.sh
```

The checker must not arm the vehicle, switch modes, or send motor commands. It should be used to confirm the workspace, Pixhawk serial device, ROS2 tools, Micro XRCE-DDS Agent, and PX4 ROS2 topic visibility.

### Safety Switch Gate

The Pixhawk safety switch is a required gate for actuator-output testing.

Before actuator-output testing:

- Keep the safety switch locked while checking the workspace, topics, and launch files.
- Confirm `/fmu/out/vehicle_status` is visible.
- Confirm `pre_flight_checks_pass: true`.
- Confirm the RC transmitter can disarm or take over.
- Confirm QGroundControl can disarm.

Only during the actuator-output phase should the safety switch be pressed. In PX4 `vehicle_status`, the expected fields are:

```text
safety_button_available: true
safety_off: true
```

`safety_off: true` means the safety switch has been pressed and Pixhawk outputs are no longer locked by the safety switch.

### Safe Launch Sequence

Start with a non-actuating launch:

```bash
ros2 launch nmpc_px4_ros2_bringup hardware_safety_bringup.launch.py
```

This default launch should keep the NMPC controller disabled:

```text
enable_nmpc_controller:=false
enable_reference_publisher:=false
use_rviz:=false
```

After PX4 odometry and vehicle status are visible, start the reference publisher with a static trajectory:

```bash
ros2 launch nmpc_px4_ros2_bringup hardware_safety_bringup.launch.py \
  enable_reference_publisher:=true \
  ref_traj:=static
```

Only after all safety gates pass, enable the NMPC controller:

```bash
ros2 launch nmpc_px4_ros2_bringup hardware_safety_bringup.launch.py \
  enable_reference_publisher:=true \
  enable_nmpc_controller:=true \
  ref_traj:=static
```

The NMPC hardware launch should enable these software safety parameters:

```text
hardware_safety_gate: true
require_safety_switch: true
require_preflight_checks: true
```

With these enabled, the controller should not publish actuator setpoints unless PX4 status is available, PX4 is not in failsafe, preflight checks pass, and the safety switch reports `safety_off: true`.

### Arming And Mode Control

Do not let the NMPC test workflow auto-arm the vehicle. Arming and mode selection should remain operator-controlled through QGroundControl or the RC transmitter.

Recommended order:

1. Confirm propellers are removed and the frame is secured.
2. Confirm QGroundControl shows no critical preflight errors.
3. Confirm RC fallback is active.
4. Press the Pixhawk safety switch only when actuator output is intentionally expected.
5. Arm from QGroundControl or RC.
6. Select the NMPC/custom/offboard mode only after controller logs show valid odometry and valid reference trajectory.
7. Stay ready to switch out of the mode or disarm immediately.

### Abort Procedure

Use the fastest safe action available:

1. Switch out of NMPC/custom/offboard mode using RC or QGroundControl.
2. Disarm using RC or QGroundControl.
3. Use the configured kill switch if required.
4. Disconnect the battery if the vehicle does not respond.

### Hardware Test Data To Record

| Data | Source | Purpose |
|------|--------|---------|
| Vehicle status | `/fmu/out/vehicle_status` | Verify arming, safety switch, failsafe, and preflight status |
| Vehicle odometry | `/fmu/out/vehicle_odometry` | Verify state feedback to the controller |
| Vehicle control mode | `/fmu/out/vehicle_control_mode` | Verify current PX4 control mode |
| Reference trajectory | `ref_traj` | Verify trajectory input to NMPC |
| Optimal trajectory | `optimal_traj` | Verify NMPC prediction output |
| NMPC logs | `nmpc_flight_mode` terminal output | Verify solver status and setpoint behavior |
| QGroundControl messages | QGroundControl | Record preflight, arming, and failsafe messages |
| External video | Phone/camera | Document physical motor or flight response |

## Upcoming Test Procedure

### Pre-Test Checks

- Propellers removed for all bench tests.
- Frame secured before motor output validation.
- Battery voltage checked before powering the system.
- Pixhawk safety switch, arming state, and RC fallback verified.
- Raspberry Pi, Pixhawk, and ground laptop connected on the expected interfaces.
- PX4 ROS2 topic visibility confirmed before launching the NMPC controller.
- MAVLink connection confirmed when running MAVROS2 motor tests.

### Data To Record

| Data | Source | Purpose |
|------|--------|---------|
| Vehicle state | PX4 / MAVROS2 / ROS2 topics | Verify state feedback |
| Commanded setpoints | NMPC ROS2 node | Verify controller output |
| Motor outputs | Pixhawk / ESC response | Verify actuation path |
| Solver timing | NMPC node logs | Verify real-time feasibility |
| Tracking error | Reference and measured trajectory | Quantify controller performance |
| Video evidence | Camera / phone / screen capture | Document test outcome |

## Result Template

Use this format for each new test result:

```text
Test Name:
Date:
Environment:
Objective:
Setup:
Commands Used:
Observed Result:
Metrics:
Issues:
Conclusion:
Evidence:
```

## Related Documentation

- [Project Roadmap](Project-Roadmap)
- [Control Theory](Control-Theory)
- [NMPC Implementation](NMPC-Implementation)
- [ROS Integration](ROS-Integration)
- [Computer Vision](Computer-Vision)
- [Hardware Setup](Hardware-Setup)

---

*This page records validation progress from simulation to hardware deployment and flight testing.*
