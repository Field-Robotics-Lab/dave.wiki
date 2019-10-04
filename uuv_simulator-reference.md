This page examines use of `uuv_simulator`, https://github.com/uuvsimulator/uuv_simulator.

# Installation
From https://github.com/uuvsimulator/uuv_simulator#installation:
* Install Melodic: https://wiki.ros.org/melodic/Installation/Ubuntu

  Install sources list, keys, ROS Melodic:

      sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
      sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
      sudo apt update
      sudo apt install ros-melodic-desktop-full