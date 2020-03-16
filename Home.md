Welcome to the DAVE wiki!

Project DAVE provides a "starting point" environment for performing UUV simulations using ROS and Gazebo.  Significantly relying on external repositories, DAVE wraps UUV, arm, and various sensor capabilities together, offering a starting base for your own UUV models.


# Installation

Pages for installing the project for the first time, including system requirements, types of installation (host vs. docker), etc.

## System Requirements
### Hardware
We recommend the following hardware:

* Modern multi-core CPU, e.g. Intel Core i5
* 8Gb or RAM
* Discrete Graphics Card, e.g. Nvidia GTX 650

### Software
In addition to the DAVE repository and its requisite repositories, the following software is required:

* Ubuntu Desktop 18.04 Bionic (64-bit)
* Gazebo 9+
* ROS Melodic

### Peripherals
We recommend a standard joystick controller for testing the UUV and its arm and sensor devices, for example a Logitech F310 ([Walmart](https://www.walmart.com/ip/Logitech-F310-GamePad/16419686)).

### Installation
Project DAVE may be installed directly on your host or run using Docker:

* To install ROS Melodic, Gazebo 9, UUV Simulator and DAVE directly on your host, see [[Installing DAVE]].
* To use Project DAVE through a Docker container, which isolates ROS Melodic, Gazebo 9, and DAVE from the rest of your host, see [[DAVE with Docker]].

# Tutorials

Walk through working examples to learn the structure of the project from working examples.  Includes demonstrations of functionality.

* Teleop retrieval of a rectangular bar from the sea floor using an Oberon 7 arm mounted on a RexROV vehicle.
* [Forward Looking Sonar - Standalone](tutorials/fls_model_standalone.md)

# Concepts

Documentation of high-level explanations and background material, including theories of operation.

# Troubleshooting

# Contributing



