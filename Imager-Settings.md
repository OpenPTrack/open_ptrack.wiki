# Sensor Settings

Now that your camera network is calibrated, all sensors share the same coordinate space. We will now focus on camera detection, so they can contribute robust detections to the tracking process. Before we start the detection processes, let’s first explore how we can tune detection parameters as needed.
 
The default detection parameters will almost always work well enough to get detection and tracking working. Yet to get OpenPTrack to work as well as possible, detection settings will require customization for your space and network.

Each camera has a range of parameters in: 

    $ROSHOME/open_ptrack/detection/conf/ground_based_people_detector*.yaml. 

and 

    haar_disp_ada_detector.yaml. 

While there are a lot of parameters, two make the largest difference in changing the sensitivity of detection and tracking.
Let’s look first at the original Kinect, as seen in 

    ground_based_people_detector_kinect1.yaml

is 

    haar_disp_ada_min_confidence: 2.0

Make it smaller (-2, 0, 1, etc) to make it more sensitive to people.  Again, too small and it will create false detections.

In each case, the correct setting is one that generates dense/consistent detections when someone is in the space, and no detections whatsoever when the space is unoccupied. 

There is a way to ‘explore’ and change these parameters in realtime, rather than change the config file and restart the sensor to see the result. 

    rosrun rqt_reconfigure rqt_reconfigure

In this way you can change the detection settings interactively, while someone walks in the space. Typically someone will walk in a sensor’s field of view, while another person will watch for detections while altering the parameter. 

**Note:** Any changes in this GUI are not saved – they must be manually updated in the appropriate file per host and sensor.

**Calibration Refinement:**

We have also found that running calibration refinement, roslaunch opt_calibration opt_calibration_refinement.launch, after each new calibration is essential to having all the sensors have a uniform, flat, ground plane, and helps reduce ghost and/or spurious tracks. Note this can be attempted **once** per calibration. We have also found that walking a vertical pattern then horizontal pattern which crisscross.
