This page examines use of `uuv_simulator`, https://github.com/uuvsimulator/uuv_simulator.

# Installation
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

* Install uuv-simulator from ros-melodic:

      sudo apt install ros-melodic-uuv-simulator

* How to Test
  * Start an empty underwater world with ocean wave surface:
  ```bash
  roslaunch uuv_gazebo_worlds ocean_waves.launch
  ```
  * Spawn a UUV at the origin
  ```bash
  roslaunch uuv_descriptions upload_rexrov.launch mode:=default x:=0 y:=0 z:=-20 namespace:=rexrov
  ```