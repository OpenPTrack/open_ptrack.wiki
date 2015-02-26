### Updating to Latest Version

To update to the latest version:

    cd ~/open_ptrack (or ~/workspace/ros/catkin/src/open_ptrack if you do not have it symlinked)
    git pull
    cd ~/workspace/ros/catkin
    catkin_make --pkg opt_msgs
    catkin_make --pkg opt_msgs
    catkin_make --force-cmake

**Now you've got the latest code!**

**N.B.:** Two `--pkg opt_msgs` commands are included above, as sometimes this must be performed twice for all interdependent submodules to compile completely.

**N.B. 2:** To update without losing local configuration changes, from `~/open_ptrack`, before 'git pull', above:

    git stash save
    git pull

then, after above: 

    git stash apply

It is important to merge any conflicts manually, in order to ensure that any *new* parameters or settings in configuration files are retained from the latest source without overwriting local parameters. 

### Quitting a Process

ROS has many layers. Simply using `Ctrl-c` in a sensor window will often not stop a detection node entirely. Rather than rebooting to ensure a clean start, one may simply:

    pkill -f ros; pkill -f nodelet; pkill -f XnSensor  

### ROS Tricks

* **realtime** parametric modification:

        rosrun rqt_reconfigure rqt_reconfigure

* **record** tracking and detection:

        rosbag record -b0 /tf /detector/detections /tracker/tracks

* **record** a given Kinect sensor:

        roslaunch opt_calibration sensor_<kinect_name>.launch
        rosbag record -b0 /tf <kinect_name>/depth_registered/image_raw <kinect_name>/depth_registered/camera_info <kinect_name>/rgb/image_raw <kinect_name>/rgb/camera_info <kinect_name>/depth_registered/disparity 

* **record** a given Swiss Ranger:

        rosbag record -b0 /tf <swissranger_name>/confidence/image_raw <swissranger_name>/camera_info <swissranger_name>/pointcloud2_raw

* **playback** a `rosbag` recording:

        rosbag play <filename>.bag

* **view all topics** being published:

        rostopic list

* **view info** of any rosbag:

        rosbag info <bag_name> 

* **fps** of a given topic:

        rostopic hz /Kinect1/rgb/image_rect_color

* **view** tracking broadcast / json data:

        roslaunch opt_utils udp_listener.launch

* **inspect** each sensor’s detection:

        rostopic hz /<camera_name>/ground_based_people_detector_<camera_name>/detections

**N.B.:** It is also possible to subscribe to a `detections` topic, and then the Rviz view is correlated with a sensor by color. See **Multi-camera Detection Visualization** (below).

### Multi-camera Detection Visualization

In order to make the debugging process easier for a multi-node system, visualizing the detections coming from every sensor is made possible with the ROS visualizer in the master node, as already done for tracking information. It is possible to visualize:

1. markers showing the current detection positions from every camera;
2. detection trajectories for every camera.

**N.B.:** Detections coming from different cameras are shown with different colors.

In more detail (see the image below as a reference):

1. Press `Add`, then select `MarkerArray` and press `OK`. Then, select/write in the `Marker Topic` field: `/detector/markers_array`.
To inspect only the detections/markers coming from a specific camera, enlarge the `Namespaces` menu and then select only the camera/cameras of interest.
2. Press `Add`, then select `PointCloud2` and press `OK`. Then, select/write in the `Topic` field: `/detector/history`. Please note that the length of these trajectories depends on the `detection_history_size` parameter in the following file: 
https://github.com/OpenPTrack/open_ptrack/blob/master/tracking/conf/tracker_multicamera.yaml

![](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/Detection_debug.png)

### Ground Plane Loss / Drift

Now the `lock_ground` flag can be set to `true` in: 

    detection/conf/ground_based_people_detector.yaml
    detection/conf/ground_based_people_detector_sr.yaml
    detection/conf/ground_based_people_detector_sr_multicamera.yaml

This locks the ground plane update to the first estimate. It is set to `false` by default.

