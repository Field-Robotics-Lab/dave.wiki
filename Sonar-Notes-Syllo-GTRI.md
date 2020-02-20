This page looks at running Sonar from SyllogismRXS/syllo-gazebo, https://github.com/SyllogismRXS/syllo-gazebo, based on paper "A Computationally-Efficient 2D Imaging Sonar Model for Underwater Robotics Simulations in Gazebo", Georgia Tech.

Install syllo-gazebo:

    mkdir gits
    cd gits
    git clone https://github.com/SyllogismRXS/syllo-gazebo.git

Install OpenCV2:

    sudo apt update
    sudo apt install python3-opencv

This installs CV v3.2.0.

Source ROS Melodic and, later, the Syllo workspace by placing this in `.bashrc`:

    source /opt/ros/melodic/setup.bash
    source ~/gits/syllo-gazebo/catkin_ws/devel/setup.bash

Run `catkin_make`.
Unfortunately, running `catkin_make` fails because this code was written for older versions of OpenCV and Gazebo.  Issues include:

* We need to link to a header besides `opencv2/contrib/contrib.hpp`.
* Change `math::Vector3` to `ignition::math::Vector3`.  `math::Angle`, math::Pose changed.
* `GetLaserShape` may now be `LaserShape`, `GetWorldName` may be `WorldName`, `GetSimTime` changed, `GetRangeMax` may be `RangeMax`, `GetRangeMin` may be `RangeMin`, `GetRayCount` may be `RayCount`, `GetRangeCount` may bye `RangeCount`, `GetVerticalRayCount` may be `VerticalRayCount`.

Okay, with the help of https://bitbucket.org/osrf/gazebo/src/default/Migration.md and https://osrf-distributions.s3.amazonaws.com/ign-math/api/1.0.0/namespaceignition_1_1math.html, the workspace is ported to work with Gazebo9.

Now the workspace builds, but available world files fail or do not provide a sonar feed when using `roslaunch`.  Instead, start ROS and Gazebo with a shell script, e.g. `~/gits/syllo-gazebo/catkin_ws/src/g500arm5_gazebo/scripts/sim.sh`.


