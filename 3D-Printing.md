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

### Raspberry Pi Mounting System (Two-Plate Design)

**Purpose**: Dual-plate system for mounting both Pixhawk and RPi4B in a stacked configuration

**Design Features**:
- Bottom plate: Mounts to F450 frame and holds Pixhawk
- Top plate: Connects via standoffs and holds RPi4B
- Both plates use identical design for simplicity (same RPi4B hole pattern)
- Corner cutouts to accommodate GPS pole without interference
- Compatible with RPi4B mounting holes (65mm x 56mm spacing)
- Uses M2 hardware throughout for standardization (matching RPi4B hole size)
- Double-sided tape mounting for vibration dampening
- Cable routing channels for clean wiring
- Open design for passive cooling and port access

**Design Philosophy**:
- Single plate design used for both levels to simplify manufacturing
- RPi4B hole pattern on both plates (even though bottom plate holds Pixhawk)
- Corner cutouts present on both plates for consistency, though only needed for bottom
- Standardization reduces complexity and printing errors

**Specifications**:
- Material: PLA
- Hardware: M2 screws and standoffs (standardized to match RPi4B requirements)
- Mounting: Double-sided tape for frame attachment and Pixhawk

### Camera Mounting Plate  

**Purpose**: Forward-facing mount for Intel RealSense D415

**Design Features**:
- Compatible with standard 1/4"-20 camera mount
- Forward-facing orientation for optimal field of view
- Secure attachment to drone frame
- Integrated cable management for USB connection

**Specifications**:
- Material: PLA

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
- Standard materials (PLA)

## Print Settings

**Recommended Settings**:
```
Material: PLA (all components)
Layer Height: 0.2mm
Infill: 20%
Print Speed: 60mm/s
Supports: Minimal (only where necessary)
```

## Installation Process

### RPi Mounting Plate
1. Attach bottom mounting plate to F450 frame using double-sided tape
2. Mount Pixhawk to the bottom plate using double-sided tape
3. Install M2 standoffs from the bottom mounting plate
4. Secure top mounting plate to the standoffs with M2 screws
5. Mount RPi4B to top plate using shorter M2 standoffs and screws
6. Route power and data cables through integrated channels
7. Secure loose cables with zip ties

### Camera Mounting Plate
1. Attach RealSense camera to mounting plate
2. Mount plate assembly to forward position on frame
3. Route USB cable to Raspberry Pi
4. Ensure adequate cable slack for vibrations

## Lessons Learned

**What Worked Well**:
- Double-sided tape mounting provides excellent vibration isolation
- M2 hardware standardization simplified procurement (only one size needed)
- Single plate design for both levels reduced design and printing time
- Corner cutouts successfully prevent GPS pole interference
- Two-plate stacked design efficiently uses vertical space
- Cable routing channels significantly improve cable management
- Minimal support structures kept post-processing simple

## Files Available

The custom 3D printed parts are available in the project repository:
```
hardware/cad_models/
├── pixhaw_top_mounting.STEP      # Mounting plate (3D printed, used for both levels)
└── camera_holder.STEP             # Camera mounting bracket (3D printed)
```
Note: The same mounting plate design (`pixhaw_top_mounting.STEP`) is 3D printed twice - once for the bottom plate and once for the top plate to maintain design simplicity.

## Skills Demonstrated

- **CAD Design**: Creating functional components from requirements
- **Design for Manufacturing**: Optimizing for 3D printing constraints  
- **System Integration**: Mechanical integration with existing hardware
## Related Documentation

- **[Hardware Setup](Hardware-Setup)** - Installation guide using these components
- **[Installation Guide](Installation-Guide)** - Assembly procedures and troubleshooting

---

*These custom components demonstrate practical mechanical design skills applied to real robotics integration challenges.*