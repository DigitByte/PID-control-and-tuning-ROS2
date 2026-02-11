# PID Control and Tuning Library (ROS2)

Control-focused repository for tuning actuator loops and validating ROS2 hardware interfaces. This project serves as the control calibration layer for the broader gearbox/actuator component library.

## Purpose

This repo is intended for reusable control development:
- PID tuning workflows for actuator motion loops.
- ROS2 hardware interface integration and validation.
- Launch/config patterns for repeatable tuning sessions.

## Repository Structure

```text
pid-control-and-tuning-ros2/
├── docs/
│   └── repository-map.md
├── mechanical/
├── electronics/
│   ├── firmware/
│   └── hardware/
└── software/
    └── ros2/
        └── ws_pid_tuning/
```

## Component Coverage

### ROS2 Workspace
- `software/ros2/ws_pid_tuning/src/myactuator_rmd_hardware/`: hardware interface package.
- `software/ros2/ws_pid_tuning/src/pid_tuning/`: tuning package, launch files, and controller config.
- `software/ros2/ws_pid_tuning/doc/`: tuning notes and experimental references.

## Typical Workflow

1. Bring up CAN and actuator hardware.
2. Build workspace in `software/ros2/ws_pid_tuning/`.
3. Launch tuning nodes and apply trajectory/reference inputs.
4. Iterate gains and record stable configurations for reuse.

## Role in Actuator Library

This repository provides the **control tuning and validation layer** used after mechanical/electrical bring-up.

## Note

A nested Git repository currently exists at `software/ros2/ws_pid_tuning/` and has been intentionally preserved.
