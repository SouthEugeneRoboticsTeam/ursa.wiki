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
These lines include libraries - code that someone else wrote that we can use to do various functions. 
* The `PID_v1` library (can be downloaded from [here](https://github.com/br3ttb/Arduino-PID-Library/) or installed using Arduino's library manager) nicely wraps up PID control loops which we use for balancing. Please see the [pid reference](https://github.com/SouthEugeneRoboticsTeam/ursa/wiki/PID-reference) page for a more detailed explanation of the pid loops. [PID library reference](https://playground.arduino.cc/Code/PIDLibrary/)
* The `Wire` library is used for communicating with the I2C protocol used for the mpu6050 orientation sensor. [Arduino reference page for the wire library](https://www.arduino.cc/en/reference/wire)
* The `driver/rmt` library provides a way to make pulses of specific lengths (used for the steppers) using a feature of the esp32. [official esp reference page for the rmt library](https://docs.espressif.com/projects/esp-idf/en/latest/api-reference/peripherals/rmt.html), [great example of how to use the rmt library](http://www.buildlog.net/blog/2017/11/esp32-sending-short-pulses-with-the-rmt/)
* `WiFi`, `WiFiAP`, and `WiFiUdp` are libraries for using the esp32's wifi module to create an access point and send Udp messages over wifi, so the robot can be controlled remotely. [example of making a wifi network from an esp32](https://randomnerdtutorials.com/esp32-access-point-ap-web-server/)
* The `EEPROM` library is used to store settings to memory that isn't erased when the robot is powered off. Unlike normal arduinos, esp32s don't actually have EEPROM memory; this library stores data to a section of flash memory. 

Next, we define some numbers.

`#define` does a find and replace before the code is compiled. It is good for a number that will never be changed (at least not until you re-upload code)-it doesn't take any RAM memory. #define doesn't need a semicolon

Other "constants" here are declared as variables since it is possible that someone would want to change them while the robot is running. There are different types of variables. 

`#define ROBOT_ID 0`   unique robot ID, sent to DS, and used to name wifi network

`#define MODEL_NO 0`   specifies the configuration of the robot (what features does it have that the DS should know about)

`#define WiFiLossDisableIntervalMillis 100`   if no data packet has been recieved for this number of milliseconds, the robot disables to prevent running away

`#define DACUnitsPerVolt 123.4`   Use to calibrate voltage read through voltage divider. Divide analogRead value by this constant to get voltage. Analog read is from 0 to 4095 corresponding to 0 to 3.3 volts.

`float COMPLEMENTARY_FILTER_CONSTANT = .9997;`   higher = more gyro based, lower=more accelerometer based [here's one explanation of this kind of filter](https://www.pieter-jan.com/node/11) also see the explanation in the mpu tab where this constant is used

`int MAX_SPEED = 4000;`   max speed (in steps/sec) that the motors can run at

`float MAX_TIP = 60;`   max angle in degrees the robot will attempt to recover from -- if passed, robot will disable

`float DRIVE_SPEED_SCALER = .95;`   what proportion of MAX_SPEED the robot's target driving speed can be-some extra speed must be kept in reserve to remain balanced

`float TURN_SPEED_SCALER = .05;`   what proportion of MAX_SPEED can be given differently to each wheel in order to turn-controls maximum turn rate
