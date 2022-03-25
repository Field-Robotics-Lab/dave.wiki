# Introduction
In the integrated scenario we render different vehicle and object models in a single world. Our goal is to show that all these individual models can seamlessly function together.

## Scene

The world's seabed is a scaled Santorini bathymetry including high regions and relatively flat floor in a small area. It features two mud pits one with variable depth and the other of constant depth that follows the terrain. There's a coupled electrical flying lead and bimanual demo.


![new_world](https://user-images.githubusercontent.com/24695820/159145007-1544f8a0-3d79-4b14-bb78-37ac3af41d38.gif)
![DAVE Integrated world schematic (1)](https://user-images.githubusercontent.com/24695820/160063336-b321f60d-6383-4a62-8a4a-447e59e83bd2.jpg)


## Usage
Follow the installation tutorial for DAVE and run
`roslaunch dave_demo_launch dave_integrated_demo.launch`

Open another terminal and 
`rosrun dave_nodes teleport_vehicle.py -c CONFIG_PATH`


