This guide explains how to calibrate a camera network composed of Microsoft Kinect sensors (XBOX version) and Mesa Swiss Rangers (type SR4500) and how to perform people tracking in a distributed configuration.

There are two existing models of the Kinect for XBOX (the model number can be read under the Kinect):

* 1414: old firmware, open source drivers can read its serial number
* 1473: new firmware, open source drivers cannot read its serial number and return a list of zeros instead.
Using Kinects of type 1473, the disadvantages are that you cannot provide a custom intrinsic calibration and you can have just one Kinect attached to every computer.
If you have Kinects of type 1414, then you can use the serial numbers to identify cameras in the network, thus more than one Kinect can be used per computer.

**Let's start!**

The whole procedure can be summed up into the following steps:

1. Connect every PC to the network and configure them
1. Create files for multi-sensor calibration
1. Perform multi-sensor calibration
1. Create files for multi-sensor people tracking
1. Perform multi-sensor people tracking

## 1. Connect every PC to the network and configure them

Every sensor should be connected to a PC connected to a Gigabit Ethernet network.
One PC will be the master, where the calibration code and the tracking code will run, while the other PCs will run the sensor drivers (during calibration) and the people detection code (during distributed detection and tracking).
For allowing communication between software nodes in different computers, the environment variable `ROS_MASTER_URI` must be set on every client PC to the IP address of the master PC.
Moreover, the `ROS_IP` and `ROS_PC_NAME` environment variables must be set on every PC. 
This can be temporarily done on a terminal by typing these commands:

    export ROS_MASTER_URI=http://<MASTER_IP>:11311/
    export ROS_IP=<MACHINE_IP>
    export ROS_PC_NAME=<MACHINE_NAME>

For example:

    export ROS_MASTER_URI=http://192.168.202.226:11311/
    export ROS_IP=192.168.202.2
    export ROS_PC_NAME=PC1


Note that the PC name can be whatever the user wants. It's not related to the real name of the PC.
For setting them once for all, these lines can be directly added to the end of the `.bashrc` file in the home folder by typing:

    echo "export ROS_MASTER_URI=http://<MASTER_IP>:11311/" >> ~/.bashrc
    echo "export ROS_IP=<MACHINE_IP>" >> ~/.bashrc
    echo "export ROS_PC_NAME=<MACHINE_NAME>" >> ~/.bashrc

