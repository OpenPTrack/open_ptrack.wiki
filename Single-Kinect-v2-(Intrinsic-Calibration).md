**N.B.: The Kinect v2 is currently only supported by the Development branch of OpenPTrack.**

This section describes how to intrinsically calibrate a single Kinect v2. This information will be used by the OpenPTrack master to determine distortion of this Kinect v2. This should be done to each Kinect v2 in your OpenPTrack network:

**N.B.** You may have to execute the following code to run the Kinect v2 commands (you may receive an error when you run this code, but it can be ignored.):

     cd ~/workspace/ros/catkin/devel/lib/kinect2_bridge
     sudo ./kinect2_bridge

**1. Create temporary folder for storing calibration images:**

     mkdir ~/tmp

**2. Launch Kinect v2 Imager:**

     roslaunch kinect2_bridge kinect2_bridge.launch

**3. Color Image Capture:**
 
     rosrun kinect2_calibration kinect2_calibration record color chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/

**NB: be sure to insert the right checkerboard parameters in this string “chess6x5x0.12” when
launching the executable. The first two numbers are the number of horizontal and vertical
chess intersections, while the third number is the size of a square in meters. This is valid for
all the operations described in this guide.**

**4. Move The Checkerboard:**
Move the checkerboard to different positions, angles, and distances from the sensor ensuring that the
checkerboard is correctly detected. The checkerboard is being detected correctly when different colored lines overlay the checkerboard's image.

**5. End Color Image Capture:** Kill the color calibration process. The files are automatically saved to the ~/tmp/ folder.

**6. Calibrate Color:**

     rosrun kinect2_calibration kinect2_calibration calibrate color chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/

**6. Infrared Image Capture:**

     rosrun kinect2_calibration kinect2_calibration record ir chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/

**7. Move The Checkerboard:**
Move the checkerboard to different positions, angles, and distances from the sensor ensuring that the
checkerboard is correctly detected. The checkerboard is being detected correctly when different colored lines overlay the checkerboard's image.

**8. End Infrared Image capture:** Kill the color calibration process. The files are automatically saved to the ~/tmp/ folder.

**9.  Calibrate IR:**

     rosrun kinect2_calibration kinect2_calibration calibrate ir chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/

**10. Calibrate Poses Between IR and Color:**

     rosrun kinect2_calibration kinect2_calibration record sync chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/

**11. Move the Checkerboard:** Move the checkerboard at different positions, angles, and distances from the sensor making sure that the checkerboard is correctly detected in both color and IR images, that is in both images the colored lines overlay the checkerboard image. When the checkerboard is detected, images are automatically saved every second to the destination folder (~/tmp).

**12. Color-IR Calibration:**

     rosrun kinect2_calibration kinect2_calibration calibrate sync chess6x5x0.12 color /kinect2_head/mono/image ir /kinect2_head/ir/image interval 1 ~/tmp/

**13. Move The Calibration Files to the Correct Location:**

Create the folder that contains Kinect 2 calibration data:

     roscd kinect2_bridge
     mkdir pdata/<serial>

The      'serial' is the serial number of the Kinect 2 sensor. You can read it in the console output
after launching the driver:
     
     roslaunch kinect2_bridge kinect2_bridge.launch

At startup, you should see a line similar to this one:

     [Freenect2Impl] found valid Kinect v2 @4:3 with serial 500258141742

Copy calibration results from the temporary folder to this folder:

     cp ~/tmp/calib_color.yaml ~/tmp/calib_ir.yaml ~/tmp/calib_pose.yaml ~/workspace/ros/catkin/src/iai_kinect2/kinect2_bridge/data/<serial>/

**14.  Verify the Calibration:**

     rviz rivz

Now in Rviz change the Fixed Frame to:

     kinect2_head_rgb_optical_frame

and change the Topic to:

     /kinect2_head/depth_lowres/points

Now the color data and the depth points (the point cloud) should be aligned. If they are not your intrinsic calibration was **not** successful and it will need to be redone.  


     