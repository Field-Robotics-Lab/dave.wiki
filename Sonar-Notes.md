This page continues from 
https://github.com/Field-Robotics-Lab/DAVE/wiki/Notes#sonar.

Here we examine using the Sonar simulator provided in `uuv_simulator`.  Later we will examine gatech's Sonar simulator described in "A Computationally-Efficient 2D Imaging Sonar Model for Underwater Robotics Simulations in Gazebo".

# UUV
File `uuv_simulator/uuv_assistants/templates/robot_model/urdf/sensors.xacro.template` adds sensors to the UUV frame, for example:

    <!-- Forward-looking sonar sensor -->
    <xacro:forward_multibeam_p900 namespace="${namespace}" parent_link="${namespace}/base_link">
      <origin xyz="0 0 0" rpy="0 0 0"/>
    </xacro:forward_multibeam_p900>

see sensor macros in `uuv_sensor_ros_plugins/urdf`.

File `gazebo_ros_image_sonar.cpp` registers topics of depth image topic name + `_sonar` and `_raw_sonar`.  These topics provide images of type `sensor_msgs::Image`.

Irrelated DVL sonar uses topic `/rexrov/dvl_sonar0` with message type `sensor_msgs::Range`.


