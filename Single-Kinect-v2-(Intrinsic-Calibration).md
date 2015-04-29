**N.B.: The Kinect v2 is currently only supported by the Development branch of OpenPTrack.**

This section describes how to intrinsically calibrate a single Kinect v2. This information will be used by the OpenPTrack master to determine distortion of this Kinect v2. This should be done to each Kinect v2 in your OpenPTrack network:

**N.B.** You may have to execute the following code to run the Kinect v2 commands (you may receive an error when you run this code, but it can be ignored.):

     cd ~/workspace/ros/catkin/devel/lib/kinect2_bridge
     sudo ./kinect2_bridge

**1. Create temporary folder for storing calibration images:**

     mkdir ~/tmp

**2. Launch Kinect v2 Imager:**

     roslaunch kinect2_bridge kinect2_bridge.launch

**3. Calibrate color:**
 
     rosrun kinect2_calibration kinect2_calibration record color chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/

**NB: be sure to insert the right checkerboard parameters in this string “chess6x5x0.12” when
launching the executable. The first two numbers are the number of horizontal and vertical
chess intersections, while the third number is the size of a square in meters. This is valid for
all the operations described in this guide.**

**4. Move The Checkerboard:**
Move the checkerboard at different positions and distances from the sensor making sure that the
checkerboard is correctly detected, that is some colored lines appear on the checkerboard.

**5. End Color Calibration:** Kill the color calibration process. The files are automatically saved to the ~/tmp/ folder.

**6. Calibrate Infrared**

     rosrun kinect2_calibration kinect2_calibration record ir chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/
