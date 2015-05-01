This guide explains how to calibrate a camera network composed of Microsoft Kinect v1 (XBOX version), Kinect v2, and Mesa Swiss Rangers (type SR4500) and how to perform people tracking in a distributed configuration.

_Before calibrating, make sure that the clocks of all OpenPTrack nodes are synchronized using NTP._

hint:

     ntpq -p

or 

     ntpq --p


**N.B.**: For person tracking with a single imager, please see the [Single Imager](https://github.com/OpenPTrack/open_ptrack/wiki/Single-Imager-Calibration-(Intrinsic-Calibration)) page (for example, single Kinect). Otherwise, instructions for multi-sensor detection follow.

There are two existing models of the Kinect for XBOX:

1414: Old firmware; open source drivers can read its serial number.

1473: New firmware; open source drivers cannot read its serial number and return a list of zeros.

N.B.: On any one CPU we have found that it is best practice to only to connect **(1) Kinect** and **(1) Swiss Ranger** for best performance.

**Let's start!**

The entire procedure can be summed up with the following steps:

1. Connect every PC to the network and configure them.
1. Create files for multi-sensor calibration.
1. Perform multi-sensor calibration.
1. Create files for multi-sensor people tracking.
1. Perform multi-sensor calibration refinement based on people detection (optional).
1. Perform multi-sensor people tracking.

It is also important to ensure time synchronization between hosts. See instructions [here](https://github.com/OpenPTrack/open_ptrack/wiki/Time%20Synchronization).





Now that you have updated the `camera_network.yaml` and the `.bashrc` file per the [pre-calibration configuration guide](https://github.com/OpenPTrack/open_ptrack/wiki/Pre-Calibration-File-Configuration), the `camera_network.yaml` can be distributed to all the nodes, so the network can be calibrated. 

To create launch files needed for calibration, run the following on the master PC:

    roslaunch opt_calibration calibration_initializer.launch

And run the following on every PC (including the master):

    roslaunch opt_calibration listener.launch

**N.B.:** The launcher in the master PC must be run first. Otherwise, the listeners will raise an error.

Additionally, a launch file with the name `detection_node_<sensor_id>.launch` is created for every sensor in the `detection/launch` folder of the PCs. 

**We are ready to calibrate!**

## 1. Perform multi-sensor calibration.

The calibration initialization described above creates a main launch file for calibration (`opt_calibration_master.launch`) to be run on the master PC and a launch file for every sensor (`sensor_<sensor_id>.launch`) which launches the driver for the sensor with `id: "<sensor_id>"`. the `sensor_id` was set per machine in the `camera_network.yaml`.

To perform the multi-sensor calibration, run (on the master PC):

    roslaunch opt_calibration opt_calibration_master.launch

Then, for every sensor, run (on the PC attached to that sensor):

    roslaunch opt_calibration sensor_<sensor_id>.launch

When two cameras see the checkerboard, the transformation between the two is estimated. Every sensor is then extrinsically calibrated with respect to another sensor, composing a tree of transformations which describe the whole network. Every time a camera is calibrated with respect to another camera, a link appears between the two in Rviz. An output is provided in the console, such as: 

    /<sensor_id> added to the tree.

To start the calibration process, first show the checkerboard to any of the imagers in the network. Once the imager is added to the tree as described above, then the checkerboard needs to be shown to the imager that was previously added to the tree, and the next closest imager. Once the second imager is added to the tree, either of the two imagers that we added to the tree, that were calibrated to each other, can be used to calibrate the remaining imagers in the network. Meaning, as an imager is added to the tree is can be used to calibrate any remaining imagers in the network. Calibration best practices can be found in the OpenPTrack Deployment Guide [Calibration in Practice](https://github.com/OpenPTrack/open_ptrack/wiki/Calibration-in-Practice) page.

When all cameras are calibrated, another output appears:

    All cameras added to the tree. Now calibrate the global reference frame and save!

At this point, it is requested that the user put the checkerboard on the ground in the position and orientation which define the global reference frame to be used for people tracking, so that one of the sensors can see the checkerboard. Then, all calibration data can be saved by running:

    rostopic pub /opt_calibration/action std_msgs/String "save" -1

The origin of the global (`/world`) reference frame is set at the top-left square intersection, as illustrated in the figure below. The `/world` reference frame saved for tracking will have the x-axis pointing towards down and the y-axis pointing towards right. Note that the top of the checkerboard can be univocally determined only if the checkerboard has an odd number of intersections in one direction (e.g., rows) and an even number in the other direction (e.g., cols). The placement of the origin can be checked in Rviz when calibrating the network.

All extrinsic calibration data are saved to the `opt_calibration_results.launch` file in the `opt_calibration/launch` folder. 
Moreover, a text file with all camera poses (`camera_poses.txt`) and a launch file (`detection_node_<sensor_id>.launch`) for every sensor are created in the `detection/launch` folder of the master PC. These detection_node files can be used directly to perform distributed people detection after they have been moved to the `detection/launch` folder of the computer attached to the sensor with `<sensor_id>` name. 

**N.B. 2:** The calibration is completely redone. Only the transformation `world`-`fixed_sensor_id` is maintained.

## 3. Create files for multi-sensor people tracking.

If not already done, perform:

* Ctrl-c to exit `roslaunch opt_calibration detection_initializer.launch` before continuing.
* Ctrl-c to exit all `roslaunch opt_calibration listener.launch` on all hosts before continuing.

To copy the `detection/launch/camera_poses.txt` file to the `detection/launch` folder of every PC, run:

    roslaunch opt_calibration detection_initializer.launch 

And on every PC (including the master), run:

    roslaunch opt_calibration listener.launch

## 4. Perform multi-sensor people tracking.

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

## 5. Optional Calibration Steps

_These are optional steps that will help improve tracking quality. We have found that completing the calibration refinement process is necessary to resolve splitting of tracks in networks that have (5) sensors or more in the network._

### 5.1 Maintain Ground Plane

*Perform a new calibration maintaining the previously-estimated floor.*

Once a multi-sensor calibration has been performed, a new one can be performed keeping the previously-estimated floor as the world reference frame. (There is no need to put the checkerboard on the floor again.) To perform the calibration while keeping the previously-estimated floor, do not run:

    roslaunch opt_calibration opt_calibration_master.launch

Instead, on the master PC, run:

    roslaunch opt_calibration opt_calibration_master.launch lock_world_frame:=true fixed_sensor_id:=<sensor_id>

Here `lock_world_frame:=true` informs the calibration procedure to read the previously-estimated camera poses, while `fixed_sensor_id:=<sensor_id>` defines the sensor that has not been moved since the previous calibration.

**N.B.:** At least one sensor, `fixed_sensor_id`, must be kept fixed. All the others can be moved or removed, and new sensors can be added.