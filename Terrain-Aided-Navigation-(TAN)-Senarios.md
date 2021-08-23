# TAN Development support features
Introduces TAN development scenarios using Dave project incorporating various sensors and bathymetry models.

## Table of Contents
<!-- TOC generated with https://github.com/ekalinin/github-markdown-toc -->
<!--
 cat fls_model_standalone.md | ./gh-md-toc -
-->
* [Definitions](#Definitions)
* [Interfaces](#Interfaces)
* [Feature Senarios](#Feature-Senarios)
  * [Inertial Navitation System (Dead Reckoning)](#inertial-navitation-system-dead-reckoning)
  * [Positional Error Reset](#Positional-Error-Reset)
  * [Feature-based Navigation](#Feature-based-Navigation)
  * [Feature Set](#Feature-Set)
  * [Evaluation](#Evaluation)
***


## Definitions
- TAN uses an existing map of the seafloor and estimates the position of the vehicle on the map by matching bathymetry measurements from vehicle sensors with locations on the map with the same altitude (given operation depth). [Ref](https://doi.org/10.1109/AUV50043.2020.9267886)
- TAN is a sensor-based navigation technique that bounds the error growth of dead-reckoning using a map with terrain information, provided that there is enough terrain variability. An obvious advantage of Terrain Based Navigation is the fact that no external aiding signals or devices are required. [Ref](https://doi.org/10.1016/j.oceaneng.2017.04.047)

## Interfaces
![resources](https://docs.google.com/drawings/d/e/2PACX-1vQw6IixHBrj8z209umBjlr__jfWUeddNlnGIzbkpk9CeKo7XlRldaamlnnY-fu6GKDF1dSf3oGDGBWY/pub?w=960&h=720)

## Feature scenarios

### Inertial Navitation System (Dead Reckoning)
#### Utilizing IMU/Pressure Sensors
#### Utilizing DVL Sensor

### Positional Error Reset
#### Utilizing GPS

### Feature-based Navigation
#### Utilizing Multibeam Echosounder for Forward Looking Sonar (FLS) images
#### Utilizing DVL Sensor for Bathymery gradient estimation

### Feature Set
#### Incorporating Bathymetry Model

### Evaluation
#### Extracting vehicle position using Gazebo service call


