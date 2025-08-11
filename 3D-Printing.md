# 3D Printed Components

Custom 3D printed mounting solutions for integrating Raspberry Pi and depth camera with the F450 drone frame.


**Custom 3D Model for Camera Mounting**
<p align="center">
  <img src="assets/Camera_holder_mountimg.png" alt="Camera Mounting Plate"><br>
  <b>Camera Mounting Plate</b>
</p>


**Custom 3D Model for Mounting the RPi and Pixhawk**
<p align="center">
  <img src="assets/pixhawx_rpi4.png" alt="RPi Mounting Plate"><br>
  <b>RPi Mounting Plate</b>
</p>

## Overview

To cleanly integrate the Raspberry Pi 4B and Intel RealSense camera with the F450 frame, we designed and 3D printed custom mounting plates. These components provide secure attachment points while maintaining access to all ports and connections.

## Component Design

### Raspberry Pi Mounting Plate

**Purpose**: Secure mounting of RPi4B to F450 frame

**Design Features**:
- Compatible with RPi4B mounting holes (65mm x 56mm spacing)
- Mounts directly to F450 frame rails using M3 screws
- Cable routing channels for clean wiring
- Open design for passive cooling and port access

**Specifications**:
- Material: PLA

### Camera Mounting Plate  

**Purpose**: Forward-facing mount for Intel RealSense D415

**Design Features**:
- Compatible with standard 1/4"-20 camera mount
- Forward-facing orientation for optimal field of view
- Secure attachment to drone frame
- Integrated cable management for USB connection

**Specifications**:
- Material: PETG (better vibration resistance)

## Design Considerations

### Functional Requirements
- Secure mounting under flight vibrations
- Easy access to all electronic connections
- Minimal weight addition to drone
- Professional appearance

### Manufacturing Constraints
- Designed for standard FDM 3D printing
- Minimal support structures required
- Print orientation optimized for strength
- Standard materials (PLA/PETG)

## Print Settings

**Recommended Settings**:
```
Material: PLA (RPi mount), PETG (camera mount)
Layer Height: 0.2mm
Infill: 20%
Print Speed: 60mm/s
Supports: Minimal (only where necessary)
```

## Installation Process

### RPi Mounting Plate
1. Secure mounting plate to F450 frame using M3 screws
2. Install RPi4B on plate using standoffs and M3 screws
3. Route power and data cables through integrated channels
4. Secure loose cables with zip ties

### Camera Mounting Plate
1. Attach RealSense camera to mounting plate
2. Mount plate assembly to forward position on frame
3. Route USB cable to Raspberry Pi
4. Ensure adequate cable slack for vibrations

## Lessons Learned

**What Worked Well**:
- Direct frame mounting provides solid attachment
- Cable routing channels significantly improve cable management
- PETG material choice good for vibration-prone camera mount
- Minimal support structures kept post-processing simple

**Design Improvements**:
- Could add more cable strain relief points
- Slightly larger clearances would ease assembly
- Consider integrated vibration damping for camera

## Files Available

The STL files and design sources are available in the project repository:
```
hardware/3d_models/
├── rpi4b_mounting_plate.stl      # Ready-to-print STL
├── camera_mounting_plate.stl     # Ready-to-print STL
└── print_settings.txt           # Recommended settings
```

## Skills Demonstrated

- **CAD Design**: Creating functional components from requirements
- **Design for Manufacturing**: Optimizing for 3D printing constraints  
- **System Integration**: Mechanical integration with existing hardware
- **Iterative Design**: Testing and refining designs based on real-world use

## Related Documentation

- **[Hardware Setup](Hardware-Setup)** - Installation guide using these components
- **[Installation Guide](Installation-Guide)** - Assembly procedures and troubleshooting

---

*These custom components demonstrate practical mechanical design skills applied to real robotics integration challenges.*