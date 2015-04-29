*Before calibrating, make sure that the clocks of all OpenPTrack nodes are synchronized using NTP.*

This guide explains how to calibrate a camera network composed of Microsoft Kinect v1 (XBOX version), Kinect v2, and Mesa Swiss Rangers (type SR4500) and how to perform people tracking in a distributed configuration.

**N.B.:** For person tracking with a single sensor, please see the sensor page (for example, [single Kinect] (https://github.com/OpenPTrack/open_ptrack/wiki/Single-Kinect-(Intrinsic-Calibration)#people-tracking-test-with-one-kinect-and-without-extrinsic-calibration)). Otherwise, instructions for multi-sensor detection follow.

There are two existing models of the Kinect for XBOX:

* 1414: Old firmware; open source drivers can read its serial number.
* 1473: New firmware; open source drivers cannot read its serial number and return a list of zeros. 

**N.B.:** On any one CPU we have found that it is best practice to only to connect (1) Kinect and (1) Swiss Ranger for best performance.