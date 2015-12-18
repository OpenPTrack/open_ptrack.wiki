## Calibration Refinement:

We have found that running calibration refinement, `roslaunch opt_calibration opt_calibration_refinement.launch`, after each new calibration is essential to all sensors having a uniform, flat ground plane, and it helps reduce ghost and/or spurious tracks. We have also found that it helps to walk a vertical pattern and then a crisscrossing horizontal pattern.

The following image is an example of the calibration refinement walking process. As you can see, a grid was created by a pattern of walking the extents of the tracking space vertically then horizontally.

![Calibration_Refinement_Example](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/6.%2020150430_Calibration_Refinement.png?raw=true)

Then, after completing the calibration refinement walking process, save the results by entering the following command into a new terminal window: 

     rostopic pub /opt_calibration/action std_msgs/String "save" -1

