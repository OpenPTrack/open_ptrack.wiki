### Kinect doesn't start

The openptrack installer pulls down the latest drivers for the kinect - both openni and freenect. On rare occasions, these drivers do not work. If neither sensor loads, it may be necessary to do the following:

add the following lines to /lib/udev/rules.d/40-libopenni-sensor-primesense0.rules

    #--avin mod--Kinect
    SUBSYSTEM=="usb", ATTR{idProduct}=="02ae", ATTR{idVendor}=="045e", MODE:="0666", OWNER:="root", GROUP:="video" 
    SUBSYSTEM=="usb", ATTR{idProduct}=="02ad", ATTR{idVendor}=="045e", MODE:="0666", OWNER:="root", GROUP:="audio" 
    SUBSYSTEM=="usb", ATTR{idProduct}=="02b0", ATTR{idVendor}=="045e", MODE:="0666", OWNER:="root", GROUP:="video" 
    SUBSYSTEM=="usb", ATTR{idProduct}=="02be", ATTR{idVendor}=="045e", MODE:="0666", OWNER:="root", GROUP:="audio" 
    SUBSYSTEM=="usb", ATTR{idProduct}=="02bf", ATTR{idVendor}=="045e", MODE:="0666", OWNER:="root", GROUP:="video" 
    SUBSYSTEM=="usb", ATTR{idProduct}=="02c2", ATTR{idVendor}=="045e", MODE:="0666", OWNER:="root", GROUP:="video" `

Then change the $KINECT_DRIVER system variable to freenect, since openni is not working yet. So, open the .bashrc file in your home directory and make sure it says: KINECT_DRIVER=freenect

source ~/.bashrc and restart detection ! 

### Poor Detection 

Whether there are too many (non-person) detections or not enough, the first step is to calibrate the thresholds for detection. This must be done per-node, and recommended per-class of sensor (e.g., just Kinects, then just Mesa Imagers, then just Stereo Cameras).

The most significant parameter is `min_confidence_initialization` (for both tracker and detection):

    tracking/conf/tracker_multicamera.yaml: min_confidence_initialization: 4.0
    detection/conf/ground_based_people_detector.yaml:ground_based_people_detection_min_confidence -1.75
    detection/conf/haar_disp_ada_detector.yaml:haar_disp_ada_min_confidence = 2.0

**N.B.:** Each sensor may need its own thresholds based on the installation: angle, lighting, interference from other Kinects, etc. 

It may help to see each sensor’s detection individually. To inspect each sensor:

    rostopic hz /<camera_name>/ground_based_people_detector_<camera_name>/detections

### Poor Calibration

* The checkerboard should be rigid, or transformations between cameras may be estimated incorrectly.
* The checkerboard should have an even number of squares in one direction and an odd number of squares in the other direction, or the checkerboard position may be flipped by the algorithm.

### Significant `doubling` (two IDs for one person)

This problem is increasingly rare, but can still occur. It can be caused, in part, by a non-perfect result of calibration and, in part, by the Kinect's non-perfect depth estimation. The error in depth estimation increases quadratically with the distance from the sensor (as for stereo cameras). Thus, doubling occurs when detections are far from one (or more) of the cameras. There are two ways to fix this.

First, one can simply clip the offending sensor and not let it detect past the range of good detections. 

[edit]

Second, one can tune the Kalman filter so that it takes those detections as belonging to the same person, even if that person is not that close.

     tracking/conf/tracker_multicamera.yaml: 
     - increase 'acceleration_variance' to something like 200 or 500
     - decrease 'gate_distance_probability' to something like 0.9

These values depend on your particular scenario, thus it is difficult to tell the best value. Also because changing these parameters this way could have the side effect that people close to each other are merged to the same track. Hopefully you won't have to do this ! but just in case... 

### Kinect Serial Numbers

there is an issue with the openni driver - result depends on kinect model. 

if dmesg reports all zeroes for kinect camera, then you have to follow ‘no serial’ calibration and are limited to one kinect per node. 

however if dmesg returns a serial - great ! you can have N cameras per node 

however - still limited only by cpu and USB bus - one Kinect per 2.0 bus!

Ideally you want all serial #s, no error - yet sometimes you need to get fancy, see ‘hybrid kinect’

note the you don’t have to do intrinsic calibration just to get the serial #s - they’re visible in dmesg / syslog when you plug the cameras in.


### Hybrid Kinects

For a ‘hybrid’ install - that is, a network with both model 1414 and 1473 (i.e., with kinects that give valid serial #s (visible in dmesg), and those that show 00000 (an error)), note there is some manual editing involved:

First, setup calibration normally. Set up camera_network.yaml to your network, ie - 

    num_cameras: 5
    camera0_id: "A00365819196040A"	#normal serial 
    camera1_id: "B00363711241052B"	#normal serial
    camera2_id: "Kinect2"			#no serial 
    ...
    calibration_with_serials:	true

then run 

    roslaunch opt_calibration calibration_initializer.launch

then before launching calibration, change one line in the file opt_calibration_master.launch:
( in ~/workspace/ros/catkin/src/open_ptrack/opt_calibration/launch) 

    <param name="calibration_with_serials" value="false" />

set to true, if it’s not already. 

also, before launching the sensor_KinectX.launch (or anything without serial) first remove line 9:

    <arg name="device_id" value="$(arg camera_id)" />


then, launch, and calibrate per normal.  

    roslaunch opt_calibration opt_calibration_master.launch
    launch all sensors... etc

after calibration is saved, inspect every detection_node launch file - 

if it’s a kinect with serial, make sure it is:

    <include file="$(find detection)/launch/detector_serial.launch">

if it’s a kinect without serial, make sure it is: 

    <include file="$(find detection)/launch/detector_with_name.launch">

then launch detection per normal.

### Mesa Imager 

they often forget themselves and/or it’s hard to find IP. 
if you don’t know the IP, but you do know the subnet, do 

    sudo nmap -v -sP 192.168.1.0/24

and you’ll see something like
    Nmap scan report for 192.168.1.40 [host down]
    Nmap scan report for 192.168.1.41 [host down]
    Nmap scan report for 192.168.1.42
    Host is up (0.00028s latency).
    MAC Address: 00:1C:8D:00:0B:53 (Mesa Imaging)

Note the mesa is far tricker to calibrate in a camera network than kinects, due to the low spatial resolution of it’s ‘RGB’ image.

if they're unresponsive, they need to be set to default IP:

    unplug power
    unplug ethernet
    plug in power
    wait 45 seconds
    plug in ethernet

should reset to .42

### Camera Obstruction
[edit]
About the tests from 'low' cameras, I have the feeling that the problem is related to the fact that you are using the SwissRanger and you have an object (the ground) very close to the sensor. In that case, the confidence of the points usually become very low, and since we are thresholding points based on confidence, you could end up with no valid points in the point clouds. 
To see if this is the problem, you could visualize with RViz the '<swissranger_name>/confidence/image_raw' topic and check the grey values of most of the points.
In order for the system to work, most points should have confidence above the 'sr_conf_threshold' in the 'detection/conf/ground_based_people_detector_sr_multicamera.yaml' file.
Maybe you could visually compare the confidence image of the SwissRanger at a standard height with the confidence image you get when it is close to the ground.