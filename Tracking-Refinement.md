## Perform multi-sensor calibration refinement based on people detection (optional). 

After performing multi-sensor calibration with the checkerboard (Step 3 of this guide), it is possible to perform a refinement of the calibration by exploiting the output of the detection nodes.

This procedure requires one person to move throughout the entire area where tracking is to be performed.

In particular, in every PC attached to a sensor, the previously-saved launch file `detection_node_<sensor_id>.launch` should be run as follows:

    roslaunch detection detection_node_<sensor_id>.launch

Then, in the master PC, run:

    roslaunch opt_calibration opt_calibration_refinement.launch

At this point, it is requested that one person (**only one!**) move throughout the tracking area, performing different trajectories. People detections should appear in the visualizer. 

**N.B.:** If people detections are not seen, try to zoom out in the visualizer.

When the entire area has been covered (more than once), to start the calibration refinement algorithm, run:

    rostopic pub /opt_calibration/action std_msgs/String "save" -1

The optimization will start, and the refinement matrices will be saved in `registration_<sensor_id>.txt` files in the `opt_calibration/conf` folder. Moreover, a visualizer showing people detections before and after the refinement process should be displayed.

In order to use this refinement at tracking time, be sure that the `calibration_refinement` flag in the `tracking/conf` folder is set to `true`.