# SpecGuard Drone Safe Reinforcement Learning Deployment

## Project Overview

This project focuses on deploying and running the SpecGuard framework, a reinforcement-learning-based safety control system for autonomous drones.

The system combines:

- PX4 Autopilot
- AirSim Simulator
- Python Reinforcement Learning Agent
- Safety Constraint Layer

## Technologies Used

- Python
- PX4 SITL
- AirSim
- Stable-Baselines3
- DroneKit
- MAVLink
- WSL Ubuntu

## Successfully Completed

- PX4 built successfully
- AirSim configured and launched
- PX4 connected to simulator on TCP port 4560
- MAVLink communication configured
- Python dependencies installed
- SpecGuard runtime initialized

## Known Runtime Limitation

During full execution, the AirSim Linux binary experienced Unreal Engine Vulkan runtime instability under WSL, which caused simulator shutdown and PX4 timeout.

## How to Run

Build PX4:
make px4_sitl_default

Run PX4:
PX4_SYS_AUTOSTART=10016 ./build/px4_sitl_default/bin/px4

Run SpecGuard:
python ppo_drone.py -c configs/NH/nh_gps.yaml

## Final Result

System integration was successful. Full RL execution was partially limited by simulator environment instability.
