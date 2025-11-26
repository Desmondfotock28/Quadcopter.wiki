# NMPC Implementation & Algorithm Development

Detailed documentation of our Nonlinear Model Predictive Control implementation for autonomous quadcopter trajectory tracking.

<!--- NMPC algorithm overview flowchart showing the complete implementation pipeline---> 

## Implementation Overview

Our NMPC-based framework focuses on **trajectory tracking** and **autonomous flight capabilities**, incorporating feedback linearisation and active subspace optimization techniques to advance beyond standard shooting methods.

### Key Features
- **Feedback linearisation**: Different transformation approaches
- **Active Subspace Optimization**: Dimension reduction for improved efficiency
- **Real-time Performance**: Optimized for embedded deployment
- **Trajectory Tracking**: Complex 3D path following capabilities


## Algorithm  Variants

### 1. Nonlinear Model Predictive Control Multiple Shooting (MS-NMPC) <sup>[[1]](#references--resources)</sup>  

**Characteristics**:
- **Concept**: Solves an optimal control problem online over a finite horizon using the full nonlinear system dynamics
- **Variables**: State trajectory, control inputs, and possibly parameters or disturbances
- **Advantages**: Handles nonlinearities and constraints explicitly, provides high-performance control
- **Disadvantages**: Computationally expensive, requires efficient solvers and good initial guesses for real-time feasibility

**Key Implementation Details**:
- Employs direct multiple shooting for discretization of the nonlinear dynamics  
- Solves the resulting nonlinear program using Sequential Quadratic Programming (SQP) as implemented in acados  
- Leverages warm-starting of states, controls, and multipliers to accelerate convergence  
- Relies on efficient linear algebra routines for real-time feasibility on embedded hardware


### 2. Feedback linearise Model Predictive Control (FL-MPC)<sup>[[2]](#references--resources)</sup> 
 
**Characteristics**:
- **Integration approach**: Linearized input-output dynamics after feedback transformation
- **Variables**: Virtual control inputs corresponding to the linearized system
- **Advantages**: Simplifies nonlinear dynamics, improves numerical stability, often faster convergence
- **Disadvantages**: Requires accurate model and full state knowledge; limited by model mismatches

**Key Implementation Details**:
- Transforms the nonlinear system dynamics into an equivalent linear input–output model via feedback  
- Designs a virtual control law in the linearized space   
- Maps the virtual control inputs back to the original nonlinear inputs through the inverse transformation  

### 3. NMPC in Active Subspace (AS-NMPC)<sup>[[3]](#references--resources)</sup>

**Characteristics**:

- **Concept**: Identify and exploit low-dimensional structure in the input space to accelerate optimization
- **Variables**: Active inputs corresponding to the most influential directions
- **Advantages**: Reduced optimization complexity, focuses computation on the most critical control directions
- **Disadvantages**: Possible degradation in closed-loop performance due to neglected directions

**Key Implementation Details**:
- Performs sensitivity analysis or gradient-based decomposition to identify the most influential directions in the input space  
- Projects the high-dimensional control inputs onto a lower-dimensional active subspace for optimization  
- Solves the reduced-dimension optimal control problem, then maps the solution back to the full input space
- Requires periodic update of the inactive subspace (use the concept of warm-starting) for each MPC loop   


### Trajectory Generation

We implement several types of reference trajectories to evaluate the system's performance:

**1. Linear trajectories**:

The first simulation tests the system's response to step inputs in all four trajectory dimensions. The setpoints for Test #1 were:  
```math
\mathbf{x}_\text{ref} =
\left\{
\begin{array}{l}
x_c = 1\,\mathrm{m} \\
y_c = 1\,\mathrm{m} \\
z_c = 1\,\mathrm{m} \\
\psi_c = 60^\circ
\end{array}
\right.
```
**2. Circular Trajectories**: 
 
The system was also tested on trajectories that vary over time, such as a circular path. This trajectory is defined as:
```math
\mathbf{x}_\text{ref}^\text{circular} =
\left\{
\begin{array}{l}
x_c(t) = \sin\left(\frac{\pi t}{10}\right) \\
y_c(t) = \cos\left(\frac{\pi t}{10}\right) - 1.0 \\
z_c(t) = \sin\left(\frac{\pi t}{10}\right) + t 
\end{array}
\right.
```
**3. Circular Trajectories type 2**: 

