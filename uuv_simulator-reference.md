This page examines use of `uuv_simulator`, https://github.com/uuvsimulator/uuv_simulator.

# Installation
See also https://github.com/uuvsimulator/uuv_simulator#installation.
## Preparation
From https://github.com/uuvsimulator/uuv_simulator#installation:
* Install Melodic per https://wiki.ros.org/melodic/Installation/Ubuntu.  Specifically:

  Install sources list, keys, ROS Melodic, initialize rosdep:

      sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
      sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
      sudo apt update
      sudo apt install ros-melodic-desktop-full
      sudo rosdep init
      rosdep update

  and set up `.bashrc` for working with ROS Melodic:

      source /opt/ros/melodic/setup.bash

* Install effort controllers because the manipulator arm requires `effort_controllers/JointEffortController`:

      sudo apt-get install ros-melodic-effort-controllers

  If you previously ran `catkin_make` on `~/uuv_ws` then re-run it; it seems that Python cannot find module `uuv_manipulator_interfaces` otherwise.

* Install Gazebo 9 per http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install.  Specifically:

      curl -sSL http://get.gazebosim.org | sh

  and run Gazebo to verify that it starts:

      gazebo

## Install the uuv-simulator
Although packages are available, work with uuv-simulator in your own `uuv_ws` ROS workspace where you can modify it.  Install your workspace containing clones of specific repositories for UUV operation compatible with uuv-simulator,  see https://uuvsimulator.github.io/installation/#using-uuv_simulator-with-melodic-and-gazebo-9.

* Create your `uuv_ws` workspace:
  ```bash
  mkdir -p ~/uuv_ws/src
  ```
* Clone this repository:
  ```bash
  cd ~/uuv_ws/src
  git clone https://github.com/Field-Robotics-Lab/DAVE
  ```
* Clone specific repositories to support UUV operation:
  ```bash
  cd ~/uuv_ws/src
  git clone https://github.com/uuvsimulator/uuv_simulator.git # the UUV body
  git clone https://github.com/uuvsimulator/uuv_manipulators.git # the manipulator arm , Oberon, more?
  ```
* Install dependencies
  ```bash
  cd ~/uuv_ws
  rosdep install --from-paths src --ignore-src --rosdistro=melodic -y --skip-keys "gazebo gazebo_msgs gazebo_plugins gazebo_ros gazebo_ros_control gazebo_ros_pkgs"
  ```
* Build
  ```bash
  catkin_make
  ```
* Source new setup.bash by typing this:
  ```bash
  source ~/uuv_ws/devel/setup.bash
  ```
  Also, put `source ~/uuv_ws/devel/setup.bash` in your .bashrc file.

## Run the UUV simulation

```bash
roslaunch uuv_dave uuv_dave.launch
```
The simulation may be controlled using a joystick.  Hold down the right bumper button to operate the joystick as an arm controller.  To see topic graph for joy type `rqt_graph` and look for `/rexrov/joystick`.

## How to test (old)
Components of the UUV simulation may be started individually:
* Start an empty underwater world with ocean wave surface:
  ```bash
  roslaunch uuv_gazebo_worlds ocean_waves.launch
  ```
* Spawn a UUV at the origin.  Type `roslaunch uuv_gazebo_worlds <tab>` to see available launch configurations.  For example spawn the rexrov_oberon7 configuration:
  ```bash
  roslaunch uuv_descriptions upload_rexrov_oberon7.launch mode:=default x:=0 y:=0 z:=-20 namespace:=rexrov
  ```
* To drive the UUV(`joy_id:=0` is the default):
  ```bash
  roslaunch uuv_control_cascaded_pid joy_accel.launch model_name:=rexrov
  ```
* To additionally control the oberon7 arm:
  ```bash
  roslaunch oberon7_control joint_control.launch uuv_name:=rexrov
  ```
* To see the topic graph for joy: type `rqt_graph` and look for `/rexrov/joystick`.

## Diagnostics
* Verify Gazebo version 9 and look for errors on basic startup:
  ```bash
  gazebo --version
  gazebo --verbose
  ```
* If, when starting `roslaunch uuv_descriptions upload_rexrov.launch`, you get an error indicating that `Package pymap3d is not available`, install pip and pymap3d for Python 2:
  ```bash
  sudo apt update
  sudo apt install python-pip
  sudo apt install pymap3d==1.5.2
  ```
* If, when starting Gazebo, you get errors, incomplete graphics rendering, and warnings about "nouveau", consider trying a different graphics card.
* When starting `roslaunch uuv_descriptions upload_rexrov.launch`, I currently get warning `The root link rexrov/base_link has an inertia specified in the URDF, but KDL does not support a root link with an inertia.  As a workaround, you can add an extra dummy link to your URDF.`.  We might apply this workaround.

