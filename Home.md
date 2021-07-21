# Project `dave`

Dave is a simulation environment to support the rapid testing and evaluation of underwater robotic solutions, specifically underwater vehicles (AUVs/UUVs) operating autonomously and completing missions that involve autonomous maniputlation.  The environment is built upon existing ROS and Gazebo infrastructure, particularly the [UUV Simulator](https://github.com/uuvsimulator/) and WHOI's [ds_sim](https://bitbucket.org/whoidsl/ds_sim/src/master/).

For quick starts we recommend the following options:

* For a high-level overview, see the release highlight videos:
    * [Release 2.0.0 Highlight Video, September 2020](https://vimeo.com/462024036)
        * Narrated version of the [Electrical Mating](https://vimeo.com/463124725) demonstration.
    * [Release 1.0.0 Highlight Video, June 2020](https://vimeo.com/426414758).
* For an overview of what is included in the most recent release, see the [Changelog](https://github.com/Field-Robotics-Lab/dave/blob/master/Changelog.md)
* To review the project plans and priorities for future development efforts, review the [Dave Roadmap](roadmap) and consider submitting an issue or pull request.
* To try the simulation, follow the [Installation Tutorial](Installation).

## Project Objective 

The objective of the project is to provide the following capabilities:

* Visual, physical and (hydro)dynamic models of common vehicle, manipulator and sensor elements.
* Simulation of sensing specific to underwater robotics including perception (e.g., sonar, underwater lidar and optical imaging) and navigation (e.g., DVL and USBL). 
* Parameterized representations of the ocean environment including seafloor bathymetry and ocean currents.

These capabilities will enable support the development of autonomous systems capable of multi-phase underwater missions over large time and space scales.

## Project Roadmap and Contributing

* Release 1.0 - June 2020. First release to illustrate capabilities, adding critical sensor and manipulation capabilities and demonstrations to collect community feedback.  See [dave repository changelog](https://github.com/Field-Robotics-Lab/dave/blob/master/Changelog.md) for details.
* Release 2.0 - September 2020. Additional contribution as outlined in the [Dave Roadmap](roadmap), incorporating community feedback on development priorities.

We welcome contributions from the robotics community. We are particularly interested in contributions that address the priorities from the [Dave Roadmap](roadmap).  To contribute, please submit an issue or a pull request.

### Community Supported Features
In addition to our officially supported, core features, Dave also includes a number of features that are supported exclusively by community members. Click here for the current list of [community supported features](Community-Supported-Features). Community supported features are distinguished from core features as follows:
* We do not test the functionality of community supported features, except to verify that they do not break officially supported components.
* Bugs and feature requests relevant to community supported features will also be addressed by community contributors.
* When possible, pull requests pertaining to community supported features should be reviewed by the original contributors. (The Dave Team will still review to ensure that the PR does not break any core features).

Our intent in including these features is to allow us to accept a greater variety of contributions and feature requests with minimal delay. Further, as resources become available, we hope we will be able to adopt some of our community supported features into the officially supported core.

## Tutorials

Step-by-step guides to illustrate how-to accomplish certain tasks.

* [Dave Simulator Installation](Installation): Pages for installing the project for the first time, including system requirements and two installation options ([host-based](Install-Directly-on-Host) vs. [installation with Docker](Dave-with-Docker)).
* [[Swapping-out-the-Oberon7-arm-with-another-manipulator]]: Tutorial demonstrating how to swap out the oberon7 arm for another custom made arm.
* [[New-Underwater-Vehicle]]: Given a visual and dynamic model of an underwater vehicle, how to instantiate the model in Gazebo.
* Sensor Tutorials:
    * [USBL Tutorial](usbl_tutorial)

# Demonstrations
Working examples of simulation capabilities intended demonstrate specific elements of the project. These are less verbose than tutorials.


## Models

* Vehicle Models: Visual and physical models of existing vehicle platforms.  
    * [Dave ROV Models](vehicle_examples): Custom ROV's
    * [Dave Glider Models](Glider-Models): Underwater and wave glider model examples.
    * [UUV Simulator Models](uuv_sim_vehicles): ROV and AUV models from UUV Simulator project.
* [Manipulator-Models](Manipulator-Models)

## Perception and Sensing

* [Multibeam Forward Looking Sonar](Multibeam-Forward-Looking-Sonar)
* [Doppler Velocity Logger Examples](whn_dvl_examples)
    * [DVL Water Tracking and Current Profiling](DVL-Water-Tracking)
    * [DVL Seabed Gradient Estimation](DVL-Seabed-Gradient)
## Manipulation

* [Electrical Mating Plugin](Electrical-Plug-Mating-Plugin): Youssef's GSoC demo of a custom plugin to implement the subsea mating of an electrical connector.  The plugin implements constraints on alignment and forces necessary to complete the manipulation.
* [BOP panel manipulation mission](BOP-Panel-Manipulation-Mission): Implementing the blowout preventer panel example from the UUV Simulator.
* [Manipulation force feedback](Manipulator-Force-Feedback): First implementation of joint-based force feedback to enhance perception. 
* [Retrieving a bar from the seafloor](Teleop-Bar-Retrieval): Coordinated telecoperation of vehicle and manipulator.

## Environmental Modeling 
* [Ocean Current Models](Ocean-Current):  A plugin for constant/stratified ocean current with Gauss-Markov model definitions.
* [Bathymetry generation and auto spawning](Bathymetry-Integration): A plugin that automatically spawns and removes bathymetry grids converted preliminarily from NOAA data.
* [Simple Occlusion](Occlusion): A simple example of bottom occlusion due to silt or object occlusion due to marine growth.


# Descriptions
Descriptions of how things work, how certain aspects of the project are implemented (descriptions of the methods and techniques used by developer) or results of reverse engineering existing implementations.  May include recommendations for further work and improvements.

* UUV Simulator [Image Sonar](image_sonar_description): Description of foward looking sonar implementation.
* UUV Simulator [Doppler Velocity Loggers](dvl_description): Description of UUV Simulator and WHOI DSL environment DVL plugin implementations.


# Notes and Sandboxes

* [Working notes for UUV Simulator](Notes).
* [UUV Simulator Reference](uuv_simulator_reference)
* [Working notes for Sonar sensors](Sonar-Notes).






