
Notes on running DAVE UUV Simulator in docker.

## Host setup

On host, clone the source repositories (uuv_simulator, uuv_manipulator, DAVE, etc.) in `~/uuv_ws/src`.  Add link here to setup instructions.

## Build docker container

```
cd ~/uuv_ws/src/DAVE/docker/uuvsim

Notes on running DAVE UUV Simulator in docker.

## Host setup

On host, clone the source repositories (uuv_simulator, uuv_manipulator, DAVE, etc.) in `~/uuv_ws/src`.  Add link here to setup instructions.

The docker container will mount the source directory: `~/uuv_ws/src`

## Build docker container

This will take a bit 

```
cd ~/uuv_ws/src/DAVE/docker/uuvsim
./build.bash -n .
```

## Run the container

```
cd ~/uuv_ws/src/DAVE/docker/uuvsim
./run.bash -n uuvsim_nvidia
```




Add a few more terminals

```
cd ~/uuv_ws/src/DAVE/docker/uuvsim
./join.bash uuvsim_nvidia
```

## Catkin build within the docker container

```
cd ~/uuv_ws
catkin_make
source devel/setup.bash
```

## Run a test

E.g.,
```
roslaunch uuv_dave uuv_dave.launch
```

