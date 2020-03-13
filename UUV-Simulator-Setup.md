Currently DAVE is built upon UUV Simulator.  You will need to install the UUV Simulator from source.  The full, generic directions are [here](https://uuvsimulator.github.io/installation/).  Below is specific directions for compatibility with DAVE.

You will need source for a few of the [UUV Simulator repositories](https://github.com/uuvsimulator).  Here we are using SSH to clone.
```bash
mkdir -p ~/uuv_ws/src
cd ~/uuv_ws/src
git clone git@github.com:uuvsimulator/uuv_simulator.git
git clone git@github.com:uuvsimulator/rexrov2.git
git clone git@github.com:uuvsimulator/uuv_manipulators.git
git clone git@github.com:uuvsimulator/eca_a9.git
```

Verify that things work with a few tests.  Should compile without errors:
```bash
cd ~/uuv_ws
catkin_make
source devel/setup.bash
```

Verify that you can bring up the basic world with an ROV (see [UUV Simulator Quick Start](https://uuvsimulator.github.io/quick_start/))

```bash
roslaunch uuv_gazebo_worlds ocean_waves.launch
```
and
```bash
roslaunch uuv_descriptions upload_rexrov.launch mode:=default x:=0 y:=0 z:=-20 namespace:=rexrov
```

