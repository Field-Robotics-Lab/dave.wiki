Here we examine how ocean current is implemented. The ocean current plugin is inherited from the UUV simulator. It is integrated with the current velocity update function of vehicles at each frame. The current velocity updates incorporate the Gauss-Markov model to include noise disturbances. The Gauss-Markov model is a typical model for ocean currents representations. This is to say, the UUV simulator already has a simple ocean current model implemented if mean velocity and direction are given at the world SDF file. 

This document is to help understand its capabilities and provide tutorials for manipulations.


- Current Capability: Constant ocean current (definable with magnitude, horizontal angle, vertical angle, time period)

***

# Background
## Gauss-Markov model for ocean current velocity and disturbances [1]

The ocean current velocity <img src="https://render.githubusercontent.com/render/math?math=\textbf{V}_{oceam}"> is expressed in function of magnitude, horizontal angle and vertical angle. And can be modelled using a first-order Gauss-Markov process:

<p align="center">
<img src="https://render.githubusercontent.com/render/math?math=\large \textbf{\dot{V}}_{ocean}%2B\mu \textbf{V}_{oceam}= \textbf{\omega}">
</p>


where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\omega}"> is random noise and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\mu} \geq 0"> (typically zero) is constant. The constant ocean current refers to a fixed magnitude and incident angles. 


## Implementation in UUV simulator codes

