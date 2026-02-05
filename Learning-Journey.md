# Learning Journey & Skills Development

Skills developed through hands-on work on the autonomous drone project.

## Technical Skills Acquired

### Control Systems Engineering

**Mathematical Modeling**:
- Quadcopter dynamics derivation (12-state nonlinear model)
- State-space representation with Euler angles and quaternions
- NMPC optimal control problem formulation

**Algorithm Implementation**:
- Single and multiple shooting NMPC methods
- Feedback linearization for simplified MPC design
- Disturbance observer for wind rejection
- Active subspace optimization for dimensionality reduction
- Python development with CasADi and Acados

**Real-Time Optimization**:
- Migrated from CasADi (~50ms) to Acados C code generation (<1ms)
- Solver tuning for real-time feasibility
- Warm-starting strategies for faster convergence

### Robotics Software Development

**ROS2 Development**:
- C++ node development for real-time control
- Custom message interfaces and launch files
- Integration with PX4 via px4-ros2-interface-lib
- Communication patterns (pub/sub, services)

**PX4 Integration**:
- Custom flight mode implementation
- uORB topic handling
- SITL simulation setup and validation
- Coordinate frame transformations (NED/ENU, FRD/FLU)

**Build Systems**:
- CMake configuration for Acados integration
- colcon workspace management
- Cross-compilation considerations for RPi deployment

### Hardware Integration

**Flight Controller Setup**:
- Pixhawk configuration and parameter tuning
- Sensor calibration (IMU, magnetometer, barometer)
- MAVLink communication via MAVROS2

**System Integration**:
- Hardware assembly and wiring
- Power distribution design
- Component mounting and cable management
- Motor testing and validation sequences

### Mechanical Design & Manufacturing

**CAD Design**:
- Fusion 360 modeling for functional components
- Design for 3D printability
- Iterative prototyping (design → print → test → revise)

**3D Printing**:
- Material selection (PLA/PETG)
- Print parameter optimization
- Custom mounting plates for Pixhawk + RPi4B + camera

## Challenges Overcome

**Real-Time Performance**: CasADi prototype too slow for control loop → migrated to Acados with C code generation

**PX4 Custom Flight Mode**: Needed direct actuator control while maintaining safety features → used px4-ros2-interface-lib

**Coordinate Frames**: Mismatch between NED (PX4) and ENU (ROS) causing incorrect control → created utility library with explicit transformations

**Hardware Mounting**: Off-the-shelf mounts didn't fit configuration → designed custom 3D-printed plates

## Development Approach

**Simulation-First**: Validate algorithms in SITL before hardware testing

**Incremental Complexity**: Start simple, add features one at a time

**Documentation**: Write it down while it's fresh - future debugging depends on it

## Skills Summary

**Control Systems**: Mathematical modeling, NMPC implementation, real-time optimization

**Robotics Software**: ROS2, C++, PX4 integration, build systems

**Hardware**: Flight controller setup, system integration, wiring

**Mechanical**: CAD design, 3D printing, iterative prototyping

## Related Documentation

- **[Control Theory](Control-Theory)** - Mathematical foundations developed
- **[NMPC Implementation](NMPC-Implementation)** - Algorithm details and performance
- **[Hardware Setup](Hardware-Setup)** - System integration work
- **[ROS Integration](ROS-Integration)** - Software architecture
- **[3D Printing](3D-Printing)** - Mechanical design process

---

*Skills developed through practical implementation across multiple engineering disciplines.*
