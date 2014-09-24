### Update to Latest Version

To update to the latest version without losing the `camera_network.yaml`:

    cd ~/open_ptrack
    git stash save
    git pull
    git stash apply
    cd ~/workspace/ros/catkin
    catkin_make --pkg opt_msgs
    catkin_make --pkg opt_msgs
    catkin_make --force-cmake

**Now you've got the latest code!**

**N.B.:** Two `--pkg opt_msgs` commands are included above, as sometimes it must be performed twice for all interdependent submodules to compile completely.

### Quit a Process

ROS has many layers. Simply hitting `ctrl-c` in a sensor window will often not entirely stop a detection node. Rather than rebooting to ensure a clean start, one may simply:

    pkill -f ros; pkill -f nodelet; pkill -f XnSensor  

### ROS Tricks

**fps** of a given topic:

    rostopic hz /Kinect1/rgb/image_rect_color

**view** tracking broadcast / json data:

    roslaunch opt_utils udp_listener.launch

**inspect** each sensor’s detection:

    rostopic hz /<camera_name>/ground_based_people_detector_<camera_name>/detections

**N.B.:** It is also possible to subscribe to a `detections` topic, and then the rviz view is correlated with a sensor by color. See **Multi-Camera Detection Visualization**.

### Multi-Camera Detection Visualization

In order to make the debugging process easier for a multi-node system, visualizing the detections coming from every sensor is made possible with the ROS visualizer in the master node, as already done for tracking information. It is possible to visualize:

1. markers showing the current detection positions from every camera;
2. detection trajectories for every camera.

**N.B.:** Detections coming from different cameras are shown with different colors.

In more detail (see the below image as a reference):

1. Press `Add`, then select `MarkerArray` and press 'OK'. Then, select/write in the `Marker Topic` field: `/detector/markers_array`.
To inspect only the detections/markers coming from a specific camera, enlarge the `Namespaces` menu and then select only the camera/cameras of interest.
2. Press `Add`, then select `PointCloud2` and press `OK`. Then, select/write in the `Topic` field: `/detector/history`. Please note that the length of these trajectories depends on the `detection_history_size` parameter in the following file: 
https://github.com/OpenPTrack/open_ptrack/blob/master/tracking/conf/tracker_multicamera.yaml

![](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/Detection_debug.png)
### Time Synchronization

OpenPTrack multi-camera integration requires time synchronization on every host CPU. 
For the target platform (Ubuntu), using NTP in the following configuration is recommended. 
Once a machine is chosen to be the server, the other CPUs will listen for time synchronization. 

**server: /etc/ntp.conf**:

    server 0.north-america.pool.ntp.org iburst
    server 127.127.1.0
    fudge 127.127.1.0 stratum 10
    …  (skip ahead in file until you see ‘restrict’ - make sure following is only uncommented)
    restrict 192.168.100.0 mask 255.255.255.0 nomodify notrap
    …. (skip ahead in file until you see ‘restrict’ - make sure following is only uncommented)
    broadcast 192.168.100.255

If you just want other nodes to sync to this master, and the master is not online, comment out the first external server. Please note that this assumes a 192.168.100.X network (if necessary, change the broadcast to match your network).

**client: /etc/ntp.conf:**

note there is a lot of other stuff - get rid of it, on the client. Some settings interfere w/ the ultimately very simple goal we have, of syncing the slave/client to a master on the LAN. 
To that end, we simply replace /etc/ntp.conf file entirely with the following:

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

make sure to change 192.168.100.101 to the IP of your chosen master / LAN time server. 

add this client ntp.conf to all other non-master nodes. 

OK ! you're configured. how to be certain you're synchronized ? 

after config is done, as ntp reconciliation is gradual, you’ll want to make sure it’s immediate 
(however likely not necessary, this is what the ‘iburst’ setting is above, accelerates convergence to 5-10 seconds). but as we're extremely impatient...

    sudo service ntp stop
    sudo ntpd -gq
    sudo service ntp start
   
and while not necessary, if you're feeling redundant, you can put the following in /etc/rc.local to start every time on system start (will add a few seconds to boot time) 

    /etc/init.d/ntp stop
    until ping -nq -c3 8.8.8.8; do
    echo "Waiting for network..."
    done
    ntpd -gq
    /etc/init.d/ntp start )&

Regardless, to confirm time sync, per host type:

    ntpq --peers

master should say something like:

     	remote       	refid  	st t when poll reach   delay   offset  jitter
    ==============================================================================
    *0.north-america.p  .GPS.        	1 u	8   64  377   25.118   -2.756   2.843
     LOCAL(0)    	.LOCL.      	10 l 1164   64	0	0.000	0.000   0.000
     192.168.100.255 .BCST.      	16 u	-   64	0	0.000	0.000   0.000

peers should say something like :

    	remote       	refid  	st t when poll reach   delay   offset  jitter
    ==============================================================================
    *opt-node-4.loca 164.67.62.199	2 u	2   64   37	0.078   -1.867   1.670

ok ! phew ! now your nodes are sync'd ! It was worth the effort, as the better sync'd, the better tracking is. 