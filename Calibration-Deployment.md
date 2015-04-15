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
