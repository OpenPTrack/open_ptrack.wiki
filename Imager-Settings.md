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

    
