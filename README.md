# Advanced Robotics Project

This repository contains a complete advanced robotics project centered on a custom 4-DOF robotic arm. It combines ROS 2 simulation, MoveIt motion planning, Gazebo visualization, a micro-ROS bridge for ESP32-based control, project documentation, PCB files, and hardware images in one organized workspace.

## Project Overview

The project brings together several major parts:

- robot description and simulation using ROS 2 and Gazebo
- motion planning and visualization using MoveIt 2 and RViz
- a bridge node for converting ROS joint data into a format suitable for embedded control
- ESP32 firmware for real hardware communication through micro-ROS
- final documentation, PCB project files, and design images

## Main Components

- `src/my_robot_arm_pkg/`
  Core robot package with URDF files, meshes, Gazebo launch files, and robot configuration.

- `src/my_robot_arm_moveit/`
  MoveIt 2 package with planning configuration, launch files, controller settings, and RViz setup.

- `src/bridge_node.py`
  Bridge node that formats motion data for the microcontroller side.

- `esp/micro_ros_publisher.ino`
  ESP32 firmware used for servo control and micro-ROS communication.

- `uros_ws/`
  micro-ROS workspace support files.

## Added Project Assets

- Final report: `documentation/advanced-robotics-final-report.pdf`
- PCB project file: `electronics/pcb-project/final-advanced-robotics-pcb.eprj`
- Robot image: `assets/images/robot-arm-build-view.png`
- PCB bottom view: `assets/images/pcb-bottom-view.jpeg`
- PCB top view: `assets/images/pcb-top-view.jpeg`

## Repository Layout

- `documentation/`
  Final written documentation for the project.

- `electronics/pcb-project/`
  PCB design source files for the robotics electronics.

- `assets/images/`
  Photos and visual design references for the robotic arm and PCB.

- `esp/`
  Embedded firmware for the ESP32 controller.

- `src/`
  ROS 2 packages for robot simulation, planning, and control.

- `uros_ws/`
  micro-ROS workspace resources.

## Project Images

### Robotic Arm

![Robotic arm build view](assets/images/robot-arm-build-view.png)

### PCB Design

![PCB bottom view](assets/images/pcb-bottom-view.jpeg)

![PCB top view](assets/images/pcb-top-view.jpeg)

## Software Stack

- ROS 2
- Gazebo
- MoveIt 2
- RViz
- micro-ROS
- ESP32 firmware

## Quick Start

Typical project operation uses separate terminals for simulation, planning, the bridge node, and the micro-ROS agent.

### Terminal 1: Gazebo Simulation

```bash
ros2 launch my_robot_arm_pkg gazebo.launch.py
```

### Terminal 2: MoveIt 2

```bash
ros2 launch my_robot_arm_moveit demo.launch.py
```

### Terminal 3: Bridge Node

```bash
python3 src/bridge_node.py
```

### Terminal 4: micro-ROS Agent

```bash
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0
```

## Hardware Control

The ESP32 firmware file is located in:

```text
esp/micro_ros_publisher.ino
```

This firmware is intended to receive robot commands from the ROS 2 side and drive the physical joints and gripper through the ESP32.

## Documentation And Design Files

- [Final report](documentation/advanced-robotics-final-report.pdf)
- [PCB project](electronics/pcb-project/final-advanced-robotics-pcb.eprj)

## Notes

- This repository is organized as a full project record, covering software, embedded control, documentation, and hardware design together.
- The README has been rewritten to present the whole project cleanly rather than only the original teammate repository contents.
