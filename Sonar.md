We are pulling together several Sonar models:
# UUV FLS
Currently this is embedded to run from the base uuv_simulator reference, [[uuv_simulator reference]].  Run with:

    roslaunch uuv_dave uuv_dave.launch

Example view:

![Example Sonar image](https://github.com/Field-Robotics-Lab/DAVE/blob/master/doc/screenshots/example_sonar.png)

A FLS model stand-alone launcher is also available, [[fls_model_standalone]].  Run with:

    roslaunch fls_gazebo blueview_standalone.launch

and start the image viewer with:

    rqt_image_view

and subscribe to `/depth/image_raw_sonar`.

Example view:

TBD

# GTRI
A GTRI-based sonar model is available in `gtri_based_sonar_gazebo` which was installed as described in [[Installing DAVE]].  Run with:

    roslaunch gtri_based_sonar_gazebo basic.launch

Move the Sonar using the `velocity_control` XTerminal.  Example view:

![example DTRI view](https://github.com/Field-Robotics-Lab/DAVE/blob/master/doc/screenshots/example_gtri_sonar.png)
    