*Before calibrating, make sure that the clocks of all OpenPTrack nodes are synchronized using NTP.*

This guide explains how to calibrate a camera network composed of Microsoft Kinect sensors (XBOX version) and Mesa Swiss Rangers (type SR4500) and how to perform people tracking in a distributed configuration.

**N.B.:** For person tracking with a single sensor, please see the sensor page (for example, [single Kinect] (https://github.com/OpenPTrack/open_ptrack/wiki/Single-Kinect-(Intrinsic-Calibration)#people-tracking-test-with-one-kinect-and-without-extrinsic-calibration)). Otherwise, instructions for multi-sensor detection follow.

There are two existing models of the Kinect for XBOX:

* 1414: Old firmware; open source drivers can read its serial number.
* 1473: New firmware; open source drivers cannot read its serial number and return a list of zeros. 

**N.B.:** On any one CPU we have found that it is best practice to only to connect (1) Kinect and (1) Swiss Ranger for best performance.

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