You will also need to ensure time synchronization between hosts. See instructions [here](https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#time-synchronization)

## 2. Create files for multi-sensor calibration

Multi-sensor calibration is performed running a calibration node in the master PC and a sensor driver in every PC attached to a sensor (one driver node for every sensor). 
The network have to be configured in the `opt_calibration/conf/camera_network.yaml` file. Then, by running

    roslaunch opt_calibration calibration_initializer.launch 

on the master PC and

    roslaunch opt_calibration listener.launch

on every PC, even the master, the launch files needed for calibration are created.

**N.B.**: Note that you first have to run the launcher in the master PC otherwise the listeners will raise an error.

Moreover, also a launch file with name `detection_node_<sensor_id>.launch` is created for every sensor in the `detection/launch` folder of the PCs. 

Below is shown a `camera_network.yaml` file for a network composed of two PCs with two sensors each:

```
# Camera network parameters
network:
  - pc: "PC1"
    sensors:
      - type: kinect1
        id: "Kinect_Left"
        serial: "A00364820345039A"
      - type: kinect1
        id: "Kinect_Right"
        serial: "A00345482325021B"
  - pc: "PC2"
    sensors:
      - type: kinect1
        id: "Kinect_PC2"
      - type: sr4500
        id: "SwissRanger"
        ip: "192.168.1.42"
      - type: stereo_pg
        id: "blackfly_stereo"
        serial_left: "13310958"
        serial_right: "13310959"
```

**N.B.:** pay attention to the leading spaces!!

A PC is added to the network with the parameter `pc: "<ROS_PC_NAME>"` preceded by a minus that indicates that it belongs to a list (see yaml documentation). In this case `<ROS_PC_NAME>` must match the name given to the PC in section 1.
Then, for each PC, the list of the connected sensors is added with the parameter sensors.
For each sensor you can define two to four parameters:
* `type`: (mandatory) defines the type of the sensor and must be `kinect1` for Kinects 1st version, `sr4500` for Swiss Rangers SR4500 and `stereo_pg` for custom stereo pairs composed of PointGrey cameras 
* `id`: (mandatory) is the unique name to identify the sensor in the network
* `serial`: (optional, for Kinects only) defines the serial number of the Kinect to make them distinguishable in the same PC
* `ip`: (mandatory, for SwissRangers only) is the local IP address of the SwissRanger (can be the same for each one if connected to different PCs)
* `serial_left`, `serial_right`: (optional, for stereo only) define the serial numbers of the left and right cameras of the stereo pair (the serials of the cameras attached to a PC can be retrieved with `rosrun pointgrey_camera_driver list_cameras`)

Also the parameters of the checkerboard used for calibration have to be added:

```
# Checkerboard parameters
checkerboard:
  rows: 6
  cols: 5
  cell_width: 0.12
  cell_height: 0.12
```

These parameters define the number of chess intersections in rows and cols and the width and height of every square.

## 3. Perform multi-sensor calibration

The calibration initialization described above creates a main launch file for calibration (`opt_calibration_master.launch`) to be run on the master PC and a launch file for every sensor (`sensor_<sensor_id>.launch`) which launches the driver for the sensor with `id: "<sensor_id>"`.

To perform the multi-sensor calibration, run

    roslaunch opt_calibration opt_calibration_master.launch

on the master PC. Then, for every sensor run

    roslaunch opt_calibration sensor_<sensor_id>.launch

on the PC attached to that sensor.

When two cameras see the checkerboard, the transformation between the two is estimated. Every sensor is then extrinsically calibrated with respect to another sensor, composing a tree of transformations which describe the whole network.
Every time a camera is calibrated with respect to another camera, a link appears between the two in Rviz and this kind of output is provided in the console: 

    /<sensor_id> added to the tree.

When all cameras are calibrated, the following output appears:

    All cameras added to the tree. Now calibrate the global reference frame and save!

At this point, the user is requested to put the checkerboard on the ground in the position and orientation which define the global reference frame to be used for people tracking and so that one of the sensors can see the checkerboard. Then, all calibration data can be saved by running:

    rostopic pub /opt_calibration/action std_msgs/String "save" -1

The origin of the global (`/world`) reference frame is set at the top-left square intersection as illustrated in the figure below. The `/world` reference frame saved for tracking will have the x-axis pointing towards down and the y-axis pointing towards right. Note that the top of the checkerboard can be univocally determined only if the checkerboard has an odd number of intersections in one direction (e.g. rows) and even in the other direction (e.g. cols).
You can check where the origin is placed in Rviz when calibrating the network.

All extrinsic calibration data are saved to the `opt_calibration_results.launch` file in the `opt_calibration/launch` folder. 
Moreover, a text file with all camera poses `camera_poses.txt` and a launch file with name `detection_node_<sensor_id>.launch` is created for every sensor in the `detection/launch` folder of the Master PC. These detection_node files can be directly used to perform distributed people detection after they have been moved to the `detection/launch` folder of the computer attached to the sensor with `<sensor_id>` name. 

### 3.1 Perform a new calibration maintaining the previously estimated floor

Once a multi-sensor calibration has been performed, a new one can be performed keeping the previously estimated floor as the world reference frame (i.e. no need to put the checkerboard on the floor again).
To perform the calibration keeping the previously estimated floor, instead of

    roslaunch opt_calibration opt_calibration_master.launch

 run

    roslaunch opt_calibration opt_calibration_master.launch lock_world_frame:=true fixed_sensor_id:=<sensor_id>

on the master PC.
Here `lock_world_frame:=true` tells the calibration procedure to read the previously estimated camera poses, while `fixed_sensor_id:=<sensor_id>` defines the sensor that has not been moved since the previous calibration.

**N.B.**: At least one sensor must be kept fixed (the `fixed_sensor_id` one). All the others can be moved or removed as well as new sensors can be added.

**N.B. 2**: The calibration is completely re-done. Only the transformation `world`-`fixed_sensor_id` is maintained.

## 4. Create files for multi-sensor people tracking

If you've not done so already:

* ctrl-c to exit 'roslaunch opt_calibration detection_initializer.launch' before continuing.
* ctrl-c to exit all 'roslaunch opt_calibration listener.launch' on all hosts before continuing.

To copy the `detection/launch/camera_poses.txt` file to the `detection/launch` folder of every PC you must run

    roslaunch opt_calibration detection_initializer.launch 

on the master PC and

    roslaunch opt_calibration listener.launch

on every PC, even the master.

## 5. Perform multi-sensor people tracking

ctl-c to quit all 'roslaunch opt_calibration sensor_[name].launch' per-node. 

(Note repeated sensor starts can hang in memory - it's occasionally necessary to [restart all processes](https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#quit-a-process) or simply reboot host.)

Once multi-sensor calibration has been performed, multi-sensor people tracking can be launched by simply running a detection node for every sensor and a tracking node in the master PC.

In particular, in the master PC, this should be run:

    roslaunch tracking tracking_node.launch

which publishes calibration data, performs tracking and opens Rviz to see tracking results.

While, in every PC attached to a sensor, the launch file `detection_node_<sensor_id>.launch` saved before should be run as follows:

    roslaunch detection detection_node_<sensor_id>.launch

After running the tracking node, Rviz is opened, people positions are plotted in the global reference frame (`/world`) and camera reference frames are shown. No people detection output is shown in order to avoid to transmit images over the network.

**N.B.**: when running multi-sensor tracking based on multi-sensor extrinsic calibration, the 'extrinsic_calibration' flag in 'tracking/conf/tracker_multisensor.yaml' must be set to true.
If set to false, the camera reference frame is used as global reference frame and no extrinsic calibration information is used.
All parameters used for tracking are in 'tracking/conf/tracker_multicamera.yaml'.

**N.B. 2**: be sure that all PCs are synchronized in time. You can make them use internet to update clock information. An alternative option for synchronization will be implemented as a future work. 
If your PCs are not synchronized in time, you will see an error like this in the tracking command line:

    [ERROR] [1396947072.332131826]: transform exception: Lookup would require extrapolation into the past.