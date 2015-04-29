**N.B.: This currently will only work if you have the Development branch of OpenPTrack installed.**

This section describes how to intrinsically calibrate a single Kinect v2. This information will be used by the OpenPTrack master to determine distortion of this Kinect v2. This should be done to each Kinect v2 in your OpenPTrack network:

**1. Create temporary folder for storing calibration images:**
     mkdir ~/tmp

**2. Launch Kinect v2 sensor:
     roslaunch kinect2_bridge kinect2_bridge.launch