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