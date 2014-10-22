## Ubuntu 13.04/14.04 (64bit, desktop version)

The following steps will install both [ROS](http://ros.org) ([Hydro](http://wiki.ros.org/hydro) for Ubuntu 13.04, [Indigo](http://wiki.ros.org/indigo) for Ubuntu 14.04) and [OpenPTrack](http://openptrack.org) on your PC.

### 1. Clone OpenPTrack repository from GitHub.
    sudo apt-get install git -y
    git clone https://github.com/OpenPTrack/open_ptrack.git

### 2. Install ROS.
    cd open_ptrack/scripts
    chmod +x *.sh
    ./ros_install.sh

**N.B.:** Due to a packaging issue, in Ubuntu 14.04, a problem may occur when installing `ros-indigo-openni-camera`. To solve it:

    sudo dpkg --remove --force-remove-reinstreq libopenni-sensor-pointclouds0
    sudo apt-get install -f -y --force-yes

And then to finish the installation:

    sudo apt-get install ros-indigo-openni-launch -y --force-yes

### 3. Configure ROS.
* **Ubuntu 13.04**  
```
source /opt/ros/hydro/setup.bash
./ros_configure.sh
```
* **Ubuntu 14.04**  
```
source /opt/ros/indigo/setup.bash
./ros_configure.sh
```

### 4. Install OpenPTrack.
    ./openptrack_install.sh

**N.B.:** For all interdependencies to compile without error, sometimes Step 4 mt be run twice. 


#### 5. PointGrey Stereo Cameras: (OPTIONAL)
If you want to use stereo pairs composed of PointGrey cameras with OpenPTrack, you need to install and build from source the ROS wrapper for PointGrey cameras from 'OpenPTrack/pointgrey_camera_driver' repository:

    cd ~/workspace/ros/catkin/src
    git clone https://github.com/OpenPTrack/pointgrey_camera_driver.git
    cd ~/workspace/ros/catkin
    catkin_make --force-cmake

### 6. Configure Time Synchronization on all hosts

OpenPtrack requires millisecond or better time synchronization. Follow the guide [here to enable time synchronization. ](https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#time-synchronization)

After initial installation, to periodically update to the latest release, follow [these steps](https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#update-to-latest-version).

