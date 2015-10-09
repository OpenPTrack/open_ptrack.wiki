# OpenPTrack Quick Start Guide Example

We have found it very helpful to keep a document on one of the tracking OpenPTrack computers that has a list, in the appropriate order, of all the commands needed to calibrate and run tracking for a specific OpenPTrack system. 

Below is an example of one of our quick start guides, which has (3) Kinect v2 which are named in the `network_camera.yaml` `kinectv2_left`, `kinectv2_right`, and `kinectv2_center` 

On Master (192.168.100.101):

     roscore

     roslaunch opt_calibration calibration_initializer.launch

Now all all computers in OpenPTrack system including .101:

     roslaunch opt_calibration calibration_initializer.launch