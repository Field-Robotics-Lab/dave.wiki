**This page is old.**

This page describes basic steps:

The near goal is to connect two robot parts together and connect teleop joystics to each.

Getting started is difficult, so we start with examples from ROS Tutorials, where examples are not obsolete and seem simple for our goals.  Here are our steps:

* Create a ROS package.
* Put robot code in it, including a launch file.
* Put a joystick teleop in it.
* Bind joystick parts to robot parts.

# Create a ROS Package

    mkdir -p ~/basic_package/src
    cd ~/basic_package/src

# Add Robot Code
Tutorial http://wiki.ros.org/urdf/Tutorials defines a URDF robot for Gazebo.  Add it from https://github.com/ros/urdf_tutorial.  It appears to be spread across multiple repositories:

    cd ~/basic_package/src
    git clone https://github.com/ros/urdf_tutorial.git
    git clone https://github.com/ros/urdf_sim_tutorial.git

The `urdf_tutorial` model defines a robot.  It includes a `package.xml` and `CMakeLists.txt` file.  Build it:

    cd ~/basic_package
    catkin_make

and source the setup file from `.bashrc`:

    source ~/basic_package/devel/setup.bash

Note the tutorial pages about learning URDF at http://wiki.ros.org/urdf/Tutorials.

Launch Gazebo with the robot using the most advanced launch file:

    roslaunch urdf_sim_tutorial 13-diffdrive.launch

