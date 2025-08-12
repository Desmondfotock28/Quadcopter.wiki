# NMPC Implementation & Algorithm Development

Detailed documentation of our Nonlinear Model Predictive Control implementation for autonomous quadcopter trajectory tracking.

*[PLACEHOLDER: NMPC algorithm overview flowchart showing the complete implementation pipeline]*

## Implementation Overview

Our NMPC implementation focuses on **trajectory tracking** and **autonomous flight capabilities** using multiple shooting methods and active subspace optimization techniques. The implementation demonstrates progression from basic single shooting to advanced optimization strategies.

### Key Features
- **Single & Multiple Shooting Methods**: Different discretization approaches
- **Active Subspace Optimization**: Dimension reduction for improved efficiency
- **Real-time Performance**: Optimized for embedded deployment
- **Trajectory Tracking**: Complex 3D path following capabilities

## Code Structure

```
src/control/nmpc/
├── single_shooting_nmpc.py              # Basic single shooting implementation
├── multiple_shooting_nmpc.py            # Advanced multiple shooting approach
└── active_subspace/
    ├── single_shooting_active_subspace.py    # Active subspace + single shooting
    └── multiple_shooting_active_subspace.py  # Active subspace + multiple shooting
```

## Algorithm Variants

### 1. Single Shooting NMPC
**File**: `single_shooting_nmpc.py`

*[PLACEHOLDER: Single shooting diagram showing state propagation]*

**Characteristics**:
- **Integration approach**: Forward simulation from initial state
- **Variables**: Control inputs only (reduced dimension)
- **Advantages**: Lower computational complexity, fewer variables
- **Disadvantages**: Potential numerical issues with unstable dynamics

**Key Implementation Details**:


### 2. Multiple Shooting NMPC  
**File**: `multiple_shooting_nmpc.py`

*[PLACEHOLDER: Multiple shooting diagram showing parallel state nodes]*

**Characteristics**:
- **Variables**: Both states and controls at each time step
- **Constraints**: Continuity constraints between shooting intervals
- **Advantages**: Better numerical conditioning, parallelizable
- **Disadvantages**: Higher computational cost, more variables

**Key Implementation Features**:


### 3. Active Subspace Methods
**Files**: `active_subspace/single_shooting_active_subspace.py`, `active_subspace/multiple_shooting_active_subspace.py`

*[PLACEHOLDER: Active subspace visualization showing dimension reduction]*

**Concept**: Identify and exploit low-dimensional structure in the parameter space to improve optimization efficiency.

**Benefits**:
- **Reduced complexity**: Focus on most influential control directions
- **Computational efficiency**: Fewer optimization variables

**Implementation Approach**:


## Implementation Details

### Trajectory Generation
*[PLACEHOLDER: Sample trajectory plots showing 3D paths]*

We implement several reference trajectory types for testing:


### Cost Function Design
*[PLACEHOLDER: Cost function component breakdown visualization]*

Our cost function balances multiple objectives:


### Constraint Handling
*[PLACEHOLDER: Constraint visualization showing feasible regions]*

**State Constraints**:
- Position bounds: Flight envelope limitations
- Velocity limits: Safety and actuator constraints  
- Attitude limits: Prevent aggressive maneuvers

**Control Constraints**:
- Thrust limits: Motor saturation bounds
- Rate limits: Actuator bandwidth limitations

```python
def setup_constraints():
    # State bounds
    x_min = [-5, -5, 0, -3, -3, -3, -π/4, -π/4, -π, -2, -2, -2]
    x_max = [5, 5, 10, 3, 3, 3, π/4, π/4, π, 2, 2, 2]
    
    # Control bounds (motor thrusts)
    u_min = [0.1, 0.1, 0.1, 0.1]  # Minimum thrust
    u_max = [2.0, 2.0, 2.0, 2.0]  # Maximum thrust
    
    return x_min, x_max, u_min, u_max
```

## Performance Analysis

### Computational Performance
*[PLACEHOLDER: Performance comparison charts - solve times, iterations, memory usage]*



### Tracking Performance
*[PLACEHOLDER: Trajectory tracking results showing reference vs actual paths]*

**Metrics**:


### Optimization Convergence
*[PLACEHOLDER: Convergence plots showing cost function evolution]*


## Testing & Validation

### Simulation Environment
*[PLACEHOLDER: Simulation setup screenshots]*

**Test Scenarios**:
1. **Circular trajectory tracking**: Constant radius, varying altitude
2. **Aggressive maneuvers**: Step inputs, rapid direction changes  
3. **Disturbance rejection**: Wind gusts, parameter uncertainties
4. **Computational stress tests**: Real-time performance validation

### Validation Methodology

## Implementation Challenges & Solutions

### 1. Real-time Performance


### 2. Numerical Stability

### 3. Parameter Tuning
**Challenge**: Balancing tracking performance vs. control effort
**Solution**: Systematic weight tuning, performance metrics, sensitivity analysis

*[PLACEHOLDER: Before/after tuning comparison plots]*

## Future Improvements

### Planned Enhancements
- [ ] **Adaptive horizon**: Dynamic prediction horizon based on flight conditions
- [ ] **Robust NMPC**: Handling model uncertainties and disturbances
- [ ] **Warm starting**: Improved initialization for better convergence
- [ ] **GPU acceleration**: Parallel optimization for faster solve times

### Integration Roadmap
- [ ] **ROS integration**: Real-time communication with flight controller
- [ ] **Hardware deployment**: Embedded implementation on Raspberry Pi
- [ ] **Sensor fusion**: Integration with IMU, GPS, vision sensors
- [ ] **Safety constraints**: Emergency constraints and fail-safe behaviors

## Related Documentation

- **[Control Theory](Control-Theory)** - Mathematical foundations and modeling
- **[Hardware Setup](Hardware-Setup)** - Physical system parameters
- **[Testing Results](Testing-Results)** - Experimental validation data
- **[ROS Integration](ROS-Integration)** - System integration architecture

## References & Resources

- **Acados Documentation**: [Fast and embedded solvers for NMPC](https://docs.acados.org/)
- **CasADi Framework**: [Symbolic computation for optimization](https://casadi.org/)
- **Multiple Shooting Methods**: Bock & Plitt (1984)
- **Active Subspace Methods**: Constantine et al. (2014)

---

*This NMPC implementation showcases advanced control techniques with focus on real-time performance and practical deployment, demonstrating both theoretical understanding and engineering implementation skills.*