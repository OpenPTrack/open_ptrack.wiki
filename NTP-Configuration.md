Time synchronization between nodes is critical for OpenPtrack to work. The standard network time protocol (NTP) daemon is sufficient for this.  

Currently, detections must have a window of no greater than 1 video frame (at 30 fps, about 33 ms), and ideally far less, to produce valid tracking. In practical systems, we aim for less than 10 ms offset and jitter as reported by NTP, before starting calibration or tracking. 

A common symptom of poor host synchronization is 'splitting' - that is, one person being shown as two detections. 

Historically we've used this procedure for time synchronization:
https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#time-synchronization

We are currently testing improvements, as well as making the tracking process more robust to timing differences between detection nodes, and will update documentation after more thorough testing. 

More to come. 