_Note To Editors: instead of adding massive comments in the code, put overly detailed explanations here. If it is a more general reference, make a separate page and link to it (like the pid reference)_


Welcome to an explanation of the code running on the URSA robot!

The code for the robot is divided into 5 files, so no one tab is too long to easily read. There is the `ursa` tab for all the main code, the `mpu` tab for MPU6050 reading and orientation code, the `saverecall` tab with code for saving and recalling settings to memory, the `stepper` tab with code for running the stepper motors and the `wifi` tab to contain the wifi code.

There are comments throughout the code (words after //) used to explain some of what's happening, though this should be more in depth.

This code walkthough will start with the `ursa` tab because that's where the main structure of the code is.
The code begins with these lines:

```
#include <PID_v1.h>
#include <Wire.h>  // scl=22 sda=21
#include "driver/rmt.h"
#include <WiFi.h>
#include <WiFiAP.h>
#include <WiFiUdp.h>
#include <EEPROM.h>
```
These lines include libraries-code that someone else wrote that we can use to do various functions. 
* The `PID_v1` library (can be downloaded from [here](https://github.com/br3ttb/Arduino-PID-Library/) or installed using Arduino's library manager) nicely wraps up PID control loops which we use for balancing. Please see the [pid reference](https://github.com/SouthEugeneRoboticsTeam/ursa/wiki/PID-reference) page for a more detailed explanation of the pid loops.
* The `Wire` library is used for communicating with the I2C protocol used for the mpu6050 orientation sensor.
* The `driver/rmt` library provides a way to make pulses of specific lengths (used for the steppers) using a feature of the esp32.