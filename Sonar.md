Code for the Gazebo Sonar plugin is under `uuv_ws/src/DAVE/sonar_dave_plugins`, see files `src/gazebo_ros_image_sonar.cpp` and `include/sonar_dave_plugins/gazebo_ros_image_sonar.hh`.

File `rexrov_oberon7.xacro` loads `rexrov_base.xacro` which loads `sensor_snippets` which loads `sonar_dave_plugins/urdf/sonar_snippets.xacro`, which defines several Sonar macros, in particular `forward_looking_sonar`.  File `rexrov_oberon7.xacro` uses macro `forward_looking_sonar` to instantiate the sonar.

Launch file `uuv_dave.launch` runs `upload_rexrov_oberon7.launch` which runs `rexrov_oberon7.xacro`.  Launch file `uuv_dave.launch` also runs the `rqt_image_view` GUI for showing the sonar image service at `/rexrov/depth/image_raw_sonar`.  An additional instance of `rqt_image_view` may be started for observing other views such as camera views.

Here is an example Sonar view:

![Example Sonar image](https://github.com/Field-Robotics-Lab/DAVE/blob/master/doc/screenshots/example_sonar.png)

Experiments may be performed on Sonar code by modifying `src/gazebo_ros_image_sonar.cpp` then typing:

    cd ~/uuv_ws
    catkin_make

and then starting Gazebo:

    roslaunch uuv_dave uuv_dave.launch

Gazebo can fail to start if an earlier instance is running.  Check for existing `gzclient` and `gzserver` processes.  Failures such as a blank sonar window or an unresponsive UUV may intermittently occur, possibly due to race conditions in startup.
    
