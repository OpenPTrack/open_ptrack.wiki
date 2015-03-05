*Perform a new calibration maintaining the previously-estimated floor.*

Once a multi-sensor calibration has been performed, a new one can be performed keeping the previously-estimated floor as the world reference frame. (There is no need to put the checkerboard on the floor again.) To perform the calibration while keeping the previously-estimated floor, do not run:

    roslaunch opt_calibration opt_calibration_master.launch

Instead, on the master PC, run:

    roslaunch opt_calibration opt_calibration_master.launch lock_world_frame:=true fixed_sensor_id:=<sensor_id>

Here `lock_world_frame:=true` informs the calibration procedure to read the previously-estimated camera poses, while `fixed_sensor_id:=<sensor_id>` defines the sensor that has not been moved since the previous calibration.

**N.B.:** At least one sensor, `fixed_sensor_id`, must be kept fixed. All the others can be moved or removed, and new sensors can be added.