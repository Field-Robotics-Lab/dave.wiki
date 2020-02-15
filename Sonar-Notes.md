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

File `gazebo_ros_image_sonar.cpp` registers topics of depth image topic name + `_sonar` and `_raw_sonar`.  These topics provide images of type `sensor_msgs::Image`.  File `uuv_simulator/uuv_sensor_plugins/uuv_sensor_ros_plugins/CMakeLists.txt` uses `gazebo_ros_image_sonar.cpp` to create library plugin `libimage_sonar_ros_plugin.so` for Gazebo.

Irrelated DVL sonar uses topic `/rexrov/dvl_sonar0` with message type `sensor_msgs::Range`.

Call chain:

* Launch file `upload_rexrov_oberon7.launch` starts node `robot_state_publisher` using XML generated from file `uuv_simulator/uuv_descriptions/robots/rexrov_oberon7.xacro`.
* Xacro file `rexrov_oberon7.xacro` includes `uuv_simulator/uuv_descriptions/urdf/rexrov_base.xacro`.
* `rexrov_base.xacro` includes `uuv_simulator/uuv_sensor_plugins/uuv_sensor_ros_plugins/urdf/sensor_snippets.xacro`.
* `sensor_snippets.xacro` includes 12 xacro files from `uuv_sensor_ros_plugins/urdf` including `uuv_simulator/sensor_plugins/uuv_sensor_ros_plugins/urdf/sonar_snippets.xacro`.
* `sonar_snippets.xacro` defines macro `forward_looking_sonar`.  This macro takes these parameters: `namespace suffix parent_link topic mass update_rate samples fov width height *inertia *origin` and loads the `libimage_sonar_ros_plugin.so` plugin.  The macro defines link, joint, and Gazebo properties.  Here is the Gazebo portion of this macro:

      <gazebo reference="${namespace}/forward_sonar${suffix}_link">
        <sensor name="${namespace}/image_sonar" type="depth">
          <camera>
  		  <horizontal_fov>${fov}</horizontal_fov>
            <image>
  		    <width>${width}</width>
  		    <height>${height}</height>
              <format>R8G8B8</format>
            </image>
            <clip>
              <near>0.1</near>
              <far>17</far>
            </clip>
            <save enabled="true">
              <path>/tmp/camera</path>
            </save>
          </camera>
  	    <plugin filename="libimage_sonar_ros_plugin.so" name="forward_sonar${suffix}_controller">
  		  <topicName>${topic}</topicName>
            <frameName>forward_sonar${suffix}_optical_frame</frameName>
          </plugin>
          <always_on>true</always_on>
  	    <update_rate>${update_rate}</update_rate>
        </sensor>
      </gazebo>

1/14/20: It looks like nothing calls this macro.  See https://github.com/uuvsimulator/uuv_simulator/issues/48.

# realistic_sonar_sim_48
See branch https://github.com/NickSadjoli/uuv_simulator/tree/realistic-sonar-sim-48

Clone and select branch:

    mkdir ~/uuv_sonar_ws/src
    cd ~/uuv_sonar_ws/src
    git clone https://github.com/NickSadjoli/uuv_simulator
    git checkout realistic-sonar-sim-48

Get uuv_manipulators:

    git clone https://github.com/uuvsimulator/uuv_manipulators.git

Make:

    cd ~/uuv_sonar_ws
    catkin_make

Source setup.bash and put this in `.bashrc`:

    source ~/uuv_sonar_ws/devel/setup.bash

Start resources in piecemeal based on `DAVE/uuv_dave/launch/uuv_dave.launch`:

    roslaunch uuv_gazebo_worlds ocean_waves.launch
    roslaunch uuv_descriptions upload_rexrov_oberon7.launch namespace:=rexrov x:=4 y:=4 z:=-94 yaw:=-1.8

No, it looks like `forward_looking_sonar` is fully integrated into `uuv_simulator` but no code in `uuv_simultor` invokes it.  From commit https://github.com/NickSadjoli/uuv_simulator/commit/c56ebec77a00bc74b9dc671652c5a5132440bea5 we see invocation in file `rexrov_test.xacro`:

    <xacro:forward_looking_sonar
      namespace="${namespace}"
      suffix="down"
      parent_link="${namespace}/base_link"
      topic="forward_sonar"
      mass="0.015"
      update_rate="10"
      samples="100"
        fov="1.54719755"
        width="260"
        height="120">
      <inertia ixx="0.00001" ixy="0.0" ixz="0.0" iyy="0.00001" iyz="0.0" izz="0.00001" />
      <origin xyz="0.83 0 -0.22" rpy="0 ${0.2*pi} 0" />
      <!--<origin xyz="1.15 0 0.4" rpy="0 0.6 0"/>-->
      <visual>
      </visual>
    </xacro:forward_looking_sonar>

but putting this into `uuv_simulator/uuv_descriptions/robots/rexrov_oberon7.xacro` fails with `Invalid <param> tag: Cannot load command parameter [robot_description]`.
There is likely a syntax error inside macro `robot-description`.

By creating launch and xacro files in realistic_sonar_sim_48, we can start the UUV with available sonar service `rexrov/depth/image_raw_sonar` of type `sensor_msgs/Image`.  When echoing this topic, I see that a large array of integers ins being generated.  Unfortunately, when running `rqt_image_view` on the image, the image is black.

# Fix
Add macro invocation and fix parameter list as seen in branch https://github.com/NickSadjoli/uuv_simulator/tree/realistic-sonar-sim-48:

* Add `forward_looking_sonar` macro invocation in `src/uuv_simulator/uuv_descriptions/robots/rexrov_oberon7.xacro`
* Fix parameter list for `forward_looking_sonar` in `src/uuv_simulator/uuv_sensor_plugins/uuv_sensor_ros_plugins/urdf/sonar_snippets.xacro`.  Also add another macro, `fl_multibeam_generic`.

Here is the diff for `sonar_snippets.xacro`:

    diff -r uuv_ws2/src/uuv_simulator/uuv_sensor_plugins/uuv_sensor_ros_plugins/urdf/sonar_snippets.xacro uuv_ws3/src/uuv_simulator/uuv_sensor_plugins/uuv_sensor_ros_plugins/urdf/sonar_snippets.xacro
    156c132
    <       <visualize>true</visualize>
    ---
    >       <visualize>false</visualize>
    193c169
    <       samples fov width height *inertia *origin *visual">
    ---
    >       samples fov width height *inertia *origin">