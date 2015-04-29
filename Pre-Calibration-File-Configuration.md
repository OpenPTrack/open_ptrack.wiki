File Configuration
This section will describe how to configure a few OpenPTrack files that will allow each node to communicate properly across the network, and identify their associated imager.

Let's start!

The entire procedure can be summed up with the following steps:

Connect every PC to the network and configure them.
Create files for multi-sensor calibration.
Perform multi-sensor calibration.
Create files for multi-sensor people tracking.
Perform multi-sensor calibration refinement based on people detection (optional).
Perform multi-sensor people tracking.
It is also important to ensure time synchronization between hosts. See instructions here.

1. Modify The .bashrc

Every sensor should be connected to a PC on the same Gigabit Ethernet network. One PC will be the master, where the calibration code and the tracking code will run, while the other PCs will run the sensor drivers (during calibration), and the people detection code (during distributed detection and tracking). To allow communication between software nodes in different computers, the environment variable ROS_MASTER_URI on every client PC must be set to the IP address of the master PC. Additionally, the ROS_IP and ROS_PC_NAME environment variables must be set on every PC. This can be done temporarily on a terminal by typing the following commands:

 export ROS_MASTER_URI=http://<MASTER_IP>:11311/
 export ROS_IP=<MACHINE_IP>
 export ROS_PC_NAME=<MACHINE_NAME>
For example:

 export ROS_MASTER_URI=http://192.168.100.101:11311/
 export ROS_IP=192.168.100.102
 export ROS_PC_NAME=PC1-Example
Note that the PC names to be assigned can be whatever the user wants, not necessarily related to the real name of the PCs. To set them definitively, they can be added directly to the end of the .bashrc file in the home folder by typing:

 echo "export ROS_MASTER_URI=http://192.168.100.101:11311/" >> ~/.bashrc
 echo "export ROS_IP=192.168.100.102" >> ~/.bashrc
 echo "export ROS_PC_NAME=PC1-Example" >> ~/.bashrc
or by:

 gedit ~/.bashrc