This section describes how to install OpenPTrack and the necessary dependencies, such as the Robot Operating System (ROS). 

## Ubuntu 14.04 (64-bit, desktop version)

The following steps will install both the [Robot Operating System (ROS)](http://ros.org) ([Indigo](http://wiki.ros.org/indigo)) and [OpenPTrack](http://openptrack.org) on your PC. The installation process takes about 30 minutes per CPU.

### 1. Clone OpenPTrack repository from GitHub.
    sudo apt-get install git -y
    git clone https://github.com/OpenPTrack/open_ptrack.git

### 2. Install ROS.
    cd open_ptrack/scripts
    chmod +x *.sh
    ./ros_install.sh

```
source /opt/ros/indigo/setup.bash
./ros_configure.sh
```

### 4. Install OpenPTrack.
    ./openptrack_install.sh

**N.B.:** For all interdependencies to compile without error, sometimes Step 4 must be run twice. The error will generally look like:

    [ 98%] Built target tracker
    make: *** [all] Error 2
    Invoking "make" failed

### 5. Configure Kinect
There is a udev issue with some kinects - to prevent / fix, follow [the instructions here](https://github.com/OpenPTrack/open_ptrack/wiki/Troubleshooting#kinect-doesnt-start)

You will need to complete the above step if you receive this error upon starting a Kinect sensor for calibration:

    [ INFO] [1414031641.954680151]: No devices connected.... waiting for devices to be connected

### 6. Configure Point Grey Stereo Cameras (optional).
To use stereo pairs composed of Point Grey cameras with OpenPTrack, install and build (from source) the ROS wrapper for Point Grey cameras from the `OpenPTrack/pointgrey_camera_driver` repository:

    cd ~/workspace/ros/catkin/src
    git clone https://github.com/OpenPTrack/pointgrey_camera_driver.git
    cd ~/workspace/ros/catkin
    catkin_make --force-cmake

### 7. Configure time synchronization on all hosts.

OpenPtrack requires times synchronization to a millisecond or better. To enable time synchronization, follow [this guide](https://github.com/OpenPTrack/open_ptrack/wiki/Time-Synchronization).

After initial installation, to periodically update to the latest release, follow [these steps](https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#update-to-latest-version).

