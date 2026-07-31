# Testing Results

Validation record for the autonomous F450 quadcopter project. This page documents the deployment framework, completed tests, test procedures, observations, and results collected during simulation and hardware validation.

> **Status: In Progress**
>
> The deployment framework, SIL validation, and motor communication test are documented here as the baseline for upcoming hardware and flight tests.

## Deployment Framework

The deployment architecture separates the onboard autonomy software from the flight controller safety layer. The NMPC ROS2 node runs on the Raspberry Pi 4B companion computer and communicates with the Pixhawk over MAVLink. The Pixhawk handles low-level motor output through PWM outputs and keeps the RC transmitter available as a safety fallback.

<p align="center">
  <img src="deployment_framework.png" alt="F450 quadcopter deployment framework" width="900"/><br>
  <b>Hardware deployment framework for Raspberry Pi, Pixhawk, and F450 motor-output validation.</b>
</p>

### Communication Path

```text
NMPC ROS2 Node (C++) -> Raspberry Pi 4B -> MAVLink -> Pixhawk -> PWM Outputs -> ESCs/Motors
```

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

## Upcoming Test Procedure

### Pre-Test Checks

- Propellers removed for all bench tests.
- Frame secured before motor output validation.
- Battery voltage checked before powering the system.
- Pixhawk safety switch, arming state, and RC fallback verified.
- Raspberry Pi, Pixhawk, and ground laptop connected on the expected interfaces.
- MAVLink connection confirmed before sending motor or offboard commands.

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
