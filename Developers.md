## Publishing UDP data from OpenPTrack

When OpenPTrack is running, data are published via UDP, to the port and IP address listed in the configuration file [opt_utils/conf/json_udp.yaml](https://github.com/OpenPTrack/open_ptrack/blob/master/opt_utils/conf/json_udp.yaml).

A single data track should appear as:

`"{"header":{"seq":71251,"stamp":{"sec":1415305737,"nsec":110138944},"frame_id":"\/world"},"tracks":   [{"id":387,"x":-0.89131,"y":2.41851,"height":1.55837}]}"`

To view JSON tracking data on tracking host:

    roslaunch opt_utils udp_listener.launch

### Receiving UDP data in Python

Please see [docs/assets/udp_example.py](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/udp_example.py) for a basic example of using Python to receive and parse OpenPTrack JSON data. 

### Receiving UDP data in Node.js

Please see [docs/assets/node-ptrack.js](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/node-ptrack.js) for a basic example of using Node.js. All parsing is done in the client. 

### Receiving UDP data in Touch Designer

One can use a `Script DAT` to receive data and populate a DAT, or similarly for CHOP. 

For an example of this in a drag-and-drop solution, use the touch component in [docs/assets/openPTrack.tox](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/openPTrack.tox).

It will publish an X, Y that is the average of all tracks. Modify as desired. 

### Contributing to OpenPTrack

OpenPTrack is open source peoject. If you find optimizations or there is a feature you'd like to contribute, make a branch for your feature, and submit a pull request. 