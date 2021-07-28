# Enroll in Windows Insider Program (Dev channel) and install WSL2 at Windows

(2021/7/22)
Currently, the dev channel of windows 10 will be installing Windows 11. For some old hardware, windows 11 cannot be installed ([Windows 11 requirement checker](https://github.com/rcmaehl/WhyNotWin11/releases/latest/download/WhyNotWin11.exe)).

You need a discrete GPU and 16GB or more of memory to run things smoothly.

## Check windows version

MS Developers are working to integrate Linux into Windows day by day. The milestone release to run the Dave project at Windows platform using WSL2 is at Windows 10 build 21364 which finally includes GUI support for Linux applications along with GPU accelerations. [Link to official MS blog](https://devblogs.microsoft.com/commandline/the-initial-preview-of-gui-app-support-is-now-available-for-the-windows-subsystem-for-linux-2/)

In order to install Windows 10 build 21364 or higher, you have to enroll in Windows Insider Program and do windows update to obtain the right version of windows. Currently (May 15, 2021), The windows 10 build 21364 is only available for those who enrolled in the Dev Channel of the Windows Insider Program. It's not a stable version but as time goes, it will come down to an official update in order. Dev Channel (edge) -> Beta Channel (More stable) -> Pre-release Channel -> Public release.

run Win Logo + R and type 'winver' to check if windows version is above Build 21364. Otherwise, enroll Windows Insider Program and run windows update.

## Install WSL 2 with Ubuntu 20.04 LTS

[https://docs.microsoft.com/en-us/windows/wsl/install-win10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

If you already have WSL installed, all you need to do is run wsl --update and you’ll be set to use GUI apps.

Recommend using [Windows Terminal](https://www.microsoft.com/ko-kr/p/windows-terminal/9n0dx20hk701?rtc=1) to access Ubuntu in WSL2.

## Graphics driver for WSL

README for WSL OpenGL Support : https://github.com/microsoft/wslg

- [NVIDIA GPU driver for WSL](https://developer.nvidia.com/cuda/wsl)
  - Nvidia docker toolkit
    ```
    distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
    curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
    curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
    curl -s -L https://nvidia.github.io/libnvidia-container/experimental/$distribution/libnvidia-container-experimental.list | sudo tee /etc/apt    /sources.list.d/libnvidia-container-experimental.list
    sudo apt-get update
    sudo apt-get install -y nvidia-docker2
    ```
- [INTEL GPU driver for WSL](https://downloadcenter.intel.com/download/30579/Intel-Graphics-Windows-DCH-Drivers)
- [AMD GPU driver for WSL](https://community.amd.com/t5/radeon-pro-graphics-blog/announcing-amd-support-for-gpu-accelerated-machine-learning/ba-p/414185)



## Install Dave project
Thanks to the great design of WSL2 system architecture. Just follow ordinary instruction
1. **Linux Host** [[Install Directly on Host]]: Instructions to install ROS Melodic, Gazebo 9, UUV Simulator and DAVE directly on your host machine.
1. **Linux Docker** 
   * Noetic/Gaz11: [[noetic_docker]]
   * Melodic/Gaz9: [[dave with Docker]]: Instructions to use Project DAVE through a Docker container, which isolates ROS Melodic, Gazebo 9, and DAVE from the rest of your host.

- You may be tempted to git clone repositories at windows hosted directories (e.g. /mnt/c/users). DO NOT. it's painfully slow compared to accessing data inside the local folder (e.g. /home/$USER).

## Notes: For Multibeam sonar CUDA Library
Follow https://docs.nvidia.com/cuda/wsl-user-guide/index.html to install CUDA library inside WSL

try `nvcc` for installation verification. If not working, add these paths exports at ~/.bashrc
```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

## If you see slow fps,
It's possible that your discrete GPU is not loaded in the WSL.
try run
```bash
sudo apt install mesa-utils
glxinfo | grep OpenGL
```
If you don't see your GPU name at the output, try this
```bash
sudo add-apt-repository ppa:kisak/kisak-mesa
sudo apt-get update && sudo apt dist-upgrade
```
And again, `glxinfo | grep OpenGL`. What you should see is something like this,
```bash
OpenGL vendor string: Microsoft Corporation
OpenGL renderer string: D3D12 (NVIDIA GeForce GTX 1660 Ti)
OpenGL core profile version string: 3.3 (Core Profile) Mesa 21.0.3 - kisak-mesa PPA
```
Reference : https://github.com/microsoft/wslg/issues/86


## Screenshot : Almost 60 fps, pretty comparable to direct Linux host installation

![Picture1](https://user-images.githubusercontent.com/7955120/118142396-4c40f280-b445-11eb-8067-7d28211f9bbf.png)

![Picture2](https://user-images.githubusercontent.com/7955120/118147150-41d52780-b44a-11eb-81a6-1270a7ecfe8c.png)
