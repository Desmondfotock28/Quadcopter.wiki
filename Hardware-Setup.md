# Hardware Setup Guide

Complete assembly and configuration guide for the F450 autonomous quadcopter build.

![F450 Drone Kit Components](assets/drone_kit.jpg)
*Complete F450 drone kit components laid out before assembly*

## Bill of Materials

### Core Components
| Component | Model | Purpose |
|-----------|-------|---------|
| **Frame** | F450 Drone Frame | Main platform structure |
| **Flight Controller** | Pixhawk & GPS Kits | Flight control and navigation |
| **Companion Computer** | Raspberry Pi 4B | High-level processing, ROS |
| **Depth Camera** | Intel RealSense D415 | Computer vision, SLAM |
| **Motors** | 2212 Brushless Motor (4x) | Propulsion system |
| **ESCs** | 20A ESC (4x) | Motor speed control |
| **Battery** | 11.2V 4200mAh Battery | Primary power source |
| **Radio System** | Transmitter & Receiver | Manual control and failsafe |
| **Power Converter** | DC-DC Buck Converter 6V-40V to 5V 3A | RPi power supply |

### Custom Components
| Component | Type | Manufacturing | Purpose |
|-----------|------|---------------|---------|
| **RPi Mounting Plate** | 3D Printed | Custom designed | Secure RPi4B integration |
| **Camera Mounting Plate** | 3D Printed | Custom designed | Depth camera positioning |

**Custom 3D Model for Mounting the RPi and Pixhawk**
<p align="center">
  <img src="assets/pixhawx_rpi4.png" alt="RPi Mounting Plate"><br>
  <b>RPi Mounting Plate</b>
</p>


**Custom 3D Model for Camera Mounting**
<p align="center">
  <img src="assets/Camera_holder_mountimg.png" alt="Camera Mounting Plate"><br>
  <b>Camera Mounting Plate</b>
</p>

## Assembly Process

TBD

## Power System

### Power Distribution
![Power System Layout](assets/Power_Layout.png)
*Power system wiring diagram showing connections between battery, converter, and components*

- **Main Battery**: 11.3V LiPo 3S/4S for motors and flight controller
- **RPi Power**: 5V regulator through buck converter main battery
- **Camera Power**: USB power from Raspberry Pi
- **Backup Systems**: Consider redundancy for critical components
- **PDB**: Power Distribution Board

## Wiring & Connections

### Communication Architecture
```
┌─────────────┐    MAVLink     ┌──────────────┐
│   Pixhawk   │ ◄────────────► │ Raspberry Pi │
│             │     UART       │     4B       │
└─────────────┘                └──────────────┘
       │                              │
       │ PWM                          │ USB 3.0
       ▼                              ▼
┌─────────────┐                ┌──────────────┐
│    Motors   │                │ RealSense    │
│    + ESCs   │                │   Camera     │
└─────────────┘                └──────────────┘
```

### Connections

![Port Connections](assets/Port_Conn.png)
*Detailed connection diagram showing pin assignments and wiring between components*

## Reference Materials

- [Pixhawk Documentation](https://docs.px4.io/)
- [F450 Assembly Guide](manufacturer-link)
- [RealSense Setup Guide](intel-realsense-docs)
- [ROS Hardware Interface](ros-hardware-docs)

## Related Pages

- **[3D Printing](3D-Printing)** - Custom mounting plate design and manufacturing
- **[Control Theory](Control-Theory)** - Mathematical modeling for this hardware setup
- **[ROS Integration](ROS-Integration)** - Software architecture for hardware communication

---

*This hardware setup provides a solid foundation for advanced autonomous flight capabilities, combining proven components with custom integration solutions.*