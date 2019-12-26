# Installation
## Install ROS and Gazebo
* Install ROS Melodic per https://wiki.ros.org/melodic/Installation/Ubuntu.  Specifically:

  Install sources list, keys, ROS Melodic, initialize rosdep:

      sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
      sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
      sudo apt update
      sudo apt install ros-melodic-desktop-full
      sudo rosdep init
      rosdep update

  and set up `.bashrc` for working with ROS Melodic:

      source /opt/ros/melodic/setup.bash

* Install Gazebo 9 per http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install.  Specifically:

      curl -sSL http://get.gazebosim.org | sh

  and run Gazebo to verify that it starts:

      gazebo

* Install ROS effort controllers because the manipulator arm requires `effort_controllers/JointEffortController`:

      sudo apt-get install ros-melodic-effort-controllers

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

