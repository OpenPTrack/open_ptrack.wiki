## UDP track data format 

OpenPTrack detects and tracks people in a space. It sends these 'tracks' via UDP, to the port and IP address listed in the configuration file [opt_utils/conf/json_udp.yaml](https://github.com/OpenPTrack/open_ptrack/blob/master/opt_utils/conf/json_udp.yaml).  

A single track will appear as:

`"{"header":{"seq":71251,"stamp":{"sec":1415305737,"nsec":110138944},"frame_id":"\/world"},"tracks":   [{"id":387,"x":-0.89131,"y":2.41851,"height":1.55837}]}"`

To view JSON tracking data on the host running the tracking process:

    roslaunch opt_utils udp_listener.launch

There are some code samples below that show you how to use this in various environments. 

Meanwhile - if you want more detail about track lifetime, see 'track detail' below.

### Receiving UDP data in Python

Please see [docs/assets/udp_example.py](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/udp_example.py) for a basic example of using Python to receive and parse OpenPTrack JSON data. 

### Receiving UDP data in Node.js

Please see [docs/assets/node-ptrack.js](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/node-ptrack.js) for a basic example of using Node.js. All parsing is done in the client. 

### Receiving UDP data in TouchDesigner

One can use a `Script DAT` to receive data and populate a DAT, or similarly for CHOP. 

For an example of this in a drag-and-drop solution, use the touch component in [docs/assets/openPTrack.tox](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/openPTrack.tox).

It will publish an X, Y that is the average of all tracks. Modify as desired. 

### Receiving UDP data in Processing

Please see [docs/assets/p5_opt_udp.pde](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/p5_opt_udp.pde) for a basic example of using Processing to receive, parse, and plot OpenPTrack JSON track data. 

## Publishing and Receiving Data over Named Data Networking (NDN)

Please see [Ros 2 NDN publisher](https://github.com/OpenPTrack/ndn-opt/tree/master/publisher) for a ROS plugin to publish tracking data over NDN ([More Information](http://named-data.net))

## Track Format Detail (incomplete) 

ID is the 'person ID'. It does not wrap, and has a 32 bit INT - so it's maximum value is 2147483647. 

### Where does the ID come from ?

In more detail, there is a different behavior when the track has just been created (NEW).
At first, a track is defined as NEW for "sec_remain_new" seconds
https://github.com/OpenPTrack/open_ptrack/blob/master/tracking/conf/tracker_multicamera.yaml#L57
During this period of time, a NEW track can be validated (and become NORMAL) if it gets at least "detections_to_validate" detections in "sec_before_fake" seconds:
https://github.com/OpenPTrack/open_ptrack/blob/master/tracking/conf/tracker_multicamera.yaml#L59
https://github.com/OpenPTrack/open_ptrack/blob/master/tracking/conf/tracker_multicamera.yaml#L55
If a track does not become NORMAL within "sec_remain_new" seconds, it is deleted.
Once a track is NORMAL, it can be removed only if no detections are associated with it for "sec_before_old" seconds.

### Where does the ID go when a person exists the system ? 

In general, an ID (track) is removed after that no detections are associated with it for "sec_before_old" seconds.
The "sec_before_old" parameter can be changed here:
[[https://github.com/OpenPTrack/open_ptrack/blob/master/tracking/conf/tracker_multicamera.yaml#L53]]

### what about 'tracking filter' topic ?

UDP data are also subject to the "tracking filter" node, which adds a further parameter on top, that is "track_lifetime_with_no_detections":
[[https://github.com/OpenPTrack/open_ptrack/blob/master/tracking/conf/tracker_filter.yaml#L7]]

With this parameter you can choose for how long you want to see "not visible" tracks in the UDP data ("not visible" means with no detection associated at the current frame). If a track is not visible, what is published is its predicted position.
This parameter does not influence tracking, but only UDP data. Tracking can still continue to estimate where a person should be for "sec_before_old" seconds (hoping to find it again), but you could want to remove tracks that are not visible for more than "track_lifetime_with_no_detections" from visualization and the UDP data.

### Contributing to OpenPTrack

OpenPTrack is open source project. If you find optimizations or there is a feature you'd like to contribute, make a branch for your feature, and submit a pull request. 