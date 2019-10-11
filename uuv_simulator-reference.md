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

* Install Gazebo 9 per http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install.  Specifically:

      curl -sSL http://get.gazebosim.org | sh

  and run Gazebo to verify that it starts:

      gazebo

## Install the uuv-simulator
Note: if you don't want to modify uuv-simulator, you may instead install the uuv-simulator package for ros-melodic by typing `sudo apt install ros-melodic-uuv-simulator`.

To modify and work with uuv-simulator in your own `uuv_ws` ROS workspace, install your workspace containing a clone of the `uuv_simultor` repository, see https://uuvsimulator.github.io/installation/#using-uuv_simulator-with-melodic-and-gazebo-9:

* Create your `uuv_ws` workspace and clone the uuv_simulator repository:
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
* Source new setup.bashby typing this:
  ```bash
  source ~/uuv_ws/devel/setup.bash
  ```
  Also, put `source ~/uuv_ws/devel/setup.bash` in your .bashrc file.

## How to test
* Start an empty underwater world with ocean wave surface:
  ```bash
  roslaunch uuv_gazebo_worlds ocean_waves.launch
  ```
* Spawn a UUV at the origin
  ```bash
  roslaunch uuv_descriptions upload_rexrov.launch mode:=default x:=0 y:=0 z:=-20 namespace:=rexrov
  ```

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

