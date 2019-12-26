Welcome to the DAVE wiki!

Project DAVE provides a "starting point" environment for performing UUV simulations using ROS and Gazebo.  Significantly relying on external repositories, DAVE wraps together existing capabilities and research into a tutorial format, offering a starting base for your own UUV models.  DAVE includes a UUV body, a manipulator arm, and a variety of sensors.

# System Requirements
## Hardware
For performance, we recommend the following hardware:

* Modern multi-core CPU, e.g. Intel Core i5
* 8Gb or RAM
* Discrete Graphics Card, e.g. Nvidia GTX 650

## Software
In addition to DAVE and requisite repositories, the following software is required:

* Ubuntu Desktop 18.04 Bionic (64-bit)
* Gazebo 9+
* ROS Melodic

## Peripherals
We recommend a standard joystick controller for testing the UUV and its arm and sensor devices, for example a Logitech F310 ([Walmart](https://www.walmart.com/ip/Logitech-F310-GamePad/16419686)).

# Setup


# Download
DAVE works with other components.  Download DAVE in workspace `uuv_ws` where other components may also be downloaded adjacent to DAVE:

    mkdir -p ~/uuv_ws/src
    cd ~/uuv_ws/src
    git clone https://github.com/Field-Robotics-Lab/DAVE

Developers that have RSA keys installed may prefer to clone using `git clone git@github.com:Field-Robotics-Lab/DAVE.git`.
