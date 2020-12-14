# Introduction
Previous sonar sensor plugins were based on image processing realms by translating each subpixels(point cloud) of the perceived image to resemble sonar sensors with or without sonar equations. Here, we have developed a plugin to consider phase and reberveration physics of the acoustic signals providing raw sonar intensity-range data (the A plot) using the point scattering model.

- Features
   - Physical sonar beam/ray calculation with point scattering model
   - NVIDIA CUDA core GPU parallelization

# Contents
<!-- TOC generated with https://github.com/ekalinin/github-markdown-toc -->
<!--
 cat fls_model_standalone.md | ./gh-md-toc -
-->
* [Background](#background)
   * [Characteristics/fidelity/Features](#Characteristics/fidelity/Features)
* [Requirements](#Requirements)
* [Quickstart](#Quickstart)
  * [Launch Command](#Launch-command)
  * [Configuration](#Configuration)


***

# Background
## Characteristics/fidelity/Features
### Acoustics characteristics based on sonar equation (SNR = SL-2TL-(NL-DI)+TS)
Sonar equations do not consider phase, reverberations between rays
- **Source level (SL)** : predefined by sonar specification
- **Transmission Loss (TL)** : path,  absorption coefficient with ocean (temp, depth)
  Currently, typical 0.0354 dB/m constant used, with straight-line path (=distance)
- **Noise Level (NL)** : Ocean dependent, (maybe some statistics models exists). Currently, Gaussian noise used.
- **Directivity index (DI)** : Sonar transducer specification
  For our purpose, having sonar resolution from the catalogue provides enough information considering typical characteristics of far-field directivity. Currently, half power width of sinc function used..
- **Target strength (TS)** : Object material, incident angle dependent. Currently, 1E-4 reflectivity constant used.

### Higher fidelity acoustics characteristics
- **Phase, reverberations (Implemented)** : For high frequency, phase overlaps and reverberations of reflected signals would be important  which is the case for the sonars (currently, operation frequency 900 kHz). 
- **Transmission paths** : Transmission paths are not straight-line (=distance). The bellhop model can be discussed. This can matter in far-field searching/mission planning. 
- **Target strength, Surface/Bottom loss** : Material, incident angle dependent target strength can be used for different objects. Obtainig correct coefficients is difficult requring calculation of reflection/transmission between layers.

### Plugin diagram
![image](https://user-images.githubusercontent.com/7955120/98117980-d421cf00-1eed-11eb-90b5-565705c69909.png)


***

# Requirements
This plugin demands high computation costs. GPU parallelization is used with Nvidia CUDA Library. Discrete NVIDIA Graphics card is required.
## Install CUDA Library
**Option 1**. Install CUDA on the host machine (I installed latest version CUDA 11 [download link](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=debnetwork))

**Option 2**. Use docker file located at `nps_uw_sensor_gazebo/docker` which includes CUDA installation ([reference](https://github.com/Field-Robotics-Lab/dave/wiki/dave-with-Docker)). The docker file at this PR builds `nps_uw_sensors_nvidia_cuda` docker image instead of `dave_nvidia` from dave project.

- build the docker image
```
cd ~/uuv_ws/src/nps_uw_sensors_gazebo/docker/
./build.bash .
```
- Run the container
```
cd ~/uuv_ws/src/nps_uw_sensors_gazebo/docker/
./run.bash nps_uw_sensors_nvidia_cuda
cd ~/uuv_ws
catkin_make
source devel/setup.bash
```
- Join the container from another terminal
```
cd ~/uuv_ws/src/nps_uw_sensors_gazebo/docker/
./join.bash nps_uw_sensors_nvidia_cuda
source ~/uuv_ws/devel/setup.bash
```


***


# Quickstart
## Launch command
```bash
roslaunch nps_uw_sensors_gazebo sonar_tank_blueview_p900.launch verbose:=true
```
![image](https://user-images.githubusercontent.com/7955120/101358630-77e00f80-38de-11eb-8f33-0e65199eb8b3.png)

## Configuration
### Viewport properties
Depth camera configuration, FOV, Clip, nBeams, nRays

### Sonar properties
Sonar Freq, Bandwidth, Soundspeed, Source Level

### Plugin properties
Ray skips, Max distance, writeLog/intrval, DebugFlag, Publishing topic names

### ROS Interface 