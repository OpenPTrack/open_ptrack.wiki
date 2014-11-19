This guide explains how to calibrate a camera network composed of Microsoft Kinect sensors (XBOX version) and Mesa Swiss Rangers (type SR4500) and how to perform people tracking in a distributed configuration.

**N.B.:** For person tracking with a single sensor, please see the sensor page (for example, [single Kinect] (https://github.com/OpenPTrack/open_ptrack/wiki/Single-Kinect-(Intrinsic-Calibration)#people-tracking-test-with-one-kinect-and-without-extrinsic-calibration)). Otherwise, instructions for multi-sensor detection follow.

There are two existing models of the Kinect for XBOX:

* 1414: Old firmware; open source drivers can read its serial number.
* 1473: New firmware; open source drivers cannot read its serial number and return a list of zeros. 

The disadvantages of using Model 1473: No custom intrinsic calibration, and only one Kinect can be attached to each computer. With Model 1414, serial numbers can be used to identify cameras in the network, thus more than one Kinect can be used per computer.

**Let's start!**

The entire procedure can be summed up with the following steps:

1. Connect every PC to the network and configure them.
1. Create files for multi-sensor calibration.
1. Perform multi-sensor calibration.
1. Create files for multi-sensor people tracking.
1. Perform multi-sensor calibration refinement based on people detection (optional).
1. Perform multi-sensor people tracking.

## 1. Connect every PC to the network and configure them.

Every sensor should be connected to a PC which is connected to a Gigabit Ethernet network. Another PC will be the master, where the calibration code and the tracking code will run, while the other PCs will run the sensor drivers (during calibration) and the people detection code (during distributed detection and tracking). To allow communication between software nodes in different computers, the environment variable `ROS_MASTER_URI` on every client PC must be set to the IP address of the master PC. Additionally, the `ROS_IP` and `ROS_PC_NAME` environment variables must be set on every PC. This can be done temporarily on a terminal by typing the following commands:

    export ROS_MASTER_URI=http://<MASTER_IP>:11311/
    export ROS_IP=<MACHINE_IP>
    export ROS_PC_NAME=<MACHINE_NAME>

For example:

    export ROS_MASTER_URI=http://192.168.202.226:11311/
    export ROS_IP=192.168.202.2
    export ROS_PC_NAME=PC1

Note that the PC names to be assigned can be whatever the user wants, not necessarily related to the real name of the PCs. To set them definitively, they can be added directly to the end of the `.bashrc` file in the home folder by typing:

    echo "export ROS_MASTER_URI=http://<MASTER_IP>:11311/" >> ~/.bashrc
    echo "export ROS_IP=<MACHINE_IP>" >> ~/.bashrc
    echo "export ROS_PC_NAME=<MACHINE_NAME>" >> ~/.bashrc

It is also important to ensure time synchronization between hosts. See instructions [here](https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#time-synchronization).

## 2. Create files for multi-sensor calibration.

Multi-sensor calibration is performed by running a calibration node in the master PC and a sensor driver in every PC attached to a sensor (one driver node for every sensor). The network must be configured in the `opt_calibration/conf/camera_network.yaml` file. 

First, make that file. 

Below is a `camera_network.yaml` file for a network composed of two PCs with two sensors each.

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

**N.B.:** Pay particular attention to the leading spaces. Do not use Tab. 

A PC is added to the network with the parameter `pc: "<ROS_PC_NAME>"` preceded by a minus that indicates that it belongs to a list (see yaml documentation above). In this case, `<ROS_PC_NAME>` must match the name given to the PC in Step 1.
Then, for each PC, the list of the connected sensors is added with the parameter sensors.
For each sensor, two to four parameters can be defined:
* `type` (mandatory) defines the type of the sensor. It must be `kinect1` for the 1st Kinect version, `sr4500` for Swiss Rangers SR4500, and `stereo_pg` for custom stereo pairs composed of Point Grey cameras. 
* `id` (mandatory) is the unique name to identify the sensor in the network.
* `serial` (optional, for Kinects only) defines the serial number of the Kinects to make them distinguishable in the same PC.
* `ip` (mandatory, for SwissRangers only) is the local IP address of the SwissRanger (can be the same for each one if connected to different PCs).
* `serial_left`, `serial_right` (optional, for stereo only) define the serial numbers of the left and right cameras of the stereo pair. The serials of the cameras attached to a PC can be retrieved with `rosrun pointgrey_camera_driver list_cameras`.

The parameters of the checkerboard used for calibration must also be added:

```
# Checkerboard parameters
checkerboard:
  rows: 6
  cols: 5
  cell_width: 0.12
  cell_height: 0.12
```

These parameters define the number of chess intersections in rows and columns (cols) and the width and height of every square.

Now that a custom camera_network.yaml has been created, the files must be distributed to all the nodes, so the network can be calibrated. 

To create launch files needed for calibration, run the following on the master PC:

    roslaunch opt_calibration calibration_initializer.launch

And run the following on every PC (including the master):

    roslaunch opt_calibration listener.launch

**N.B.:** The launcher in the master PC must be run first. Otherwise, the listeners will raise an error.

Additionally, a launch file with the name `detection_node_<sensor_id>.launch` is created for every sensor in the `detection/launch` folder of the PCs. 

**We are ready to calibrate!**

## 3. Perform multi-sensor calibration.

The calibration initialization described above creates a main launch file for calibration (`opt_calibration_master.launch`) to be run on the master PC and a launch file for every sensor (`sensor_<sensor_id>.launch`) which launches the driver for the sensor with `id: "<sensor_id>"`.

To perform the multi-sensor calibration, run (on the master PC):

    roslaunch opt_calibration opt_calibration_master.launch

Then, for every sensor, run (on the PC attached to that sensor):

    roslaunch opt_calibration sensor_<sensor_id>.launch

When two cameras see the checkerboard, the transformation between the two is estimated. Every sensor is then extrinsically calibrated with respect to another sensor, composing a tree of transformations which describe the whole network.
Every time a camera is calibrated with respect to another camera, a link appears between the two in Rviz. An output is provided in the console, such as: 

    /<sensor_id> added to the tree.

When all cameras are calibrated, another output appears:

    All cameras added to the tree. Now calibrate the global reference frame and save!

At this point, it is requested that the user put the checkerboard on the ground in the position and orientation which define the global reference frame to be used for people tracking, so that one of the sensors can see the checkerboard. Then, all calibration data can be saved by running:

    rostopic pub /opt_calibration/action std_msgs/String "save" -1

The origin of the global (`/world`) reference frame is set at the top-left square intersection, as illustrated in the figure below. The `/world` reference frame saved for tracking will have the x-axis pointing towards down and the y-axis pointing towards right. Note that the top of the checkerboard can be univocally determined only if the checkerboard has an odd number of intersections in one direction (e.g., rows) and an even number in the other direction (e.g., cols). The placement of the origin can be checked in Rviz when calibrating the network.

All extrinsic calibration data are saved to the `opt_calibration_results.launch` file in the `opt_calibration/launch` folder. 
Moreover, a text file with all camera poses (`camera_poses.txt`) and a launch file (`detection_node_<sensor_id>.launch`) for every sensor are created in the `detection/launch` folder of the master PC. These detection_node files can be used directly to perform distributed people detection after they have been moved to the `detection/launch` folder of the computer attached to the sensor with `<sensor_id>` name. 

### 3.1. Perform a new calibration maintaining the previously-estimated floor.

Once a multi-sensor calibration has been performed, a new one can be performed keeping the previously-estimated floor as the world reference frame. (There is no need to put the checkerboard on the floor again.) To perform the calibration while keeping the previously-estimated floor, do not run:

    roslaunch opt_calibration opt_calibration_master.launch

Instead, on the master PC, run:

    roslaunch opt_calibration opt_calibration_master.launch lock_world_frame:=true fixed_sensor_id:=<sensor_id>

Here `lock_world_frame:=true` informs the calibration procedure to read the previously-estimated camera poses, while `fixed_sensor_id:=<sensor_id>` defines the sensor that has not been moved since the previous calibration.

**N.B.:** At least one sensor, `fixed_sensor_id`, must be kept fixed. All the others can be moved or removed, and new sensors can be added.

**N.B. 2:** The calibration is completely redone. Only the transformation `world`-`fixed_sensor_id` is maintained.

## 4. Create files for multi-sensor people tracking.

If not already done, perform:

* Ctrl-c to exit `roslaunch opt_calibration detection_initializer.launch` before continuing.
* Ctrl-c to exit all `roslaunch opt_calibration listener.launch` on all hosts before continuing.

To copy the `detection/launch/camera_poses.txt` file to the `detection/launch` folder of every PC, run:

    roslaunch opt_calibration detection_initializer.launch 

And on every PC (including the master), run:

    roslaunch opt_calibration listener.launch

## 5. Perform multi-sensor calibration refinement based on people detection (optional). 

After performing multi-sensor calibration with the checkerboard (Step 3 of this guide), it is possible to perform a refinement of the calibration by exploiting the output of the detection nodes.

This procedure requires one person to move throughout the entire area where tracking is to be performed.

In particular, in every PC attached to a sensor, the previously-saved launch file `detection_node_<sensor_id>.launch` should be run as follows:

    roslaunch detection detection_node_<sensor_id>.launch

Then, in the master PC, run:

    roslaunch opt_calibration opt_calibration_refinement.launch

At this point, it is requested that one person (**only one!**) move throughout the tracking area, performing different trajectories. People detections should appear in the visualizer. 

**N.B.:** If people detections are not seen, try to zoom out in the visualizer.

When the entire area has been covered (more than once), to start the calibration refinement algorithm, run:

    rostopic pub /opt_calibration/action std_msgs/String "save" -1

The optimization will start, and the refinement matrices will be saved in `registration_<sensor_id>.txt` files in the `opt_calibration/conf` folder. Moreover, a visualizer showing people detections before and after the refinement process should be displayed.

In order to use this refinement at tracking time, be sure that the `calibration_refinement` flag in the `tracking/conf` folder is set to `true`. Also, to enable/disable this refinement in real time via **dynamic reconfigure GUI**, run:

    rosrun rqt_reconfigure rqt_reconfigure

And select the tracking node.

## 6. Perform multi-sensor people tracking.

First, Ctrl-c to quit all `roslaunch opt_calibration sensor_[name].launch` per node. 

**N.B.:** Repeated sensor starts can hang in memory. It is occasionally necessary to [restart all processes](https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#quit-a-process) or simply reboot host.

Once multi-sensor calibration has been performed, multi-sensor people tracking can be launched by simply running a detection node for every sensor and a tracking node in the master PC.

In particular, in the master PC, run:

    roslaunch tracking tracking_node.launch

The above publishes calibration data, performs tracking, and opens Rviz in order to track results. And in every PC attached to a sensor, the launch file `detection_node_<sensor_id>.launch` saved previously should be run as follows:

    roslaunch detection detection_node_<sensor_id>.launch

After running the tracking node, Rviz is opened, people positions are plotted in the global reference frame (`/world`), and camera reference frames are shown. No people detection output is shown in order to avoid transmitting images over the network.

**N.B.:** While running multi-sensor tracking based on multi-sensor extrinsic calibration, the `extrinsic_calibration` flag in `tracking/conf/tracker_multisensor.yaml` must be set to true. If set to false, the camera reference frame is used as a global reference frame, and no extrinsic calibration information is used.
All parameters used for tracking are in `tracking/conf/tracker_multicamera.yaml`.

**N.B. 2:** It is important that all PCs are synchronized in time. The Internet can be used to update clock information. Future work includes implementation of an alternative option for synchronization. If the PCs are not synchronized in time, an error will appear in the tracking command line, such as:

    [ERROR] [1396947072.332131826]: transform exception: Lookup would require extrapolation into the past.