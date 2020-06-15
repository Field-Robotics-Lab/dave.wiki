The folks from UUV Simulator have two main manipulators, the Oberon7 and the Oberon4 manipulators. The Oberon7 is inspired by the Schilling Robotics Orion 7P.
Before you start this tutorial it is best that you have a xacro file with the joints and links of the manipulator you want to integrate with the UUV.  
# Understanding the call hierarchy  
The following command runs the main launch file that launches several other launch files and loads many xacros.
`roslaunch uuv_dave uuv_dave.launch`  
The figure below shows the different launch and xacro files that pertains to the manipulator functionality.
![](https://github.com/Field-Robotics-Lab/dave/blob/predator/tutorial_pictures/oberon_manipulator_launch_xacro_hierarchy.jpg)  
Following is a list of what each of those files do:
* uuv_dave.launch
* **upload_rexrov_oberon7.launch**:  Call the root of the xacro chain to defines the robot and spawn the robot in gazebo.
* **rexrov_oberon7.xacro**: Root of the xacro chain that defines the rexrov and the oberon7.
* **robot_config.yaml**: A file that contains parameters that are loaded into rosparam. These params include the names of the joints and the initial angles of these joints.
* **obeorn7_default.xacro**: Root of the xacro chain that defines the oberon7. It includes both the gazebo 
* **serial_arm.xacro**: Defines the macro `oberon7_serial_arm` that defines the links and joints of the oberon7 arm. 
* **serial_arm.gazebo.xacro**: Contains the gazebo elements of the links and joints defined in the serial_arm.xacro.
* **parameters/serial_arm.xacro**: Contains link parameters that are used in the `serial_arm.xacro` file.
* **parallel_gripper.xacro**: Contains the gripper links and joints.
* **parameters/parallel_gripper**: Contains link parameters that are used in the `parallel_gripper.xacro` file.
* **joint_control.launch**:  
  * launch the `joint_position_controller.py` node that subscribes to the joy commands and send control commands to the arm after passing them through a PID.
  * launch `joint_effort_controllers.launch`
  * launch `gripper_controllers.launch`
* **joint_effort_controllers.launch**: 
  * launches the control manager node for the serial arm.
  * Defines and loads joint effort controller's PID values into rosparam.
* **gripper_controllers.launch**
  * launches `gripper_controller.py` which is analogous to the `joint_position_controller.py` previously mentioned but for the grippers.
* **parallel_gripper_config.yaml**  


To swap out the oberon7 arm with something else, each of these files needs to be edited or changed as follows (for these examples I will be using the predator_arm as an example):  
* By convention, your xacro file that defines the manipulator should be placed in a rospackage called `<arm_name>_description`. In the case of the oberon7 arm, the oberon7 root xacro file is the `oberon7_default.xacro`. You should have an analogous file in your repo.
> There is a hierarchy of xacro files to increase modularity and improve clarity, but you can chose to not rely on macros and have less xacro files. Essentially the entire xacro chain (in the blue colour) can be reduced to only one xacro file. 
* Create a copy of the file 

## uuv_dave.launch  
* Create a copy of this file and call it uuv_predator.launch. This is going to be the main launch file that launches the uuv with the predator arm.
* Edit the include of the launch file `upload_rexrov_oberon7.launch` to `upload_rexrov_predator.launch`. This launch 

Some of these launch files launches the joystick node that would control the manipulator. Another 
In the uuv_dave ros pkg there is the main launch file that is run from terminal. 