The system is additionally tested on circular trajectories with a **time-varying yaw angle**. This allows evaluating the controller’s ability to track both position and orientation over time. The trajectory is defined as:

```math
\mathbf{x}_\text{ref}^\text{circular2} =
\begin{cases}
x_c(t) = 0.5 \, \sin\left(2 \pi \cdot 0.05 \, t - \frac{\pi}{2}\right) \\
y_c(t) = 0.5 \, \sin\left(2 \pi \cdot 0.05 \, t \right) \\
z_c(t) = 0.05 \, t \\
\psi_c(t) = 50 \, t
\end{cases}
```

### Cost Function Design

In this work, the design of the cost function is central to the performance of the NMPC controller. The cost function penalizes deviations from the reference trajectory and excessive control effort over the prediction horizon.

For a prediction horizon $\(t \in [t_0, t_f]\)$, the continuous-time cost function is defined as:
```math
J = \int_{t_0}^{t_f} \Big[ (\mathbf{x}(t) - \mathbf{x}_{\text{ref}}(t))^\top Q (\mathbf{x}(t) - \mathbf{x}_{\text{ref}}(t)) + (\mathbf{u}(t) - \mathbf{u}_{\text{ref}}(t))^\top R (\mathbf{u}(t) - \mathbf{u}_{\text{ref}}(t)) \Big] \, dt + (\mathbf{x}(t_f) - \mathbf{x}_{\text{ref}}(t_f))^\top S (\mathbf{x}(t_f) - \mathbf{x}_{\text{ref}}(t_f))

```
where:
- $x(t)$ is the system state vector
- $u(t)$ is the control input vector
- $x_{ref}(t)$ and $u_{ref}(t)$ are the reference state and input trajectories
- $Q$ and $R$ are weighting matrices for state and input tracking
- $S$ is the terminal state weight matrix at the end of the horizon

### Constraint Handling

**State Constraints**:
- No state constraints

**Control Constraints**:
- Motor voltage limits: Maximum and minimum voltage applied to each motor
```math
0.5 V ≤ u_i ≤ 11 V, i = 1, 2, 3, 4
```
### Problem Formulation

We consider the general **finite-horizon continuous-time optimal control problem (OCP)** underlying Model Predictive Control (MPC):
```math
\begin{aligned}
\min_{u(\cdot)} \quad & J(x(t), u(t)) \\[6pt]
\text{s.t.} \quad 
& \dot{x}(t) = f(x(t), u(t)) + d(t), \quad t \in [0, T] \\[6pt]
& u(t) \in \mathcal{U}, \quad t \in [0, T] \\[6pt]
& x(t) \in \mathcal{X}, \quad t \in [0, T] \\[6pt]
& d(t) \in \mathcal{D}, \quad t \in [0, T] \\[6pt]
& x(0) = x_0
\end{aligned}
```
- $f(\cdot)$ describes the system dynamics,
- $J(x(t), u(t))$ is the cost functional (tracking error + control effort),
- $\mathcal{U}$ and $\mathcal{X}$ denote admissible input and state sets,
- $d(t)$ additive disturbance to the system.

 ### Parameters for MPC Algorithm Variants

| MPC Variant                  | Control Horizon (N) | Sampling Time (Ts) | Weights (Q, R, S)                                                                                          
|------------------------------|---------------------|--------------------|------------------------------------------------------------------------------
| MS-NMPC                      | 10                  | 0.1 s             | Q = diag(40,40,50,5,5,5,2,2,2,1,1,1), R =0.1diag(1,1,1,1), S = 40I                                 
| FL-MPC                       | 10                  | 0.1 s             | Q = diag(10,2,2,2,10,2,2,2,10,2,2,2,10,10), R = diag(1,1,1,1), S = 10Q 
| AS-NMPC                      | 10                  | 0.1 s             | Q = diag(40,40,50,5,5,5,2,2,2,1,1,1), R =0.01diag(1,1,1,1), S = 40I                                    


## Performance Analysis (numerical validation, RMSE, errors, constraints)

