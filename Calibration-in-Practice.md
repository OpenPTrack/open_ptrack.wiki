# Calibration

**Sensor's Field of View:**
Before starting calibration, what we have found works best is if Rviz is started, and a mono video feed is displayed from each sensor.

**Example:**
![](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/Calibartion_Rviz.png?raw=true)

Then, while having one person watching the camera video feeds, have another person walk around predetermined tracking area. What one should watch for while the second person is walking the space is:
- The person can always be seen by a minimum of two sensors
- That each sensors FOV overlaps with another camera’s FOV, within the max tracking range specified previously
- That within the tracking extents the person’s entire body is in frame; the head and feed are not cut off
- The sensors FOV is level as possible with the ground plane
- The image does not flicker, if it does this generally is an artifact of a CPU overload
- The FOV can be locked and secured in place, any movement will effect and degrade tracking

**Calibration Best Practices:**
Before starting the calibration process one should have the largest checkerboard printed that is readily available, the larger the checkers the less error will be introduced into tracking. The checkerboard also needs to be printed on half inch or thicker foam core or Garboard. Any bending or shifting of the checkerboard during calibration will degrade tracking. The general calibration process is:

- Cover the checkerboard so it cannot be identified by the sensors

![](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/Calibartion_one.jpg?raw=true)

- Being close as possible to the initial sensor that will be calibrated, and the least amount of skew of the checkerboard in relation to the sensor being calibrated, place the checkerboard on the floor, with the checkers facing the sensors and covered
     - Standing in front of the checkerboard is a good technique to cover the checkers while working to place the checkerboard properly.
- Once the checkerboard is in place, uncover the checkerboard and hold it still as possible. Movement in the checkerboard while the sensor is detecting the checkers will cause degrade the tracking.

![](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/Calibartion_two.jpg?raw=true)

- Once OpenPTrack has verified that it has detected the sensor, and added it to the “tree”, cover the checkerboard backup and place the checkerboard close as possible, and with the least amount of skew, showing it to the calibrated sensor and the next sensor to be calibrated.

![](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/Calibration_Terminal.jpg)

- Uncover the checkerboard and hold still
- Verify that OpenPTrack has detected the checkerboard, cover it up.
- Repeat for all of the sensors
- Once all the sensors have been calibrated, the ground plane needs to be calibrated as well. Place the checkerboard on the ground so at minimum one sensor can “see” the checkerboard. Then save the calibration. We have found is three sensors can detect the checkerboard while it is placed on the ground the better the calibration will be. 

![](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/Calibartion_floor.jpg?raw=true)



