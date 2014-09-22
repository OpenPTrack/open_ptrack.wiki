Intrinsic camera calibration can be performed with [ROS](http://ros.org) package [camera_calibration](
http://wiki.ros.org/camera_calibration).
It requires to move a rigid checkerboard pattern in front of the camera as suggested by the GUI until calibration is complete. The checkerboard has to be moved and inclined in all directions until all GUI bars become green. 
Then, intrinsic parameters can be computed by pressing on the **Calibrate** button and, by pressing **Commit**, all parameters are saved to the `~/.ros/camera_info/` directory in a file named `rgb_<serial>.yaml`, where `<serial>` is the serial number of the camera. This file is loaded whenever the OpenNI camera driver is launched from that computer with attached that camera, in order to use the intrinsic parameters estimated with calibration.

**N.B.:** For some Kinects the driver **cannot read the serial number**: the file created during the calibration is `rgb_00000000000000.yaml`.

### Example of usage

After launching the camera driver (e.g. `roslaunch detection openni.launch`), run in a separate terminal

    rosrun camera_calibration cameracalibrator.py --size 6x5 --square 0.080 image:=/camera/rgb/image_color camera:=/camera/rgb 

where 6x5 is the number of interior vertex points of the checkerboard (N.B. not the number of squares!) in the two dimensions and 0.080 is the dimension of the squares in meters.

For a step-by-step tutorial on performing intrinsic calibration, please refer to this [page](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration).

**N.B.:** In order to avoid singularities in the automatic estimation of checkerboard orientation, use a checkerboard with an **even number** of squares in one direction and an **odd number** of squares in the other direction. 
The more and bigger the squares are, the better will be the calibration.

### Move calibration files to the OpenPTrack folder

After a successful calibration, if the Kinect has a serial number, run

    roslaunch opt_calibration save_camera_info.launch with_serial:="true" serial:=<serial>

to move the calibration file to the OpenPtrack folder `opt_calibration/camera_info/rgb_<serial>.yaml`.

If it is not the case, i.e. the driver is not able to get the serial number, run

    roslaunch opt_calibration save_camera_info.launch with_serial:="false" camera_id:=<camera_id>

In this way the calibration file will be renamed as `rgb_<camera_id>.yaml` and moved to `opt_calibration/camera_info/`.

**N.B.:** `<camera_id>` **must** be the id of the sensor as reported in `camera_network.yaml`.