*Note: Performance analysis is reported for a single representative trajectory (Trajectory #2). Usage is largely determined by the controller structure and horizon length, so results are expected to generalize across other trajectories. All computational performance results were obtained on a virtual machine running Ubuntu, configured with 4 vCPUs @ 2.1 GHz and 8 GB RAM. MS-NMPC and FL-NMPC results were obtained using the acados-generated C-code, while AS-NMPC results were obtained using a standalone custom C++ code with CasADi.*  

### Computational Performance with constant wind disturbance 

Where : 
         $d_{wx} = 0.12m/s^2$ ; $d_{wy} = -0.08m/s^2$; $d_{wz} = 0.05m/s^2$


| Scheme   | Solver | Avg. Solve Time | Iterations | Memory Usage |
|----------|--------|----------------|------------|--------------|
| MS-NMPC  | SQP    | 18.8ms            | 400        | ~5MB          |
| FL-MPC  |  SQP     | 0.48ms            | 400        | ~5MB          |
| AS-NMPC  | IPOPT   | ...            | ...        | ...          |


### Tracking Performance with constant wind disturbance 
  

#### MS-NMPC and FL-MPC Tracking Controllers  
  **1. The quadrotor tracking**: 
<p align="center">
  <img src="assets/trajectory_plot.svg" alt="Closed_loop trajectories" width="800"/><br>
  <b> Simulation No.1: MS-NMPC and FL-MPC closed-loop position trajectories with constant wind
disturbance in 3D space.</b>
</p>

 **2. Position tracking**: 
<p align="center">
  <img src="assets/xyz_subplots.svg" alt="Closed_loop trajectories" width="800"/><br>
  <b> Simulation No.1: MS-NMPC and FL-MPC closed-loop position trajectories with constant wind
disturbance.</b>
</p>

### Metrics:
 **1. RMSE**: 
```math
\text{RMSE} \;=\; \sqrt{\frac{1}{N} \sum_{i=1}^{N} 
\Big[ (x_i - x_i^{\text{ref}})^2 + (y_i - y_i^{\text{ref}})^2 + (z_i - z_i^{\text{ref}})^2 \Big]}
```
 **2. Normalized Maximum Deviation**: 
```math
\text{MaxError} \;=\; 
{\max\limits_{i} \sqrt{(x_i - x_i^{\text{ref}})^2 + (y_i - y_i^{\text{ref}})^2 + (z_i - z_i^{\text{ref}})^2}}    
```
| Scheme   | RMSE  | Max Error [m] | Mean Error [m] | Std. Error [m] |
|----------|-------|---------------|----------------|----------------|
| MS-NMPC  | 0.143 | 0.185         | 0.139          | 0.031          |
| FL-MPC   | 0.124 | 0.556         | 0.110          | 0.057          |
| AS-NMPC  | …     | …             | …              | …              |


### FL-MPC Tracking Controllers with Disturbance Observer (FL-MPC-DOB)
**1. The quadrotor tracking**:
<p align="center">
  <img src="assets/trajectory_plot_dob.svg" alt="Closed_loop trajectories" width="800"/><br>
  <b> Simulation No.2: FL-MPC-DOB closed-loop position trajectories with constant wind
disturbance in 3D space.</b>
</p> 

 **2. Position tracking**:
<p align="center">
  <img src="assets/xyz_subplots_dob.svg" alt="Closed_loop trajectories" width="800"/><br>
  <b> Simulation No.2: FL-MPC-DOB closed-loop position trajectories with constant wind
disturbance.</b>
</p>

### Summary

| Scheme   | RMSE  | Max Error [m] | Mean Error [m] | Std. Error [m] | Solver Time [ms] | Memory Usage [MB] |
|----------|-------|---------------|----------------|----------------|------------------|-------------------|
| FL-MPC  | 0.143 | 0.185         | 0.139          | 0.031          | 0.48             |  ~5                |
| FL-MPC-DOB   | 0.0878 | 0.556         | 0.0584        | 0.0655          | 0.18                | ~5                 |

### Optimal closed-loop control trajectories 

  **1. Optimal closed-loop virtual controls with FBL-MPC-DOB**: 
<p align="center">
  <img src="assets/virtual_controls_plot.svg" alt="Closed_loop trajectories" width="800"/><br>
  <b> Simulation No.3: FL-MPC-DOB closed-loop virtual control trajectories with constant wind
disturbance.</b>
</p>

**2. Optimal closed-loop controls with MS-NMPC**: 
<p align="center">
  <img src="assets/nmpc_controls_plot.svg" alt="Closed_loop trajectories" width="800"/><br>
  <b> Simulation No.3: MS-MNPC closed-loop control trajectories with constant wind
disturbance.</b>
</p>

### Inverse transformation of virtual control inputs to original voltage commands
This can be achieved by inverting the feedback linearization control law, $V = \alpha(X) + \beta(X)U$, to solve for the original control input $U$, where $\alpha$ and $\beta$ are vectors and matrices of appropriate dimensions. The obtained $U$ is then mapped to the actual actuator voltages using the mixing matrices. For a more detailed theoretical discussion, see the references on feedback linearization MPC (FL-MPC).

<p align="center">
  <img src="assets/combine_controls_plot.svg" alt="Closed_loop trajectories" width="800"/><br>
  <b> Simulation No.4: MS-MNPC and FL-MPC closed-loop control trajectories with constant wind
disturbance.</b>
</p>

## Testing and Validation of Designed Controllers

### Software-in-the-Loop (SIL) Validation with ROS2/Gazebo and PX4

![Status](https://img.shields.io/badge/Status-Experimental-orange)
[![ROS 2 Compatible](https://img.shields.io/badge/ROS%202-Humble-blue)](https://docs.ros.org/en/humble/index.html)
[![PX4 Compatible](https://img.shields.io/badge/PX4-Autopilot-pink)](https://github.com/PX4/PX4-Autopilot)
[![Solver: ACADOS](https://img.shields.io/badge/Solver-ACADOS-brightgreen)](https://github.com/acados/acados)

After validating the controllers in simulation through performance analysis, the next step is to assess their behavior in a more realistic environment using STL models within ROS and Gazebo.

This ROS2 package implements a nonlinear model predictive control (NMPC) pipeline for trajectory tracking of aerial vehicles running PX4 Autopilot. It uses ACADOS to define and solve the optimal control problem (OCP). The OCP is set up in Python and ACADOS generates C code for the solver, which is used in a ROS2 C++ node to compute optimal control inputs based on the drone’s current state and reference trajectory. The package uses the PX4 ROS2 Interface library developed by [Auterion](https://github.com/Auterion/px4-ros2-interface-lib), which simplifies communication with PX4 and eliminates the need to directly handle uORB topics. This abstraction allows for better integration with PX4’s failsafe checks

#### Simulation Environment

<p align="center">
  <img src="https://raw.githubusercontent.com/Desmondfotock28/Quadcopter/main/nmpc_px4_ros2_ws/src/media/nmpc_px4_ros2_clip.gif" 
       alt="Simulation GIF" width="800"/><br>
  <b>Simulation No.1: NMPC closed-loop trajectories with PX4 and ROS2.</b>
</p>

### Features

1. **System Dynamics and Solver Setup**  
   - Utility script to define system dynamics, constraints, and solver options for NMPC.  
   - Automatically generates C code for the solver using ACADOS.  

2. **Trajectory Generation**  
   - Utility script to generate common trajectories (e.g. helix). 

3. **Trajectory Tracking Node**  
   - ROS 2 node that utilizes the generated C solver to control the drone through direct actuator inputs through the PX4 ROS2 Interface Library.  

4. **Odometry Republisher Node**  
   - Converts PX4's odometry (provided as a uORB topic) to a standard ROS 2 odometry message for visualization in Rviz.  

5. **External State Estimation Integration**  
   - Node to subscribe to external state estimation topics (motion capture system, visual inertial odometry, lidar inertial odometry, etc)
   - Fuses external state estimation with PX4's state estimation using the navigation interface of the PX4 ROS 2 Interface Library.  

6. **Utility Library**  
   - Functions to convert between NED (North-East-Down) and ENU (East-North-Up) coordinate systems.  
   - Functions to transform between forward-right-down (FRD) and forward-left-up (FLU) body frames.
### Requirements
This package has been tested with ROS2 Humble on Ubuntu 22.04. Ensure your system meets the following requirements:
1. **ROS2 Humble:** [https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
2. **PX4 Autopilot Source:** [https://docs.px4.io/main/en/dev_setup/building_px4.html](https://docs.px4.io/main/en/dev_setup/building_px4.html)
3. **ROS2 PX4 Setup:** [https://docs.px4.io/main/en/ros2/user_guide.html](https://docs.px4.io/main/en/ros2/user_guide.html)
4. **ACADOS:** (*Note:* Installation instructions for ACADOS can be found [here](https://docs.acados.org/installation/).)
5. **QGroundControl Daily Build:** [https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/getting_started/index.html](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/getting_started/index.html)

### Install
To install this package you can follow  approache:

It is assumed that ACADOS is already installed. If not, refer to the link above for installation instructions.

1. Clone the repositories if you haven't done so yet 
```bash
git clone https://github.com/Desmondfotock28/Quadcopter.git
```
2. Goto the acados python script in:
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws/src/nmpc_px4_ros2/scripts
```
3. (Optional) Define system dynamics, constraints, solver options and generate C code.
> [!NOTE]
> This step is optional since the model/solver are already defined for a standard F450 frame drone. This step needs to be one if you change the system parameters or you want to use a different model or different solver options.
> Please makesure you go to the cmake list in Quadcopter/nmpc_px4_ros2_ws/src/nmpc_px4_ros2 and modify the path that point to the acados lib folder and acados Include directories. 
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws/src/nmpc_px4_ros2/scripts
python3 nmpc_flight_mode.py
```
4. Build ROS2 packages
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws
colcon build
```
5. Open a new terminal and launch the PX4 simulation with the custom F450 drone model. 
```bash
cd ~/Quadcopter/model
cp -r quad_f450_camera quad_f450_camera_base ~/PX4-Autopilot/Tools/simulation/gz/models/
cd ~/Quadcopter/model/airframes 
cp 22000_gz_quad_f450_camera 22000_gz_quad_f450_camera.post  ~/PX4-Autopilot/ROMFS/px4fmu_common/init.d-posix/airframes/
cd ~/PX4-Autopilot
make px4_sitl gz_quad_f450_camera 
```
6. On a different terminal
```bash
MicroXRCEAgent udp4 -p 8888
```
7. Launch NMPC Flight Mode
```bash
cd ~/Quadcopter/nmpc_px4_ros2_ws
source install/setup.bash
ros2 launch nmpc_px4_ros2_bringup bringup.launch.py
```
8.  Open QGroundControl Daily Build - Arm the drone, takeoff, select **NMPC Flight Mode** from the list of available flight modes


## Implementation Challenges & Solutions

### 1. Real-time Performance


### 2. Numerical Stability

### 3. Parameter Tuning
**Challenge**: Balancing tracking performance vs. control effort
**Solution**: Systematic weight tuning, performance metrics, sensitivity analysis

<!--- Before/after tuning comparison plots --->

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
- **Multiple Shooting Methods**: Bock & Plitt (1984).
- **Feedback Linearisation**: Cai, Z., Zhang, S., & Jing, X. (2021). Model Predictive Controller for Quadcopter: Trajectory Tracking Based on Feedback Linearization.
- **Active Subspace Methods**: Pan, G., & Faulwasser, T. (2023). NMPC in Active Subspaces: Dimensionality Reduction with Recursive Feasibility Guarantees.
- **Master Thesis**: Fomelack, D. F. (2024). Dimensionality Reduction in Reinforcement Learning. [See Master Thesis](https://github.com/Desmondfotock28/Quadcopter/blob/main/documents/DesmondFotock_master_thesis.pdf)

## Contact

 **Fotock Desmond**: [fotockd@yahoo.co.uk](mailto:fotockd@yahoo.co.uk)

If you encounter any difficulties, feel free to reach out through the Issues section. If you find any bugs or have suggestions for improvements, don’t hesitate to open a pull request.


*This NMPC implementation showcases advanced control techniques with focus on real-time performance and practical deployment, demonstrating both theoretical understanding and engineering implementation skills.*