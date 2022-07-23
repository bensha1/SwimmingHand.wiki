## Configuration
We have a config file located in `swimming_hand/config.h`, where you can easily change which pins are used for the servo and MPUs,  
and also the calibration values of the MPUs.

## MPU Calibration

Before any meaningful work can be done with an MPU6050, it must be calibrated.  
To calibrate an MPU6050, upload the code in `MPU6050/examples/IMU_Zero` (from the I2Cdev lib) to the ESP32.  
Remember to update the I2C pins for SDA and SCL!  

While the calibration is running, the MPU should lay on a flat surface and not be moved.  
After a few minutes, a "DONE" message will be printed, with the offset values for the accelerometer and gyroscope:  
(accel x, accel y, accel z, gyro x, gyro y, gyro z).  
To use these values, update the config file `swimming_hand/config.h`