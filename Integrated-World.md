# Introduction
In the integrated scenario we render different vehicle and object models in a single world. Our goal is to show that all these individual models can seamlessly function together.

## Scene

The world's seabed is a scaled Santorini bathymetry including high regions and relatively flat floor in a small area. It features two mud pits one with variable depth and the other of constant depth that follows the terrain. There's a coupled electrical flying lead and bimanual demo.


![new_world](https://user-images.githubusercontent.com/24695820/159145007-1544f8a0-3d79-4b14-bb78-37ac3af41d38.gif)
![DAVE Integrated world schematic (1)](https://user-images.githubusercontent.com/24695820/160063336-b321f60d-6383-4a62-8a4a-447e59e83bd2.jpg)


## Usage
To launch the demo world
```bash
roslaunch dave_demo_launch dave_integrated_demo.launch
```
## UUVs
The world spawns two UUVs, a single arm `rexrov0` UUV which can be teloperated using a joystick connected to `js0` and a dual arm `rexrov` UUV which can be teleoperted using a joystick connected to `js1`. The arms on this UUV can be commanded via the moveit interface. See Electrical Station below for more information.

## Stations
The world has multiple stations where UUVs can interact with objects and the environment. A helpful script has been developed to quickly "teleport" the desired UUV to the various stations. Run the teleporter script:
```bash
roslaunch dave_nodes integrated_world_teleporter.launch 
```
Then to teleport `rexrov0` to the mudpit, type "rexrov0 mud" (without quotes) and hit enter. The UUV should automatically teleport. Gazebo does not have a service to update the camera view through a service call but this can be done in Ignition which is left for future work. 
Locations include
* artillery
* mud
* home

### Home
The `rexrov0` UUV spwans here
![image](https://user-images.githubusercontent.com/13482049/160080895-b5e602e9-51fd-429b-b0fa-2f08d133a0d7.png)
The `flight_data_recorder` object can be picked up. The other objects are static to reduce computational load.

## Mud
![image](https://user-images.githubusercontent.com/13482049/160095698-3ab08b5e-10c9-4a18-bbb7-7d9e1d2c40ee.png)
The `rexrov0` can pick up the anchor that is loaded with the mud plugin and drag it along the mud. The vase beside the anchor can also be picked up. The degraded vase and the narrower vase are static to reduce computational load.

## Artillery
![image](https://user-images.githubusercontent.com/13482049/160096348-574eab6b-62f5-44df-a602-f173dcdd0449.png)

## Electrical
![image](https://user-images.githubusercontent.com/13482049/160096404-890dcb1b-0906-4a98-a357-932f4340b9f0.png)
The dual arm `rexrov` spawns here. The arms can be controlled with via `moveit`. First start the controller.
```bash
roslaunch rexrov_oberon7_moveit rexrov_dual_arm_moveit_planning_execution.launch moveit_controller_manager:=rexrov
```
To instruct the UUV to pick up the plug and bring it close to the recepticle
```bash
rosrun dave_nodes bimanual_integrated_world.py 
```
The user can teleoperate the UUV via `js1` to finish the insertion.


