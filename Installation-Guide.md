## Ubuntu 13.04/14.04 (64bit, desktop version)

Following this guide you will install both [ROS](http://ros.org) ([Hydro](http://wiki.ros.org/hydro) for Ubuntu 13.04, [Indigo](http://wiki.ros.org/indigo) for Ubuntu 14.04) and [OpenPTrack](http://openptrack.org) on your PC.

### 1. Clone OpenPTrack repository from GitHub
    sudo apt-get install git -y
    git clone https://github.com/OpenPTrack/open_ptrack.git

### 2. Install ROS
    cd open_ptrack/scripts
    chmod +x *.sh
    ./ros_install.sh

**N.B.:** In Ubuntu 14.04, due to a packaging issue, when installing `ros-indigo-openni-camera` a problem can occur. To solve it

    sudo dpkg --remove --force-remove-reinstreq libopenni-sensor-pointclouds0
    sudo apt-get install -f -y --force-yes

and then finish the installation with

    sudo apt-get install ros-indigo-openni-launch -y --force-yes

### 3. Configure ROS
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

### 4. Install OpenPTrack
    ./openptrack_install.sh

sometimes step 4 must be run twice, for all inter-dependencies to compile without error. 

After initial installation, to update to latest release periodically, follow [these steps](https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#update-to-latest-version).