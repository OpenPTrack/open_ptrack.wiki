Time Synchronization is critical for OpenPtrack to work. Detections must have a window of no greater than 1 video frame (about 12 ms) to produce valid tracking. A common symptom of poor host synchronization is 'splitting' - that is, one person being shown as two detections. 

Historically we've used this procedure for time synchronization. It works well - usually - but we are currently testing improvements.

https://github.com/OpenPTrack/open_ptrack/wiki/Tips-and-Tricks#time-synchronization