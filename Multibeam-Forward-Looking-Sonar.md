# Introduction
Previous sonar sensor plugins were based on image processing realms by translating each subpixel (point cloud) of the perceived image to resemble sonar sensors with or without sonar equations ([Detailed Review for the previous method](https://github.com/Field-Robotics-Lab/dave/wiki/image_sonar_description). Here, we have developed a plugin to consider phase and reberveration physics of the acoustic signals providing raw sonar intensity-range data (the A-plot) using the point scattering model.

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
  * [Benchmraks](#benchmarks)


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
![image](https://user-images.githubusercontent.com/7955120/102045341-27a40880-3e1c-11eb-86c4-e8aea3fdbf57.png)


***

# Requirements
This plugin demands high computation costs. GPU parallelization is used with Nvidia CUDA Library. Discrete NVIDIA Graphics card is required.
## Install CUDA Library
**Option 1**. Install CUDA on the host machine (I installed latest version CUDA 11 [download link](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=debnetwork))

**Option 2**. Use docker file located at `nps_uw_sensor_gazebo/docker` which includes CUDA installation ([reference](https://github.com/Field-Robotics-Lab/dave/wiki/dave-with-Docker)). The docker file at this PR builds `nps_uw_sensors_nvidia_cuda` docker image instead of `dave_nvidia` from dave project.

- build the docker image
```bash
cd ~/uuv_ws/src/nps_uw_sensors_gazebo/docker/
./build.bash .
```
- Run the container
```bash
cd ~/uuv_ws/src/nps_uw_sensors_gazebo/docker/
./run.bash nps_uw_sensors_nvidia_cuda
cd ~/uuv_ws
catkin_make
source devel/setup.bash
```
- Join the container from another terminal
```bash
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

## Configuration
Parameters for the sonar is configured at each `model.sdf` file.
### [Viewport properties](https://github.com/Field-Robotics-Lab/nps_uw_sensors_gazebo/blob/b058019600ad696153418e2570c0e86a622c50aa/models/blueview_p900/model.sdf#L32-L56)
Viewport of the sonar is defined using depth camera parameters configuration including FOV, Clip(Range), nBeams, nRays
- Field of view (FOV)
```xml
<horizontal_fov>1.57079632679</horizontal_fov>
```
- Range (clip)
```
<clip>
  <near>02</near> <!-- optimal 2m-60m -->
  <far>60</far>
</clip>
```
- nBeams (width), nRays (height)
```
<image>
  <width>512</width>
  <height>114</height>
</image>
```

### [Sonar properties](https://github.com/Field-Robotics-Lab/nps_uw_sensors_gazebo/blob/b058019600ad696153418e2570c0e86a622c50aa/models/blueview_p900/model.sdf#L59-L63)
Parameters for sonar calculation are defined also at the `model.sdf` file including Sonar Freq, Bandwidth, Soundspeed, Source Level.
```xml
<sonarFreq>900e3</sonarFreq>
<bandwidth>29.9e3</bandwidth>
<soundSpeed>1500</soundSpeed>
<sourceLevel>220</sourceLevel>
<maxDistance>10</maxDistance>
```

### [Plugin properties](https://github.com/Field-Robotics-Lab/nps_uw_sensors_gazebo/blob/b058019600ad696153418e2570c0e86a622c50aa/models/blueview_p900/model.sdf#L63-L79)
Calculation settings including Ray skips, Max distance, writeLog/interval, DebugFlag, Publishing topic names can be changed.
- `maxDistance`: Defines max distance of the targets which also defines the length of the signal for each beam. Ideally, it should match with the `clip` parameter of the depth camera properties. 
- `ray skips`: Used to reduce calculation time to jump rays to calculate. A total number of rays for each beam is defined at the `height` parameter of the depth camera properties. 
- `writeLog` Flag : if on, raw data is saved as `csv` file at `/tmp/` with the rate of `writeFrameInterval`
- `debugFlag` Flag : if on, the calculation time for each frame is printed at the console.
```xml
<maxDistance>10</maxDistance>
<raySkips>10</raySkips>
<writeLog>false</writeLog>
<debugFlag>false</debugFlag>
<writeFrameInterval>5</writeFrameInterval>
<!-- This name is prepended to ROS topics -->
<cameraName>blueview_p900</cameraName>
<!-- ROS publication topics -->
<imageTopicName>image_raw</imageTopicName>
<cameraInfoTopicName>image_raw/camera_info</cameraInfoTopicName>
<pointCloudTopicName>point_cloud</pointCloudTopicName>
<depthImageTopicName>image_depth</depthImageTopicName>
<depthImageCameraInfoTopicName>image_depth/camera_info</depthImageCameraInfoTopicName>
<sonarImageRawTopicName>sonar_image_raw</sonarImageRawTopicName>
<sonarImageTopicName>sonar_image</sonarImageTopicName>
<frameName>forward_sonar_optical_link</frameName>
```

## Benchmarks
[[/screenshots_fls_v1/p900_tank.png]]
### Image results
#### Live view capture plotted using `rqt_image_view` defined at [Launch file](https://github.com/Field-Robotics-Lab/nps_uw_sensors_gazebo/blob/gpu_sonar_re/launch/sonar_tank_blueview_p900.launch)
![image](https://user-images.githubusercontent.com/7955120/102041571-24584f00-3e13-11eb-9370-540f1af71d7b.png)
#### Exported data visualized with [MATLAB script](https://github.com/Field-Robotics-Lab/nps_uw_sensors_gazebo/blob/gpu_sonar_re/scripts/plotRawData.m)
![image](https://user-images.githubusercontent.com/7955120/101358630-77e00f80-38de-11eb-8f33-0e65199eb8b3.png)

### Computation time benchmark results
-  at workstation (i9-9900K 3.6GHz, Nvidia GeForce RTX 2080Ti)
- 10 Hz achievable with Ray and Range reduced

|   512 Beams  |  Refresh  <br>  Rate [Hz]    | Total  <br>  Time [s]|  Core | Sum | Corr | FFT  |
|-------------------|--------------|-----------|------------|-----|-----|-----|
| **Full Calculation** <br> 60 m Range <br> 114 Rays      | **0.5 Hz** | 1.7 s | 0.3 | 1.26 | 0.05 | 0.03 |
| **Ray Reduced**  <br> 60 m Range <br> 11 Rays          | **3.0 Hz** | 0.27 s | 0.02 | 0.16 | 0.05 | 0.03 |
| **Ray/Range Reduced**  <br> 10 m Range <br> 11 Rays | **10 Hz** | 0.06 s | 0.00 | 0.04 | 0.01 | 0.00 |