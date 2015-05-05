## Calibration Refinement:

We have also found that running calibration refinement, `roslaunch opt_calibration opt_calibration_refinement.launch`, after each new calibration is essential to having all the sensors have a uniform, flat ground plane, and helps reduce ghost and/or spurious tracks. Note this can be attempted **once** per calibration. We have also found that walking a vertical pattern then horizontal pattern which crisscross.

This is an example of the calibration refinement walking process described above:

![Calibration_Refinement_Example](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/6.%2020150430_Calibration_Refinement.png?raw=true)
