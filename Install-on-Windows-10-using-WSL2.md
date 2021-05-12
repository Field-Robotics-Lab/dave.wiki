# 1. Install WSL2 at Windows 10

## Check windows version

MS Developers are working to integrate Linux into Windows day by day. The milestone release to run the Dave project at Windows platform using WSL2 is at Windows 10 build 21364 which finally includes GUI support for Linux applications along with GPU accelerations. [Link to official MS blog](https://devblogs.microsoft.com/commandline/the-initial-preview-of-gui-app-support-is-now-available-for-the-windows-subsystem-for-linux-2/)

In order to install Windows 10 build 21364 or higher, you have to enroll in Windows Insider Program and do windows update to obtain the right version of windows. Currently (May 15, 2021), The windows 10 build 21364 is only available for those who enrolled in the Dev Channel of the Windows Insider Program. It's not a stable version but as time goes, it will come down to an official update in order. Dev Channel (edge) -> Beta Channel (More stable) -> Pre-release Channel -> Public release.

run Win Logo + R and type 'winver' to check if windows version is above Build 21364. Otherwise, enroll Windows Insider Program and run windows update.

## Install WSL 2 with Ubuntu 18.04 LTS

[https://docs.microsoft.com/en-us/windows/wsl/install-win10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

If you already have WSL installed, all you need to do is run wsl --update and you’ll be set to use GUI apps.

# 2. Install ROS Melodic - Gazebo 9

## Install Dependencies

```bash
sudo apt update
sudo apt install -y build-essential apt-transport-https cppcheck curl cmake lsb-release git python3-dbg python3-pip python3-venv ruby software-properties-common wget libeigen3-dev pkg-config protobuf-compiler qtbase5-dev libgles2-mesa-dev
```

## Install ROS Melodic

- Install ROS Melodic per [https://wiki.ros.org/melodic/Installation/Ubuntu](https://wiki.ros.org/melodic/Installation/Ubuntu). Specifically:

    Install sources list, keys, ROS Melodic, initialize rosdep:

    ```bash
    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
    sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
    sudo apt update
    sudo apt install ros-melodic-desktop-full
    sudo apt install ros-melodic-velodyne-gazebo-plugins python-rosdep
    sudo rosdep init
    rosdep update
    ```

    and set up `.bashrc` for working with ROS Melodic:

    ```
    source /opt/ros/melodic/setup.bash
    ```

## Install Other ROS Dependencies

```
sudo apt install ros-melodic-rqt-robot-plugins ros-melodic-effort-controllers ros-melodic-joy ros-melodic-teleop-twist-joy ros-melodic-teleop-twist-keyboard ros-melodic-teleop-tools ros-melodic-joy-teleop ros-melodic-key-teleop ros-melodic-geographic-info ros-melodic-move-base ros-melodic-robot-localization ros-melodic-robot-state-publisher ros-melodic-xacro ros-melodic-rqt ros-melodic-rqt-common-plugins
sudo apt upgrade libignition-math2
```

Note that the manipulator arm requires the `ros-melodic-effort_controllers`

## Install Gazebo 9

Currently Project DAVE is specific to the latest Gazebo 9 release from the OSRF repositories (as of 9/6/2020, Gazebo 9.14.0).

### Step-by-step

```bash
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget https://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
sudo apt-get update
sudo apt-get install gazebo9 libgazebo9-dev
```

### Verify gazebo version

Verify that a supported version of gazebo is installed with

```bash
gazebo --version
```

which should yield something like...

```bash
Gazebo multi-robot simulator, version 9.14.0
```

# 3. Install VcXsrv for GUI

## Install VcXsrv

Download and install VcXsrv from [https://sourceforge.net/projects/vcxsrv/](https://sourceforge.net/projects/vcxsrv/)

## Set-up VcXsrv

Launch Xlaunch to set-up VcXsrv.

On 'Extra settings', add '-ac' at extra settings and select 'Disable access control' and disable 'Native opengl'.

## Link ROS with VcXsrv

add followings on .bashrc

```bash
export LIBGL_ALWAYS_INDIRECT=0
export ROS_HOSTNAME=localhost
```

# 4. Install dave project

## Clone repositories

```bash
mkdir -p ~/uuv_ws/src
cd ~/uuv_ws/src
git clone https://github.com/Field-Robotics-Lab/dave.git
git clone https://github.com/Field-Robotics-Lab/gtri_based_sonar.git
git clone https://github.com/Field-Robotics-Lab/nps_uw_sensors_gazebo.git
git clone https://github.com/uuvsimulator/uuv_simulator.git
git clone https://github.com/uuvsimulator/rexrov2.git
git clone https://github.com/uuvsimulator/uuv_manipulators.git
git clone https://github.com/uuvsimulator/eca_a9.gitgit clone https://bitbucket.org/whoidsl/ds_sim.git
git clone https://bitbucket.org/whoidsl/ds_msgs.git
```

## Build

```bash
cd ~/uuv_ws
catkin_make
source ~/uuv_ws/devel/setup.bash
```

Also, put source ~/uuv_ws/devel/setup.bash in your .bashrc file.

## Test

```bash
roslaunch uuv_dave uuv_dave.launch
```