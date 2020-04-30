**Note: This page is evolving.**
# Sonar from Ray
The Gazebo Ray sensor `sensors/RaySensor.cc` takes horizontal and vertical scan bounds, range bounds, and parameters for applying signal noise, see `<ray>`.
**Note: this Sonar from Ray approach may not be chosen.  Please see Gazebo SonarSensor, below, instead.**

We could model Sonar from lidar rays as shown here, but we may prefer to work with Gazebo's existing SonarSensor, described below in Gazebo SonarSensor.

The Gazebo Ray sensor `sensors/RaySensor.cc` takes horizontal and vertical scan bounds, range bounds, and parameters for applying signal noise, see `<ray>`.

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
Gazebo provides more sensors than ROS has Gazebo plugins for.  Here is a list of Gazebo sensors taken from Gazebo's `sensors` source code directory:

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

For ROS sensors, see https://github.com/ros-simulation/gazebo_ros_pkgs/tree/kinetic-devel/gazebo_plugins/include/gazebo_plugins.

Notes:

* The Gazebo 9 API is available here: http://gazebosim.org/api.html (Gazebo 11 API is not available?)
* Gazebo source code is available here: http://gazebosim.org/download.  Sensors are under `gazebo/sensors`.
* Gazebo includes `SonarSensor`.  Side note: Gazebo also includes `MagnetometerSensor`.

# Gazebo SonarSensor
The Gazebo Sonar sensor, `sensors/SonarSensor.cc`, uses configuration parameters that define the shape of the Sonar cone, see `<sonar>` under http://sdformat.org/spec?ver=1.7&elem=sensor.  Specifically:

* `min`: The minimum range of the Sonar cone.
* `max`: The maximum range of the Sonar cone.
* `radius`: The radius of the cone at maximum range.
* `geometry`: The Sonar collision shape, currently: `cone` or `sphere`.  Shape is a `physics::MeshShape`.  This shape is used to generate the Sonar contact information.

The Gazebo SonarSensor works by defining a mesh collision object (cone) to collide against.  Range is determined by looping through points of contact with this cone and returning the shortest length as `range`.  The Gazebo SonarSensor additionally tracks the location of the contact relative to sensor origin as `Vector3d contact`, which could assist in calculating beam intensity, but this value is not available at the sensor's interface.

Here are strengths of Gazebo Sonar vs. Gazebo Ray:

* The Sonar model excels because it identifies reflections based on actual mesh shapes rather than projecting out a set of rays and finding the range of the closest ray.
* Unless modified, the Sonar model does not offer a power value.  The Ray model returns power based on the target object's laser_retro value.  

Here are some possibilities for working with the Gazebo Sonar model:

1) Create a `nps_gazebo_ros_sonar` plugin so we can examine existing performance of the Gazebo Sonar modeler configured to detect using a cone shape.  We may then want to perform a "sweep" to return multiple range values across a horizontal angular sweep.
1) Change the shape of the cone to model the physical 3 dB loss boundary.  This shape could include lobes.
1) Add an Intensity measure.  Intensity can be the count of collisions or the angular span across which collisions happen.  Intensity can even be bucketed by distance and weighted.  For example a Sonar response might consist of an array of 100 intensity values for 100 buckets from min range to max range, where the intensity is weighted on the number of collision points and the angle of incident of the collisions.

Step (1) requires a new Gazebo ROS plugin, which should be relatively easy.  We can use the existing `sensor_msgs/Range` topic for measuring one point instead of a sweep array.  If we use "sweep" then we will need to implement sweep range in the plugin and create a new message or overload `sensor_msgs/LaserScan`.
Step (2) involves changing the shape of the mesh object in the Gazebo sensor to match Sonar radiation characteristics.
Step (3) requires changing the iteration loop in `UpdateImpl` in the Gazebo sensor to track intensity values.