--------------------edit ----------------- I checked the automatic ground plane estimation based on the point cloud and it works more or less up to 45 degrees of sensor tilt.
I would suggest you to keep the ground plane estimation mode to automatic (3), so that the ground plane obtained from calibration is used.
Anyway, since the ground plane estimated from calibration can be a bit off, we added an automatic refinement which starts from the calibration ground plane and tries to refine it based on the point cloud. 
It works as an automatic ground plane estimation based on the point cloud but with a strong prior given by the calibration. This is automatically done, thus no flags to set.
Even if you lock the ground plane update, this refinement is done at startup and then the ground is locked.-----------

### Time Synchronization

OpenPTrack multi-camera integration requires time synchronization on every host CPU. 
For the target platform (Ubuntu), using NTP in the following configuration is recommended. 
Once a machine is chosen to be the server, the other CPUs will listen for time synchronization. 

First, install NTP:

    sudo apt-get install ntp

Then, edit the client & server configuration files as follows:

**server: /etc/ntp.conf:**

    server 0.north-america.pool.ntp.org iburst
    server 127.127.1.0
    fudge 127.127.1.0 stratum 10
    …  (skip ahead in file until you see ‘restrict’ - make sure following is only uncommented)
    restrict 192.168.100.0 mask 255.255.255.0 nomodify notrap
    …. (skip ahead in file until you see ‘restrict’ - make sure following is only uncommented)
    broadcast 192.168.100.255

For other nodes to sync to this master, and if the master is not online, comment out the first external server. Please note that this assumes a 192.168.100.X network (if necessary, change the broadcast to match the network).

**client: /etc/ntp.conf:**

There is a lot of other "stuff" on the client that has to be removed. Some settings interfere with the ultimately simple goal of syncing the slave/client to a master on the LAN. To that end, replace the `/etc/ntp.conf` file entirely with the following:

    # /etc/ntp.conf, configuration for ntpd; see ntp.conf(5) for help
    driftfile /var/lib/ntp/ntp.drift
    # Enable this if you want statistics to be logged.
    #statsdir /var/log/ntpstats/
    statistics loopstats peerstats clockstats
    filegen loopstats file loopstats type day enable
    filegen peerstats file peerstats type day enable
    filegen clockstats file clockstats type day enable
    # Specify one or more NTP servers.
    server 192.168.100.101 iburst
    disable auth
    broadcastclient

192.168.100.101 must be changed to the IP of the chosen master / LAN time server. 

The client `ntp.conf` needs to be added to all other non-master nodes. 

**OK, configuration is complete.** But to confirm synchronization (after configuration): 

NTP reconciliation is gradual, but the `iburst` setting above accelerates convergence to 5-10 seconds. Although not necessary, if impatient: 

    sudo service ntp stop
    sudo ntpd -gq
    sudo service ntp start
   
And while also not necessary, to start every time on system start (which will add a few seconds to boot time), in `/etc/rc.local`, put:

    /etc/init.d/ntp stop
    until ping -nq -c3 8.8.8.8; do
    echo "Waiting for network..."
    done
    ntpd -gq
    /etc/init.d/ntp start )&

Regardless, to confirm time synchronization, per host type:

    ntpq --peers

The master should display the following or similar:

     	remote       	refid  	st t when poll reach   delay   offset  jitter
    ==============================================================================
    *0.north-america.p  .GPS.        	1 u	8   64  377   25.118   -2.756   2.843
     LOCAL(0)    	.LOCL.      	10 l 1164   64	0	0.000	0.000   0.000
     192.168.100.255 .BCST.      	16 u	-   64	0	0.000	0.000   0.000

Peers should display the following or similar:

    	remote       	refid  	st t when poll reach   delay   offset  jitter
    ==============================================================================
    *opt-node-4.loca 164.67.62.199	2 u	2   64   37	0.078   -1.867   1.670

**Phew! Nodes are now synced.** It was worth the effort: The better the synchronization, the better the tracking. 