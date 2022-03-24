# Static examples to illustrate visual models

## Underwater gliders

The following launch file starts the ocean world and adds each of the three gliders: Slocum, hybrid and wave.

```
roslaunch dave_demo_launch dave_gliders_visual_demo.launch paused:=true
```

Alternatively, use this launch file which has the same functionality, but spawns the gliders closer together for ease of GUI navigation:

```
roslaunch dave_robot_launch glider_collection.launch paused:=true
```


To see each glider, expand the `Models` on the left side panel of the Gazebo window and right click the glider name and click `Move To`

![image](https://user-images.githubusercontent.com/7955120/139202251-cf9d9000-3b84-4502-bd56-912ec8eff33e.png)

This command launches an example ocean floor and loads three gliders into the simulation world in the Gazebo. It is meant to launch with a `paused` flag since the hydrodynamics of the wave glider is not developed yet. It's mainly to demonstrate the visual of the three gliders. 

If you want to try the newly developed physics engine of the glider dynamics, please visit https://github.com/Field-Robotics-Lab/glider_hybrid_whoi

### Slocum glider

[[/images/slocum_gazebo.png|alt=glider]]

[[/images/slocum_rviz.png|alt=glider]]


### WHOI hybrid glider

[[/images/hybrid_glider.png|alt=glider]]

[[/images/hybrid_glider2.png|alt=glider]]

[[/images/hybrid_glider_frames.png|alt=glider]]


## Wave glider

[[/images/wave_glider.png|alt=glider]]


