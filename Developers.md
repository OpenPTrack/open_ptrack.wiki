This page is for developers looking to use the person tracks published by OpenPTrack in other applications. For development of 

## Publishing UDP data from OpenPTrack

When OpenPTrack is running, data is published via UDP, to the port and IP address listed in the config file opt_utils/conf/json_udp.yaml

a single track data looks like this:

   "{"header":{"seq":71251,"stamp":{"sec":1415305737,"nsec":110138944},"frame_id":"\/world"},"tracks":[{"id":387,"x":-0.89131,"y":2.41851,"height":1.55837}]}"

## receiving UDP data in Python

## receiving UDP data in NodeJS

## receiving UDP data in Touch Designer

## Contributing to OpenPTrack