**N.B.: This currently will only work if you have the Development branch of OpenPTrack installed.**

This section describes how to intrinsically calibrate a single Kinect v2. This information will be used by the OpenPTrack master to determine distortion of this Kinect v2. This should be done to each Kinect v2 in your OpenPTrack network:

**N.B.** You may have to execute the following code to run the Kinect v2 commands (you may receive an error when you run this code, but it can be ignored.):

     cd ~/workspace/ros/catkin/devel/lib/kinect2_bridge
     sudo ./kinect2_bridge

**1. Create temporary folder for storing calibration images:**

     mkdir ~/tmp

**2. Launch Kinect v2 sensor:**

     roslaunch kinect2_bridge kinect2_bridge.launch

**3. Calibrate color:**
 
     rosrun kinect2_calibration kinect2_calibration record color chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/