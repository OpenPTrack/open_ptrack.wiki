## Calibration Refinement:

We have found that running calibration refinement, `roslaunch opt_calibration opt_calibration_refinement.launch`, after each new calibration is essential to all sensors having a uniform, flat ground plane, and it helps reduce ghost and/or spurious tracks. We have also found that it helps to walk a vertical pattern and then a crisscrossing horizontal pattern.

This is an example of the calibration refinement walking process described above. As you can see the walking pattern created a grid by walking the extents of the tracking space vertically then horizontally:

![Calibration_Refinement_Example](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/6.%2020150430_Calibration_Refinement.png?raw=true)