The [world SDF](https://github.com/uuvsimulator/uuv_simulator/blob/ddeb823a25eacfb2d7ed7569f4726881f7f289db/uuv_gazebo_worlds/worlds/ocean_waves.world#L76) consists of the following section to define ocean currents and statistics and it is self-explanatory.


```xml
    <plugin name="underwater_current_plugin" filename="libuuv_underwater_current_ros_plugin.so">
      <namespace>hydrodynamics</namespace>
      <constant_current>
        <topic>current_velocity</topic>
        <velocity>
          <mean>0</mean>
          <min>0</min>
          <max>5</max>
          <mu>0.0</mu>
          <noiseAmp>0.0</noiseAmp>
        </velocity>

        <horizontal_angle>
          <mean>0</mean>
          <min>-3.141592653589793238</min>
          <max>3.141592653589793238</max>
          <mu>0.0</mu>
          <noiseAmp>0.0</noiseAmp>
        </horizontal_angle>

        <vertical_angle>
          <mean>0</mean>
          <min>-3.141592653589793238</min>
          <max>3.141592653589793238</max>
          <mu>0.0</mu>
          <noiseAmp>0.0</noiseAmp>
        </vertical_angle>
      </constant_current>
    </plugin>
```

here, library file ***libuuv_underwater_current_ros_plugin.so*** is loaded with ***namespace 'hydrodynamic'*** to apply for every model included in the world with ***constant_current*** topic. (The namespace can also be specified to each 'model'. This might be useful if each model requires different noise)


The Load function of [UnderwaterCurrentROSPlugin.cc](https://github.com/uuvsimulator/uuv_simulator/blob/daf088b0d6a8c282148aeba39bfc5db7dc787aa3/uuv_world_plugins/uuv_world_ros_plugins/src/UnderwaterCurrentROSPlugin.cc#40) tries to load UnderwaterCurrentPlugin at its start to load [UnderwaterCurrentPlugin.cc](https://github.com/uuvsimulator/uuv_simulator/blob/daf088b0d6a8c282148aeba39bfc5db7dc787aa3/uuv_world_plugins/uuv_world_plugins/src/UnderwaterCurrentPlugin.cc).


The [Load function of UnderwaterCurrentPlugin.cc](https://github.com/uuvsimulator/uuv_simulator/blob/daf088b0d6a8c282148aeba39bfc5db7dc787aa3/uuv_world_plugins/uuv_world_plugins/src/UnderwaterCurrentPlugin.cc#56) invokes current velocity model variables(***currentVelModel, currentJorzAngleModel and currentVertAngleModel*** which are defined as ***GaussmarkovProcess*** type in [UnderwaterCurrentPlugin.hh](https://github.com/uuvsimulator/uuv_simulator/blob/daf088b0d6a8c282148aeba39bfc5db7dc787aa3/uuv_world_plugins/uuv_world_plugins/include/uuv_world_plugins/UnderwaterCurrentPlugin.hh#L84)). Also, it reads "mean" values from world SDF and assigns to ***_var_*** of corresponding model variables([#118](https://github.com/uuvsimulator/uuv_simulator/blob/daf088b0d6a8c282148aeba39bfc5db7dc787aa3/uuv_world_plugins/uuv_world_plugins/src/UnderwaterCurrentPlugin.cc#L118)). Finally, it connect its update function to world update event to run following:


```c++
void UnderwaterCurrentPlugin::Update(const common::UpdateInfo & /** _info */)
{
#if GAZEBO_MAJOR_VERSION >= 8
  common::Time time = this->world->SimTime();
#else
  common::Time time = this->world->GetSimTime();
#endif
  // Calculate the flow velocity and the direction using the Gauss-Markov
  // model

  // Update current velocity and angles
  double currentVelMag = this->currentVelModel.Update(time.Double());
  double horzAngle = this->currentHorzAngleModel.Update(time.Double());
  double vertAngle = this->currentVertAngleModel.Update(time.Double());

  // Generating the current velocity vector as in the NED frame
  this->currentVelocity = ignition::math::Vector3d(
      currentVelMag * cos(horzAngle) * cos(vertAngle),
      currentVelMag * sin(horzAngle) * cos(vertAngle),
      currentVelMag * sin(vertAngle));

  // Update time stamp
  this->lastUpdate = time;
  this->PublishCurrentVelocity();
}
```

here, at each simulation time, the current velocity model variables(***currentVelModel, currentJorzAngleModel and currentVertAngleModel***) are updated and ***currentVelocity*** is calculated in the NED frame to be published.

The ***GaussmarkovProcess*** type variable is updated with the following code lines which straightforward interpretation of the model. With max/min boundings and noise defined at world SDF.


```c++
double GaussMarkovProcess::Update(double _time)
{
  double step = _time - this->lastUpdate;
  double random =  static_cast<double>(static_cast<double>(rand()) / RAND_MAX)
    - 0.5;
  this->var = (1 - step * this->mu) * this->var + this->noiseAmp * random;
  if (this->var >= this->max)
    this->var = this->max;
  if (this->var <= this->min)
    this->var = this->min;
  this->lastUpdate = _time;
  return this->var;
}
```

# Tutorials
- Start standard ocean_world world without ocean current
```
roslaunch uuv_dave uuv_dave.launch
```
- Manipulate ocean current with /hydrodynamic/current_velocity topic
  Type following commands in another terminal.

```
rosservice call /hydrodynamics/set_current_velocity "velocity: 1.0
horizontal_angle: -0.8
vertical_angle: 0.2" 

or

rosservice call /hydrodynamics/set_current_velocity "velocity: 1.0"
rosservice call /hydrodynamics/set_current_horz_angle "angle: -0.8"
rosservice call /hydrodynamics/set_current_vert_angle "angle: 0.2"
```

By doing so, rexrov on gazebo will tart to drift. The angles are defined in Gazebo's ENU reference frame taking value between 0 to 3.14. You can plot the value using rqt_plot.

```
rqt_plot /hydrodynamics/current_velocity/twist/linear
```

Also, it can be manipulated including noise with Gauss-Markov model.

```
rosservice call /hydrodynamics/set_current_velocity_model "{mean: 1.0, min: 0.0, max: 2.0, noise: 0.0, mu: 0.0}"
rosservice call /hydrodynamics/set_current_horz_angle_model "{mean: -0.8, min: -1.0, max: 0.0, noise: 0.0, mu: 0.0}"
rosservice call /hydrodynamics/set_current_vert_angle_model "{mean: 0.2, min: 0.0, max: 0.3, noise: 0.0, mu: 0.0}"
```

Also, there are other methods to control ocean currents with specific time period using the following commands.
```
roslaunch uuv_control_utils set_timed_current_perturbation.launch starting_time:=0.0 end_time:=10.0 current_vel:=1.0 horizontal_angle:=10.0 vertical_angle:=30
```
here, the units of angles are in degrees.




***

- Change of ocean current

```
From : 
rosservice call /hydrodynamics/set_current_velocity "velocity: 1.0
horizontal_angle: -0.8
vertical_angle: 0.2"

To   : rosservice call /hydrodynamics/set_current_velocity "velocity: 2.0"
```
![VelocityChangeRQTPlot](https://user-images.githubusercontent.com/7955120/87672870-9702c700-c7ae-11ea-83c3-0f0bf63aafb1.png)


- Adding noise
```
From : rosservice call /hydrodynamics/set_current_velocity_model "{mean: 1.0, min: 0.0, max: 2.0, noise: 0.0, mu: 0.0}"
To   : rosservice call /hydrodynamics/set_current_velocity_model "{mean: 1.0, min: 0.0, max: 2.0, noise: 10.0, mu: 0.0}"
```
![NoiseChangeRQTPlot](https://user-images.githubusercontent.com/7955120/87672904-a4b84c80-c7ae-11ea-9bcf-c1ca89c1ae40.png)
### References

[1] [T. I. Fossen, “Handbook of Marine Craft Hydrodynamics and Motion Control,” Apr. 2011.](http://clairedune.kippou.fr/Fossen.pdf).