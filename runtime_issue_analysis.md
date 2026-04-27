# Runtime Issue Analysis

## Observed Behavior

When launching full stack:

PX4 + AirSim + SpecGuard

AirSim crashed with Unreal Engine Vulkan renderer fault:

Segmentation fault
VulkanCommandBuffer.cpp

Then PX4 lost simulator connection:

poll timeout

Then DroneKit timed out:

No heartbeat

## Root Cause

The Linux AirSim binary is unstable under WSL graphics/runtime environment.

## Resolution Attempts

- Increased RAM to 16 GB
- Increased swap to 16 GB
- Changed MAVLink ports
- Patched SpecGuard launch logic
- Tested Windows AirSim approach

## Final Conclusion

System integration works successfully, but simulator runtime stability depends on host graphics environment.
