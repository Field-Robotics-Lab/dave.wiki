This page examines use of `uuv_simulator`, https://github.com/uuvsimulator/uuv_simulator.

# Installation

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

## Install with apt

* Install uuv-simulator from ros-melodic:

      sudo apt install ros-melodic-uuv-simulator

## Install from source
* Create workspace and clone repository:
```bash
mkdir -p ~/uuv_ws/src; cd ~/uuv_ws/src
git clone https://github.com/uuvsimulator/uuv_simulator.git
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
* Source new setup.bash
```bash
source devel/setup.bash
```

## How to test
* Start an empty underwater world with ocean wave surface:
```bash
roslaunch uuv_gazebo_worlds ocean_waves.launch
```
* Spawn a UUV at the origin
```bash
roslaunch uuv_descriptions upload_rexrov.launch mode:=default x:=0 y:=0 z:=-20 namespace:=rexrov
```

