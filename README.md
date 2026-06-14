# Gilbut - Autonomous Driving Module

This repository contains the autonomous driving subsystem for **Gilbut**, an AI-powered outdoor guide robot. The system is built on **ROS 1 (Noetic)** and deployed on the **AgileX Ranger Mini 3.0** UGV platform. It is highly optimized to navigate complex university campus environments safely, stably, and continuously without relying on GPS.

---

## 🚀 Key Features

- **High-Precision 3D Mapping**: Utilizes `FAST-LIO-SAM` to generate dense 3D Point Cloud Maps (PCD) of complex outdoor campus structures.
- **Robust NDT Localization**: Employs `HDL-Localization` for real-time 3D NDT map matching, ensuring centimeter-level positioning accuracy even in severe GPS-denied areas (e.g., building tunnels and urban canyons).
- **Smooth Global Planning**: Implements a **Gradient Descent-based global path smoothing** mechanism to eliminate jerky grid-based trajectories, completely avoiding sudden vehicle stoppages during tracking.
- **Kinematics-Aware Local Planning**: Features the `TEB (Timed Elastic Band) Local Planner` customized for the 4-wheel independent steering (4WIS) architecture, enabling efficient **in-place rotation (zero turning radius)** in narrow corridors.
- **Safety-Optimized Costmap**: Fine-tuned cost functions with precise inflation layers to maintain a strict safety buffer from moving pedestrians and obstacles (50cm minimum obstacle distance, 80cm warning zone).

---

## 🛠 Hardware Platform & Sensors

- **UGV Base**: AgileX Ranger Mini 3.0 (4WIS, Dimensions: 720mm × 500mm × 345mm)
- **Main Sensor**: Livox Avia 3D LiDAR (Built-in high-performance IMU)
- **Actuation**: Custom-mapped CAN Bus communication interface for zero-latency motor command delivery.

---

## 📐 Software Architecture & Pipeline

The autonomous driving pipeline follows the standard **Perception → Localization → Planning → Control** framework, integrated via ROS topics:

1. **Perception & Mapping**:
   - Raw LiDAR scans and IMU odometry are mapped into a `.pcd` file using `FAST-LIO-SAM`.
   - The 3D PCD map is converted into a 2D Occupancy Grid Map (`.yaml`/`.pgm`) using the `pcd2pgm` tool for navigation processing.
   - Fine-grained noise filtering and structural refinement are post-processed via `GIMP`.

2. **Localization**:
   - `HDL-Localization` performs real-time NDT matching between real-time Livox LiDAR point clouds and the pre-built global PCD map, publishing high-rate `/odom` data and managing Map-to-Odom TF transformations.

3. **Planning (Navigation)**:
   - **Global Planner**: Generates a continuous, smooth trajectory across the campus using numerical gradient optimization.
   - **Local Planner**: `TEB Local Planner` resolves time-optimal velocities (`/cmd_vel`) while dynamically avoiding sudden obstacles and keeping smooth trajectories.

4. **Control**:
   - The upper-level `/cmd_vel` velocity and steering commands are serialized into raw **CAN Bus packets** via the vendor-provided ROS CAN node to actuate the drive motors directly.

---

## 📦 Prerequisites & Dependencies

Ensure you have a working installation of **ROS Noetic** on Ubuntu 20.04 LTS.

### Core ROS Packages
```bash
sudo apt-get update
sudo apt-get install -y ros-noetic-navigation \
                       ros-noetic-teb-local-planner \
                       ros-noetic-rosbridge-suite \
                       ros-noetic-rviz

Required External Dependencies
Clone, install, and compile the following repositories in your catkin workspace:

FAST-LIO-SAM

HDL-Localization

pcd2pgm

🔧 Installation & Setup
Clone the repository into your workspace:
```bash
cd ~/catkin_ws/src
git clone https://github.com/PlatinaAce/Gilbut_AutonomousDriving.git
```

Build the workspace:
```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

🏃 How to Run
Launch 3D NDT Localization & Map Server:
```bash
roslaunch gilbut_navigation hdl_localization.launch
```

Launch Navigation Stack (Global/Local Planners & Costmaps):
```bash
roslaunch gilbut_navigation move_base.launch
```

Bring up the Robot Hardware & CAN Interface:
```bash
roslaunch gilbut_bringup robot_base.launch
```

(Optional) Launch Rosbridge WebSocket Server for Backend Middleware Integration:
```bash
roslaunch rosbridge_server rosbridge_websocket.launch port:=9090
```

🎛 Key Parameter Optimizations (teb_local_planner_params.yaml)
To adapt to the Ranger Mini 3.0's unique 4WIS kinematics and campus pedestrian safety regulations, the following parameters are highly tuned:
```yaml
# Robot Kinematics
min_turning_radius: 0.0          # Critical: Enables zero-radius in-place rotation
cmd_angle_instead_rotvel: false
wheelbase: 0.494                 # Ranger Mini 3.0 Wheelbase specification

# Obstacle Avoidance & Safety Profiles
min_obstacle_dist: 0.50          # Strict minimum obstacle clearance (50cm)
inflation_radius: 0.80           # Safety warning boundary inflation (80cm)
cost_scaling_factor: 3.0         # Gradient decay parameter for obstacle costmap
```
