# Install WSL2 at Windows 10

## Check windows version

MS Developers are working to integrate Linux into Windows day by day. The milestone release to run the Dave project at Windows platform using WSL2 is at Windows 10 build 21364 which finally includes GUI support for Linux applications along with GPU accelerations. [Link to official MS blog](https://devblogs.microsoft.com/commandline/the-initial-preview-of-gui-app-support-is-now-available-for-the-windows-subsystem-for-linux-2/)

In order to install Windows 10 build 21364 or higher, you have to enroll in Windows Insider Program and do windows update to obtain the right version of windows. Currently (May 15, 2021), The windows 10 build 21364 is only available for those who enrolled in the Dev Channel of the Windows Insider Program. It's not a stable version but as time goes, it will come down to an official update in order. Dev Channel (edge) -> Beta Channel (More stable) -> Pre-release Channel -> Public release.

run Win Logo + R and type 'winver' to check if windows version is above Build 21364. Otherwise, enroll Windows Insider Program and run windows update.

## Install WSL 2 with Ubuntu 18.04 LTS

[https://docs.microsoft.com/en-us/windows/wsl/install-win10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

If you already have WSL installed, all you need to do is run wsl --update and you’ll be set to use GUI apps.

Recommend using [Windows Terminal](https://www.microsoft.com/ko-kr/p/windows-terminal/9n0dx20hk701?rtc=1) to access Ubuntu in WSL2.

## NVidia driver for WSL

https://developer.nvidia.com/cuda/wsl

## Installation for WSL with GUI support README

https://github.com/microsoft/wslg

## Install Dave project
Thanks to the great design of WSL2 system architecture. When you run Ubuntu 18.04 in WSL2, just follow ordinary [Install Directly on Host](https://github.com/Field-Robotics-Lab/dave/wiki/Install-Directly-on-Host).
- You may be tempted to git clone repositories at windows hosted directories (e.g. /mnt/c/users). DO NOT. it's painfully slow compared to accessing data inside the local folder (e.g. /home/$USER).

## Notes: For Multibeam sonar CUDA Library
Follow https://docs.nvidia.com/cuda/wsl-user-guide/index.html to install CUDA library inside WSL

You may want 'cuda-toolkit-11-1' instead of cuda-toolkit-11-0 in the description.
