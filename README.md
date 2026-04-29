# Autonomous Trajectory Tracking with Obstacle Avoidance

An implementation of an autonomous line-tracking and obstacle-avoidance system for the TurtleBot3 Waffle Pi platform using ROS 2 Humble.

## Overview

This project develops a robust control system for mobile robots to follow yellow lanes while dynamically bypassing obstacles. The system utilizes a hybrid approach combining **Artificial Potential Fields (APF)** for smooth lane tracking and a **Deterministic State Machine** for reliable obstacle evasion and recovery.

### Key Features
- **Real-time Vision Pipeline**: Adaptive thresholding and HSV masking for robust lane detection under varying light conditions.
- **Hybrid Control**: P-controller based steering with sinusoidal trajectory generation for smooth obstacle bypass.
- **On-board Edge Processing**: Optimized for Raspberry Pi 4 with NEON-accelerated OpenCV.
- **3-Zone Proximity System**: LiDAR-based spatial awareness for safe operation.

---

## System Architecture

The following diagram illustrates the component dependencies and information flow within the `waffle_pi_lane_tracking` package.

```mermaid
graph TD
    subgraph "Control Tier"
        LTC["LineTrackingController\n(Main Node)"]
    end

    subgraph "Vision Tier"
        DL["DetectLane\n(HSV + Thresholding)"]
        LF["LaneFilter\n(Noise Reduction)"]
        BEV["BirdsEyeView\n(Perspective Transform)"]
        CF["CurveFit\n(Polynomial Fitting)"]
    end

    subgraph "Actuation Tier"
        CR["ControlRobot\n(Velocity Publisher)"]
    end

    LTC --> DL
    LTC --> LF
    LTC --> CR
    DL --> BEV
    DL --> CF
    LF --> DL
```

---

## Installation & Setup

### Prerequisites
- **Hardware**: TurtleBot3 Waffle Pi (Raspberry Pi 4 Model B).
- **Software**: Ubuntu 22.04 LTS, ROS 2 Humble Hawksbill.

### Dependencies
```bash
sudo apt update
sudo apt install ros-humble-cv-bridge ros-humble-image-transport ros-humble-nav-msgs
pip3 install opencv-python numpy
```

### Build
```bash
cd ~/ros2_ws
colcon build --packages-select waffle_pi_lane_tracking
source install/setup.bash
```

---

## Usage

### 1. Launch Robot Bringup
On the TurtleBot3:
```bash
ros2 launch turtlebot3_bringup robot.launch.py
```

### 2. Launch Camera Node
```bash
ros2 run camera_ros camera_node --ros-args -p width:=640 -p height:=480
```

### 3. Start Autonomous Controller
```bash
ros2 launch waffle_pi_lane_tracking line_tracking.launch.py
```

---

## Team & Credits

- **Authors**: Aryan Mehra, Punit Poonia, Sahil, Aashish
- **Mentor**: Ashish Kothyari
- **Institution**: Department of Electrical Engineering, IIT Roorkee

## Project Report
The formal project report can be found here: [Report.pdf](Report.pdf)
