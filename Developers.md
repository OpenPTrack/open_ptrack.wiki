## Publishing UDP data from OpenPTrack

When OpenPTrack is running, data are published via UDP, to the port and IP address listed in the configuration file [opt_utils/conf/json_udp.yaml](https://github.com/OpenPTrack/open_ptrack/blob/master/opt_utils/conf/json_udp.yaml).

A single track data should appear as:

    `"{"header":{"seq":71251,"stamp":{"sec":1415305737,"nsec":110138944},"frame_id":"\/world"},"tracks":[{"id":387,"x":-0.89131,"y":2.41851,"height":1.55837}]}"`

To view tracking json data on tracking host:

    roslaunch opt_utils udp_listener.launch

## receiving UDP data in Python

see [docs/assets/udp_example.py](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/udp_example.py) for a basic example of using python to receive and parse openptrack json 

## receiving UDP data in NodeJS

see [docs/assets/node-ptrack.js](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/node-ptrack.js) for a basic example of using nodejs to receive opt data in node-js. All track parsing is done in the client. 

## receiving UDP data in Touch Designer

One can use a 'Script DAT' to receive data and populate a DAT, or likewise for CHOP. 

For an example of this in a drag-and-drop solution, use the touch component in [docs/assets/openPTrack.tox](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/assets/openPTrack.tox)

it will publish an X, Y that is the average of all tracks. Modify as desired. 

## Contributing to OpenPTrack

OpenPTrack is open source. If you find optimizations or have a feature you'd like to contribute, make a branch for your feature, and submit a pull request. 