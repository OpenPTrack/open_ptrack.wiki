
### A few VERY important notes for TX1 tracking (from Randy)
 
1. Git pull in /home/Ubuntu/workspace/../open_ptrack follow directions here to complete the update. (See updating to latest version on tips and tricks page)
2. in the /open_ptrack/detection/conf/ground_based_people_detector_kinect2.yaml file TURN THE DENOISING FLAG TO false. Tracking will not work otherwise. Background subtraction should be fine.
3. in the same file I have found -7.0  to be a good value for ground_based_people_detection_min_confidence
4. In the file /home/Ubuntu/workspace…/open_ptrack/tracking/conf/tracker_multicamera.yaml for min_confidence_initialization: the values that work well for me are between -3.0 and -6.0
5. having the cameras high allows for easier calibration
6. he TK1 and TX1 have a rolling shutter issue, when moving the checkerboard during calibration first, cover the checkerboard with your body, then verify the system is no longer collecting images. After this then you can move the checkerboard.

* NTP -set locally to argentina? 

