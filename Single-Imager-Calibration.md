*Before calibrating, make sure that the clocks of all OpenPTrack nodes are synchronized using NTP.*

This guide explains how to calibrate a camera network composed of Microsoft Kinect v1 (XBOX version), Kinect v2, and Mesa Swiss Rangers (type SR4500) and how to perform people tracking in a distributed configuration.

**N.B.:** For person tracking with a single sensor, please see the sensor page (for example, [single Kinect] (https://github.com/OpenPTrack/open_ptrack/wiki/Single-Kinect-(Intrinsic-Calibration)#people-tracking-test-with-one-kinect-and-without-extrinsic-calibration)). Otherwise, instructions for multi-sensor detection follow.

There are two existing models of the Kinect for XBOX:

* 1414: Old firmware; open source drivers can read its serial number.
* 1473: New firmware; open source drivers cannot read its serial number and return a list of zeros. 

**N.B.:** On any one CPU we have found that it is best practice to only to connect (1) Kinect and (1) Swiss Ranger for best performance.

## Single Kinect (Intrinsic Calibration)

This section describes how to intrinsically calibrate a single Kinect v1. This information will be used by the OpenPTrack master to determine distortion of this Kinect v1. This should be done to each Kinect v1 in your OpenPTrack network:

Intrinsic camera calibration of a single Kinect can be performed with [ROS](http://ros.org) package [camera_calibration](
http://wiki.ros.org/camera_calibration).

Calibration requires moving a rigid checkerboard pattern in front of the camera, as suggested by the GUI, until calibration is complete. The checkerboard must be moved and inclined in all directions until all GUI bars become green. Then, intrinsic parameters are computed by pressing the **Calibrate** button. And by pressing **Commit**, all parameters are saved to the `~/.ros/camera_info/` directory in the `rgb_<serial>.yaml` file, where `<serial>` is the serial number of the camera. This file is loaded whenever the OpenNI camera driver is launched from the computer attached to that camera, in order to use the estimated intrinsic parameters.

**N.B.:** For some Kinects, the driver cannot read the serial number. Therefore, the file created during the calibration is `rgb_00000000000000.yaml`.

**N.B. 2:** Intrinsic Calibration is not yet possible with the Mesa Imager. 

### Example of usage:

After launching the camera driver

    roslaunch detection openni.launch

or

    roslaunch detection freenect.launch

depending on which driver your system uses. 

in a separate terminal, run:

    rosrun camera_calibration cameracalibrator.py --size 6x5 --square 0.080 image:=/camera/rgb/image_color camera:=/camera/rgb 

For the above, 6x5 is the number of interior vertex points of the checkerboard (not the number of squares) in the two dimensions, and 0.080 is the dimension (in meters) of the squares.

For a step-by-step tutorial on performing intrinsic calibration, please refer to this [page](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration).

**N.B.:** In order to avoid singularities in the automatic estimation of checkerboard orientation, use a checkerboard with an even number of squares in one direction and an odd number of squares in the other direction. The more numerous and bigger the squares, the better the calibration.

### Move calibration files to the OpenPTrack folder:

After a successful calibration (if the Kinect has a serial number), to move the calibration file to `opt_calibration/camera_info/rgb_<serial>.yaml`, run:

    roslaunch opt_calibration save_camera_info.launch with_serial:="true" serial:=<serial>

If unsuccessful, i.e., the driver does not acquire the serial number, run:

    roslaunch opt_calibration save_camera_info.launch with_serial:="false" camera_id:=<camera_id>

This way, the calibration file will be renamed as `rgb_<camera_id>.yaml` and moved to `opt_calibration/camera_info/`.

**N.B.:** `<camera_id>` must be the ID of the sensor as reported in `camera_network.yaml`.


### People tracking test with one Kinect and without extrinsic calibration:

After intrinsic calibration (above), with a Microsoft Kinect for XBOX360 connnected, run:

    roslaunch tracking detection_and_tracking.launch

Appearing will be an RGB image with people detections surrounded by white rectangles and an ROS visualizer displaying a top view of people centroids.

## Single Swiss Ranger (Intrinsic Calibration)

This section describes how to intrinsically calibrate a single SwissRanger 4500. This information will be used by the OpenPTrack master to determine distortion of this SwissRanger 4500. This should be done to each SwissRanger 4500 in your OpenPTrack network:

Intrinsic camera calibration of a single Swiss Ranger can be performed with [ROS](http://ros.org) package [camera_calibration](http://wiki.ros.org/camera_calibration).

Calibration requires moving a rigid checkerboard pattern in front of the camera, as suggested by the GUI, until calibration is complete. The checkerboard must be moved and inclined in all directions until all GUI bars become green. Then, intrinsic parameters are computed by pressing the **Calibrate** button. And by pressing **Commit**, all parameters are saved to a file and loaded whenever the driver is launched, in order to use the estimated intrinsic parameters.

### Example of usage:

You can perform the calibration by running:

    roslaunch opt_calibration sr4500_calibration.launch device_ip:=192.168.1.31 size:=5x6 square:=0.12 camera_id:=swiss_ranger

For the above:
* `192.168.1.31` is the IP address of the Swiss Ranger.
* `5x6` is the number of interior vertex points of the checkerboard (not the number of squares) in the two dimensions.
* `0.12` is the dimension (in meters) of the squares.
* `swiss_ranger` is the ID of the sensor as reported in `camera_network.yaml`.

After a successful calibration, the calibration file created is `opt_calibration/camera_info/<camera_id>.yaml`.

**N.B.:** In order to avoid singularities in the automatic estimation of checkerboard orientation, use a checkerboard with an even number of squares in one direction and an odd number of squares in the other direction. The more numerous and bigger the squares, the better the calibration.