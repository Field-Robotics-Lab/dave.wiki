# Overview
This tutorial will launch a basic tank environment with a 3D lidar sensor mounted to a pedestal and a hovering cylindrical target. 
* The sensor uses the GPURaySensor, configured to emulate the properties of [3D at Depth's SL3](https://www.3datdepth.com/product/subsea-lidar-sl3) underwater lidar.
* The sensor itself covers a fixed field of view but it attached to a stand that can pan and tilt.

# Prerequisites
This tutorial assumes you have previously [installed the DAVE repositories](roslaunch nps_uw_sensors_gazebo uw_lidar_standalone.launch).

# Launch and run the simulation
* To launch the environment, run:
```
roslaunch nps_uw_sensors_gazebo uw_lidar_standalone.launch
```
* If all goes well Gazebo should launch into a simulation environment that looks like this:

[[images/uw_lidar_launch.png |Standalone lidar launch, paused.]]

* Note that by default, the simulation is paused and no lidar rays are displayed.
* Click the play icon to unpause.
* The lidar rays will display and the sensor will pan to face the target cylinder.
* The end result will look like this:

[[images/uw_lidar_unpause.png |Standalone lidar launch, unpaused.]]

# Properties
* The lidar sensor covers a 30&deg; $\times$ 30&deg; sector.
* It uses 145 simulated rays in each horizontal and vertical axis.
* The resolution is set to 0.1 to produce 10 data points per ray, resulting in a point cloud of $1450 \times 1450$ points.

# Controlling pan and tilt

### rviz

## Visual Model

