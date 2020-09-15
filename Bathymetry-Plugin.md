* The plugin was developed by Micahel Jakuba at WHOI and implemented to the dave project by Woensug Choi.

## Video tutorial

[Video tutorial link (2 min 50 sec)](https://www.youtube.com/watch?v=jxifYkoMM3w)

[![Video tutorial link (2 min 50 sec)](https://img.youtube.com/vi/jxifYkoMM3w/0.jpg)](https://www.youtube.com/watch?v=jxifYkoMM3w)

## How-to
0. Close all running gazebo
```bash
pkill gzserver
```
1. Run gazebo with roslaunch command for bathy_dave launch file
```bash
roslaunch bathy_dave_plugin bathy_dave.launch
```
2. Run paused gazebo by clicking the play button at the bottom-left of the window
3. Wait until initial bathymetry is loaded based on the initial Rexrov spawned position
4. Zoom out to see the edge of the loaded bathymetry grid tile and the Rexrov
5. Give ocean current to move Rexrov toward the edge of the grid tile
6. Run this command on a new terminal window
```bash
rosservice call /hydrodynamics/set_current_velocity "velocity: 5.0 
horizontal_angle: 2.8 
vertical_angle: 0.0" 
```
The Rexrov will be drifted away due to input ocean current velocity pushing it to the edge of the loaded grid tile. When the Rexrov meet the edge, the new tile will be loaded considering the overlap region.

# Importing more bathymetry data 
- Advanced, approx. 2 hours at initial set-up, approx. 0.5 hours for conversions
The bathymetry data need to be converted to be imported using the plugin.
The converter to obtain bathymetry tiles from raw data downloaded from NOAA can be found at [Bathymetry converter](https://github.com/Field-Robotics-Lab/Bathymetry_Converter).
Follow [this tutorial](https://github.com/Field-Robotics-Lab/dave/wiki/Bathymetry-Data-Conversion-for-Bathymetry-Plugin).