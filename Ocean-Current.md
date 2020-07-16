Here we examine how ocean current is implemented. The ocean current plugin is inherited from UUV simulator. It is integrated with current velocity update function of vehicles at each frame. The current velocity updates incorporate Gauss-Markov model to include noise disturbances. The Gauss-Markov model is a typical model for ocean currents representations. Which is to say, the UUV simulator already has simple ocean current model implemented if mean velocity and direction is given at world SDF file. 

This document is to help understand its capabilities, possible further developments and provide tutorials for manipulations.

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

here, the ***var*** decreases according to value of <img src="https://render.githubusercontent.com/render/math?math=\textbf{\mu}"> and noise is amplified with ***noiseAmp***.


# Tutorials
## Quickstart
- Launch pre-defined constant ocean current world
  - roslaunch ocean_waves_constant_current.launch
- Show real-time current velocity 
  - launch Rviz

## Manipulate ocean current on the fly
- Start standard ocean_world world without ocean current
  - roslaunch ocean_waves.launch
- Show real-time current velocity 
  - launch Rviz
- Give ocean current on the fly
  - Observe change in real-time current velocity



### References

[1] [T. I. Fossen, “Handbook of Marine Craft Hydrodynamics and Motion Control,” Apr. 2011.](http://clairedune.kippou.fr/Fossen.pdf).
