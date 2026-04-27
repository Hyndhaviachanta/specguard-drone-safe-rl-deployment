# Setup Notes

## Python Environment

Created virtual environment:

python3 -m venv .venv

Installed packages:

pip install stable-baselines3
pip install sb3-contrib
pip install dronekit
pip install pymavlink
pip install pyproj
pip install gym
pip install torch
pip install numpy

## PX4 Build

PX4 built successfully using:

make px4_sitl_default

## AirSim Configuration

Configured settings.json for PX4 connection:

TcpPort = 4560
ControlPortRemote = 14550

## SpecGuard Modifications

1. Updated vehicle_connection_string
2. Disabled duplicate PX4/AirSim auto-launch
3. Updated simulator path
4. Updated PX4 path
