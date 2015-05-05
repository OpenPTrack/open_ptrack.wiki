## Calibration Refinement:

We have also found that running calibration refinement, `roslaunch opt_calibration opt_calibration_refinement.launch`, after each new calibration is essential to having all the sensors have a uniform, flat ground plane, and helps reduce ghost and/or spurious tracks. We have also found that walking a vertical pattern then horizontal pattern which crisscross.

This is an example of the calibration refinement walking process described above. As you can see the walking pattern created a grid by walking the extents of the tracking space vertically then horizontally:

![Calibration_Refinement_Example](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/6.%2020150430_Calibration_Refinement.png?raw=true)
