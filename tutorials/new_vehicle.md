# Creating and Integrating a New U/W Vehicle

In this example we will integrate a new robot with the name `smilodon`.

## Import visual and collision mesh files into proejct.

Assumes we start with visual/collision meshes and texture image files.

1. Create a new ROS project: `smilodon_gazebo`, add a `meshes` directory and copy the mesh files and image file.  
2. May be necessary to edit the visual mesh file to link to the correct texture filename.  Simply search for image in the .dae file and replace as necessary.
3. Check the visual mesh by importing the mesh using blender and/or meshlab.

## Launch a world, spawn the robot from URDF

### Create launch file

Create `smilodon_gazebo/launch/smilodon.launch` to do the following...

1. Start gazebo with an underwater world.
2. Load the robot URDF (see next step) to the parameter server
3. Spawn the robot in the world
4. Start `robot_state_publisher` node

### Create robot URDF

In `smilodon_gazebo/urdf` create `smilodon_gazebo.xacro` to do the following...

1. Create `base_link` with the rigid-body parameters and the visual/collision meshes
2. Attach the `uuv_underwater_object_ros_plugin` and specify the hydrodynamic parameters.
3. Attach a `gazebo_ros_control` plugin.
4. Attache a custom `uuv_joint_state_publisher`

### Test

```
roslaunch smilodon_gazebo smilodon.launch 
```

[[/tutorials/images/smilodon1.png|alt=glider]]
