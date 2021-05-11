## Dave repositories

Project Dave consists of this repository along with other UUV components available online.  Although some of the UUV components are available as packages, we recommend that you download them from source and work with them in your own `uuv_ws` ROS workspace so that you can modify your work.

Clone this repository and other relevant repositories provided under Field-Robotics-Lab:
  ```bash
  mkdir -p ~/uuv_ws/src
  cd ~/uuv_ws/src
  git clone https://github.com/Field-Robotics-Lab/dave.git
  ```

Optionally, you may also wish to clone the following to enable additional functionality:

#### Underwater sensor models and plugins
```bash
  git clone https://github.com/Field-Robotics-Lab/nps_uw_sensors_gazebo.git
```

#### GTRI sonar plugin
Descriptions : [GTRI based Sonar Notes and Description](https://github.com/Field-Robotics-Lab/dave/wiki/GTRI-based-Sonar-Notes-and-Description)
```bash
git clone https://github.com/Field-Robotics-Lab/gtri_based_sonar.git
```

#### GPU Multibeam sonar
```diff
- DO NOT INCLUDE THIS if you are not using multibeam sonar.
- It requires a specific CUDA Library and NVIDIA driver along with the NVIDIA graphics card that supports CUDA feature.
```
For instructions and plugin details : [Multibeam Forward-Looking Sonar](https://github.com/Field-Robotics-Lab/dave/wiki/Multibeam-Forward-Looking-Sonar)
```bash
git clone https://github.com/Field-Robotics-Lab/nps_uw_multibeam_sonar.git
git clone https://github.com/apl-ocean-engineering/hydrographic_msgs.git
```

#### Underwater glider kinematics plugins
```bash
git clone https://github.com/Field-Robotics-Lab/glider_hybrid_whoi.git
git clone https://github.com/Field-Robotics-Lab/frl_msgs.git 
```

## UUV Simulator repositories

Clone some of the [UUV Simulator repositories](https://github.com/uuvsimulator):
  ```bash
  cd ~/uuv_ws/src
  git clone https://github.com/uuvsimulator/uuv_simulator.git
  git clone https://github.com/uuvsimulator/uuv_manipulators.git
  ```
Optionally, to enable the [ECA A9 AUV](https://github.com/uuvsimulator/eca_a9.git) and RexRov models, clone:

```bash
  git clone https://github.com/uuvsimulator/eca_a9.git
  git clone https://github.com/uuvsimulator/rexrov2.git

```


## WHOI DSL repositories 

Clone repositories from [WHOI DSL](https://www.whoi.edu/groups/DSL/) to use the DVL plugin
```bash
cd ~/uuv_ws/src
git clone https://bitbucket.org/whoidsl/ds_sim.git
git clone https://bitbucket.org/whoidsl/ds_msgs.git
```

## Note: vcstool
Some users may prefer to use [vcstool](http://wiki.ros.org/vcstool) to clone and manage these repositories. Although this is not officially supported, `vcstool` creates an abstract layer over lower-level version control client tools like `git`, and can be convenient for working with several repositories at the same time. Please refer to the `vcstool` documentation for details and installation instructions.

There are community supported [repos files](https://github.com/Field-Robotics-Lab/dave/blob/master/repos/dave_sim.repos) 
that can be used with `vcstool` along with [instructions](https://github.com/Field-Robotics-Lab/dave/wiki/vcstool).