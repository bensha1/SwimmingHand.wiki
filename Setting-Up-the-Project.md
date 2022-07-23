## Connecting 3 MPUs Simultaneously
For the purpose of data collection, reading inputs from 3 MPUs at the same time is needed.
2 MPUs are used for learning the orientation of the device, and a third MPU is used to get the orientation of the hand.

The MPU has an I2C address of 0x68, and it can be changed to 0x69 when connecting the address pin.
The ESP32 has 2 I2C buses, so to avoid collision we used to following layout:

![mpu](https://user-images.githubusercontent.com/58233425/180620726-4309922c-4e11-4045-bbc9-bf145486461b.png)

