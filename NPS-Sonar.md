**Note: This page is evolving.**
# Sonar from Ray
We could model Sonar from lidar rays as shown here, but we may prefer to work with Gazebo's existing SonarSensor, described below in Gazebo SonarSensor.

**Note: this approach may not be chosen.  Please see Gazebo SonarSensor, below, instead.**

The NPS Sonar plugin, `nps_gazebo_ros_sonar`, returns a list of Sonar (range, intensity) tuples.  Internally, this works by calculating lidar points across a horizontal and vertical span covering the Sonar region and applying math on that to present a sweep of Sonar data, specifically, a list of Sonar tuples.

In the first draft:

* The Sonar output is of type `sensor_msgs/LaserScan` and has exactly one element in it.  We use this message type because it already exists and it is closest to what we need.  A new type such as "SonarPoint" may be more concise.  We cannot use type `sensor_msgs/Range` because although it has range, it lacks the intensity field.
* The Sonar output is calculated from an array of horizontal and vertical lidar range and retro values.  The code for accessing this array is based on how `gazebo_ros_block_laser` accesses LaserShape when it generates its point cloud.
* The Sonar distance property is the average of the distances.
* The Sonar intensity property is from factors including:
  * Beam pattern (based on axially symmetric function of angle away from Sonar center).
  * The incident angle on the target.
  * The retro reflectivity of the target.
* The Sonar intensity value is calculated from the intensities of the lidar rays, collectively.  The lidar rays used might be the set of rays within the beam pattern where the power loss is no more than 3 dB.

# Gazebo and ROS
Gazebo provides many sensors.  Here is a list from its source code directory:

    AltimeterSensor         ImuSensor                SensorManager
    AltimeterSensor_TEST    ImuSensor_TEST           SensorManager_TEST
    CameraSensor            LogicalCameraSensor      SensorsIface
    CameraSensor_TEST       MagnetometerSensor       Sensor_TEST
    ContactSensor           MagnetometerSensor_TEST  SensorTypes
    DepthCameraSensor       MultiCameraSensor        SonarSensor
    DepthCameraSensor_TEST  Noise                    SonarSensor_TEST
    ForceTorqueSensor       Noise_TEST               WideAngleCameraSensor
    ForceTorqueSensor_TEST  RaySensor                WirelessReceiver
    GaussianNoiseModel      RaySensor_TEST           WirelessReceiver_TEST
    GpsSensor               RFIDSensor               WirelessTransceiver
    GpsSensor_TEST          RFIDTag                  WirelessTransmitter
    GpuRaySensor            Sensor                   WirelessTransmitter_TEST
    GpuRaySensor_TEST       SensorFactory

Of significance, Gazebo provides SonarSensor and MagnetometerSensor.

ROS provides plugins for interfacing with many but not all of these sensors, see https://github.com/ros-simulation/gazebo_ros_pkgs/tree/kinetic-devel/gazebo_plugins/include/gazebo_plugins.

Notes:

* The Gazebo 9 API is available here: Gazebo 11 API is not available?: http://gazebosim.org/api.html.
* Here is a list of Gazebo sensors: http://osrf-distributions.s3.amazonaws.com/gazebo/api/1.9.1/classgazebo_1_1sensors_1_1Sensor.html.
* Gazebo source code is available here: http://gazebosim.org/download.  Sensors are under `gazebo/sensors`.
* Gazebo includes `SonarSensor` and `MagnetometerSensor`.

# Gazebo SonarSensor
The Gazebo Sonar sensor uses configuration parameters that define the shape of the Sonar cone, see `<sonar>` under http://sdformat.org/spec?ver=1.7&elem=sensor.  Specifically:

* `min`: The minimum range of the Sonar cone.
* `max`: The maximum range of the Sonar cone.
* `radius`: The radius of the cone at maximum range.
* `geometry`: The Sonar collision shape, currently: `cone` or `sphere`.
