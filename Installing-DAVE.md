# Install ROS and Gazebo

## Install ROS Melodic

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

## Install Gazebo 9

* Install Gazebo 9 per http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install.  Specifically:

      curl -sSL http://get.gazebosim.org | sh

  and upgrade ignition-math:

      sudo apt upgrade libignition-math2

  then run Gazebo to verify that it starts:

      gazebo

  Verify that a supported version of gazebo is installed with
 
`gazebo --version`

which should yield something like...

`Gazebo multi-robot simulator, version 9.12.0`

## Graphics Drivers

  If using the NVidia graphics card, install the NVidia driver instead of using Ubuntu's default video driver: https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-18-04-bionic-beaver-linux

* Install ROS effort controllers because the manipulator arm requires `effort_controllers/JointEffortController`:

      sudo apt-get install ros-melodic-effort-controllers

# Install Project DAVE
Project DAVE consists of this repository along with other UUV components available online.  Although some of the UUV components are available as packages, we recommend that you download them from source and work with them in your own `uuv_ws` ROS workspace so that you can modify your work.

* Create your `uuv_ws` workspace:
  ```bash
  mkdir -p ~/uuv_ws/src
  ```
* Clone this repository and other relevant repositories provided under Field-Robotics-Lab:
  ```bash
  cd ~/uuv_ws/src
  git clone https://github.com/Field-Robotics-Lab/DAVE
  git clone https://github.com/Field-Robotics-Lab/gtri_based_sonar
  ```
  Developers that have RSA keys installed may prefer to clone using `git clone git@github.com:Field-Robotics-Lab/DAVE`.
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

# Test your Installation
You may test your installation by running the reference configuration of Project DAVE discussed at [[uuv_simulator reference]].
