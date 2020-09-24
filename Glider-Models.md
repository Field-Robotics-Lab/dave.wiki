# Static examples to illustrate visual models

## Underwater gliders

The following launch file starts the ocean world and adds each of the three gliders: Slocum, hyrid and wave.

```
roslaunch uuv_dave gliders_demo.launch paused:=true
```


### Slocum glider

```
roslaunch uuv_dave uuv_gliders_slocum.launch paused:=true
```
Starts both Gazebo and RVIZ

[[/images/slocum_gazebo.png|alt=glider]]

[[/images/slocum_rviz.png|alt=glider]]


### WHOI hybrid glider

```
roslaunch uuv_dave uuv_gliders_hybrid_whoi.launch paused:=true
```

[[/images/hybrid_glider.png|alt=glider]]

[[/images/hybrid_glider2.png|alt=glider]]

[[/images/hybrid_glider_frames.png|alt=glider]]


## Wave glider

```
roslaunch uuv_dave uuv_glider_wave.launch  paused:=true
```

[[/images/wave_glider.png|alt=glider]]


