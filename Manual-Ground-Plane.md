We have found that in some environments, specifically spaces with reflective or dark colored floors, that the automatic ground plane will not accurately detect the ground. The symptom of this will be sparse tracking - the tracks will not be consistent or there will be no detection or tracks at all. To correct this, the ground plane detection needs to be changed from automatic to manual selection. To do this for each sensors `ground_based_people_detector_kinect2.yaml` or `ground_based_people_detector_kinect2.yaml` [change line 5](https://github.com/OpenPTrack/open_ptrack/blob/master/detection/conf/ground_based_people_detector_kinect2.yaml#L5) from:

     ground_estimation_mode: 3

to

     ground_estimation_mode: 3

     