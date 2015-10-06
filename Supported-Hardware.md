### Supported Imagers

RGB-D Imagers currently supported:

* [Kinect v1](http://www.microsoftstore.com/store/msusa/en_US/pdp/Kinect-for-Xbox-360/productID.253169000) (XBOX, not Kinect for Windows)
* [Mesa SwissRanger 4500](http://www.mesa-imaging.ch/products/sr4500/)
* [Stereo Camera](http://wwx.ptgrey.com//USB3/Blackfly) (Point Grey BlackFly - USB or IP)
* [Kinect v2](http://support.xbox.com/en-US/browse/xbox-one/kinect?icid=furl_xboxone-kinect)

### Supported Hardware
The main requirement for each compute node: Linux-compatible x86 hardware capable of running Ubuntu 14.04 and the Robot Operating System (ROS). (You will likely need one compute node per imager in your system.) Our deployment experience suggests that modern Ubuntu-compatible machines with i7 CPUs and at least 8 GB RAM is a good setup for each node. Running on hardware from before 2011 is not recommended. OpenPTrack will not compile on a machine with less than 2.7GB RAM.  

Faster CPU(s) can mean better tracking performance, and may also enable running more than one detection process (i.e., more than one sensor) per node. Do not run any node close to 100% CPU utilization, or you will likely see tracking performance suffer. 

Kinect v2 support requires a CUDA-capable GPU. The NVIDIA GPUs that have been tested so far: NVidia GeForce 650, 660, 670, 740, 750, 760, 770, 840, 850, 860, and 870. *384 CUDA cores or more is recommended.*

The [Deployment Guide](https://github.com/OpenPTrack/open_ptrack/wiki/Deployment-Guide) contains additional hardware recommendations, in the [Tested Hardware](https://github.com/OpenPTrack/open_ptrack/wiki/Tested-Hardware) section.

### Supported OS

* Detection and tracking hosts: Ubuntu 14.04. 
* Consumers: Any platform that can receive UDP datagrams.