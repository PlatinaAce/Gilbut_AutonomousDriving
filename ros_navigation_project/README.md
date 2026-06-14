# Gilbut (길벗) - Autonomous Driving & Navigation Stack

This repository implements the complete autonomous driving and navigation stack for **Gilbut**, an AI-powered outdoor guide robot. Developed for **ROS Noetic (Ubuntu 20.04 LTS)** and deployed on the **AgileX Ranger Mini 3.0** UGV platform, this system achieves robust, continuous, centimeter-level localization and planning in complex campus environments without relying on GPS.

---

## 🚀 Key Technical Features

- **3D High-Precision Mapping**: Generates dense 3D Point Cloud Maps using `FAST-LIO-SAM` and converts them into optimized 2D Occupancy Grid Maps via `pcd2pgm` and `GIMP` filtering.
- **GPS-Denied Localization**: Utilizes `HDL-Localization` for real-time 3D NDT (Normal Distributions Transform) map matching, ensuring zero-drift positioning near building tunnels and urban canyons.
- **Continuous Global Planning**: Replaces standard grid-based paths with a **Gradient Descent-based optimization mechanism** to ensure smooth, non-jerky global trajectories.
- **Kinematics-Aware Local Planning**: Implements the `TEB (Timed Elastic Band) Local Planner` optimized for the 4-wheel independent steering (4WIS) geometry, enabling **in-place rotation (zero turning radius)** in narrow corridors.
- **Full-Stack Middleware Integration**: Integrates with a Spring Boot backend and LLM (Gemini) orchestration layer via the `rosbridge_suite` WebSocket protocol.

---
## 📂 Project Structure

- **Gilbut_AutonomousDriving**
  - **src/**
    - **gilbut_navigation/**
      - `CMakeLists.txt`
      - `package.xml`
      - **launch/**
        - `move_base.launch` — *Global/Local Planners & Costmaps*
        - `hdl_localization.launch` — *3D NDT Localization Node*
      - **config/**
        - `costmap_common_params.yaml`
        - `global_costmap_params.yaml`
        - `local_costmap_params.yaml`
        - `teb_local_planner_params.yaml`
        - `move_base_params.yaml`
    - **gilbut_bringup/**
      - `CMakeLists.txt`
      - `package.xml`
      - **launch/**
        - `robot_base.launch` — *AgileX Hardware & CAN Driver Interface*
  - `README.md`
  - `setup.bash`

---

## 🛠 Setup Instructions

### 1. Install Dependencies
Ensure you have ROS Noetic installed. Run the following command to install the required navigation and middleware packages:

```bash
sudo apt-get update
sudo apt-get install -y ros-noetic-navigation \
                       ros-noetic-teb-local-planner \
                       ros-noetic-rosbridge-suite \
                       ros-noetic-rviz
```

2. Workspace Setup
Clone this repository into your catkin workspace and build it:
```bash
cd ~/catkin_ws/src
git clone <repository-url>
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

## 🏃 Launch Guidelines
To bring up the entire autonomous guide robot ecosystem, launch the nodes in the following order:

Hardware Base Configuration: Starts the low-level CAN communication with Ranger Mini 3.0.
```bash
roslaunch gilbut_bringup robot_base.launch
```

3D NDT Localization: Loads the PCD global map and initiates real-time LiDAR matching.
```bash
roslaunch gilbut_navigation hdl_localization.launch
```

Navigation Stack: Activates the Gradient Descent global path smoothing and TEB local planner.
```bash
roslaunch gilbut_navigation move_base.launch
```

Backend Bridge (Optional): Opens the WebSocket server (Port: 9090) to listen to Spring Boot commands.
```bash
roslaunch rosbridge_server rosbridge_websocket.launch port:=9090
```

## 🔧 Core Navigation Hyperparameters (teb_local_planner_params.yaml)
The local planner cost functions have been heavily tuned to satisfy both campus pedestrian safety and the vehicle's unique steering capabilities:

```yaml
# Kinematic Constraints (4WIS Profile)
min_turning_radius: 0.0          # Critical: Mandates in-place rotation for zero-radius turns
cmd_angle_instead_rotvel: false
wheelbase: 0.494                 # Ranger Mini 3.0 physical specification

# Obstacle Avoidance & Safety Constraints
min_obstacle_dist: 0.50          # Strict minimum clearing distance to any obstacle (50cm)
inflation_radius: 0.80           # Pedestrian safety buffer inflation layer (80cm)
cost_scaling_factor: 3.0         # Decay rate for costmap cell gradients
```

## 👥 Contributors & Collaboration
Developed by 졸업작품 1분반 8조 (Team Gilbut).
Integrated alongside Whisper speech recognition, Spring Boot microservices, and the Gemini LLM intent analysis architecture.

## 📄 License
This project is licensed under the MIT License.
