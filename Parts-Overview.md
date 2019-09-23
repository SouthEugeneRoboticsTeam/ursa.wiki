### stepper motors
Stepper motors are great options for a self balancing robot because they can have high torque and precision without a gearbox, and move in precisely controllable steps so no encoders are necessary for exact movements. 

[One reference about stepper motors.](https://learn.adafruit.com/all-about-stepper-motors/types-of-steppers)

[amazon link to 10 for $76](https://www.amazon.com/Stepper-Motor-Bipolar-Torque-Printer/dp/B07FVFQXXB)

***
### stepper drivers
A microcontroller can't supply enough current to run a stepper directly from its digital pins. Some kind of driver chip is necessary. A chip with just two H-bridge motor drivers can be used to run a stepper motor if the microcontroller sends the right signals to make the motor step and the motor driver just amplifies the power.
URSA uses a second kind of driver chip. It handles what signals to send to the motor and is controlled with a step pin and a direction pin. The microcontroller only needs to signal what direction the motor should go in, and send a pulse for every step. URSA uses an a4988 chip.

[a4988 datasheet](https://www.pololu.com/file/0J450/A4988.pdf)

[Good reference for using the a4988 board.](https://lastminuteengineers.com/a4988-stepper-motor-driver-arduino-tutorial/)

[amazon link to 5 for $9.99](https://www.amazon.com/ELEGOO-Stepstick-Stepper-Printer-Robotics/dp/B01GJJGRF2/)

***
### UBEC (Universal Battery Elimination Circuit)
Although the ESP32 can operate with an input voltage greater than 5v, we have found that connecting it directly to the AA batteries causes the voltage regulator on the ESP32 to quickly overheat (even with a heat sink attached) and cause general wonkiness. Dropping the ESP32 input voltage to 5v resolved the problem. Although using a linear voltage regulator would do the trick, it would be less efficient (and a bigger battery drain) than a UBEC.

[a4988 datasheet](https://www.pololu.com/file/0J450/A4988.pdf)

[Good reference for using the a4988 board.](https://lastminuteengineers.com/a4988-stepper-motor-driver-arduino-tutorial/)

[amazon link to 5 for $9.99](https://www.amazon.com/ELEGOO-Stepstick-Stepper-Printer-Robotics/dp/B01GJJGRF2/)

***