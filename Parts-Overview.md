### ESP32 x1
The brains of our system is an ESP32 microcontroller development board which has a dual core processor and integrated WiFi and Bluetooth.

search for esp32 on amazon

***
### Stepper motors x2
Stepper motors are great options for a self balancing robot because they can have high torque and precision without a gearbox, and move in precisely controllable steps so no encoders are necessary for exact movements. [Here's a good general reference about stepper motors.](https://learn.adafruit.com/all-about-stepper-motors/types-of-steppers) We use Nema17 motors with torques around 65 oz-in (0.46 NM). The steppers should have around 200 steps per revolution, since if the motor has a lot fewer steps, it has fewer positions it can turn to and one step makes the wheel move too much and there isn't enough precision over position.


[Nema17 stepper motor, $11.82 each](https://www.amazon.com/gp/product/B07P7M93Z1/ref=ppx_yo_dt_b_asin_title_o08_s00?ie=UTF8&psc=1), or [a good price of 10 for $76](https://www.amazon.com/Stepper-Motor-Bipolar-Torque-Printer/dp/B07FVFQXXB), if you want to buy in bulk.

[M3 x 8mm screws for attaching motors, 4 needed for each motor](https://www.mcmaster.com/91440a113)

***
### Stepper drivers x2
A microcontroller can't supply enough current to run a stepper directly from its digital pins. Some kind of driver chip is necessary. A chip with just two H-bridge motor drivers can be used to run a stepper motor if the microcontroller sends the right signals to make the motor step and the motor driver just amplifies the power.
URSA uses a second kind of driver chip. It handles what signals to send to the motor and is controlled with a step pin and a direction pin. The microcontroller only needs to signal what direction the motor should go in, and send a pulse for every step. URSA uses an a4988 chip ([datasheet](https://www.pololu.com/file/0J450/A4988.pdf), and a [good reference](https://lastminuteengineers.com/a4988-stepper-motor-driver-arduino-tutorial/)).

[amazon link to 5 for $8.99](https://www.amazon.com/HiLetgo-Stepstick-Stepper-Printer-Compatible/dp/B07BND65C8/)

Voltage spikes in the power can lead to motors stalling, and even damage to the driver boards. These spikes can be minimized by adding a capacitor of 100microF or larger.

[100uF capacitor](https://www.amazon.com/Adafruit-100uF-16V-Electrolytic-Capacitors/dp/B00XW2LH7I/ref=sr_1_3?keywords=capacitor+100uF+16v&qid=1569267522&s=gateway&sr=8-3), $6.24 for 10, but only 1 needed.

***
### MPU6050 (acceleration and rotation sensor) x1
This sensor is used to calculate what angle the robot is leaning at-essential information for staying balanced.
***
### UBEC (Universal Battery Elimination Circuit) x1
Although the ESP32 can operate with an input voltage greater than 5v, we have found that connecting it directly to the AA batteries causes the voltage regulator on the ESP32 to quickly overheat (even with a heat sink attached) and cause general wonkiness. Dropping the ESP32 input voltage to 5v resolved the problem. Although using a linear voltage regulator would do the trick, it would be less efficient (and a bigger battery drain) than the switching regulator in a UBEC ([UBEC datasheet](https://cdn-shop.adafruit.com/datasheets/MP2307_r1.9.pdf)).

[amazon link for UBEC, $8.99](https://www.amazon.com/gp/product/B00VI0L94C/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1)

***
### Voltage divider
To allow the ESP32 to measure the voltage remaining in the batteries, a voltage divider is needed to drop the power of the 8 AA batteries to a maximum of 3.3v (the maximum input allowed by the ESP32). A divider using 10kohm and 26.7kohm resistors works well, but other values could work as well, as long as the ratio is appropriate for dropping the maximum 12v output of the batteries to no more than 3.3v, and the overall resistance is fairly high so that excess power is not wasted by the divider.

[10kohm](https://www.amazon.com/EDGELEC-Resistor-Tolerance-Resistance-Optional/dp/B07HDGX5LM/ref=sr_1_4?keywords=resistors+10k&qid=1569266025&s=gateway&sr=8-4) and [26.7kohm](https://www.amazon.com/EDGELEC-Resistor-Tolerance-Resistance-Optional/dp/B07HDG759H/ref=sr_1_4?keywords=resistors%2B10k&qid=1569266025&s=gateway&sr=8-4&th=1) resistors -- with only one of each needed, that's enough for 100 robots!

***
### Hubs and wheels x2
Quality hubs are needed to connect the wheels to the shaft of the stepper motor. A hub with a 5mm bore works well with the 4.5mm shaft of the stepper. We used 4" diameter wheels, but other diameters would probably work as well. You'll want something with a good grip -- slipping makes self-balancing impossible.

[hubs at $4.99 each, 2 needed](https://www.servocity.com/770-set-screw-hubs)

[wheels at $5.99 for a pack of 2](https://www.servocity.com/4-00-precision-disk-wheels)

[6-32 x 3/8" screws for attaching wheels to hub, 4 needed for each wheel](https://www.mcmaster.com/90604a146)

***
### Batteries and battery case(s)
Power for the circuit comes from 8 rechargeable NiMH AA batteries. The weight of the 8 AA batteries should be distributed equally over the wheels, either in the center of the bot, or split equally in front of and behind the wheels. If two cases of 4 batteries each are used (like in our design), they should be wired in series.

[battery case for 4 AAs, $5.99 for a pack of 2](https://www.amazon.com/Ogrmar-Switch-Battery-Holder-Leads/dp/B075G8XZLM/ref=pd_cp_23_1/147-7335582-8553259?_encoding=UTF8&pd_rd_i=B075G8XZLM&pd_rd_r=fbca4519-e48e-4494-9e3b-2aa227a8b66a&pd_rd_w=OKlnQ&pd_rd_wg=50spX&pf_rd_p=ef4dc990-a9ca-4945-ae0b-f8d549198ed6&pf_rd_r=RYKBXSY6ND6NPM4WAK7W&psc=1&refRID=RYKBXSY6ND6NPM4WAK7W)

[8 AA NiMH batteries and charger for $24.99](https://www.amazon.com/EBL-2800mAh-Rechargeable-Batteries-Battery/dp/B00M2RA8XS/ref=sr_1_9?keywords=8+battery+aa+charger&qid=1569265425&s=gateway&sr=8-9)

*** 
### Plugs
It's handy to be able to unplug the battery cases to load/unload batteries. In addition, a plug makes it convenient to disconnect the UBEC from the ESP32 while using the USB to upload the code (the +5V pin on the ESP32 can back-power the circuit and draw too much power from your computer -- always disconnect the UBEC from the ESP32 before plugging in the USB).

[small plugs, $5.49 for a set of 10](https://www.amazon.com/yueton-Pairs-Pins-Female-Connector/dp/B013L9N7KQ/ref=sr_1_3?keywords=2-pin+JST+SM+Plug+%2B+Receptacle+Cable+Set&qid=1569270943&s=gateway&sr=8-3), to disconnect the battery packs (2 needed) and to disconnect the UBEC from the ESP32 (1 needed)

***
### Jumper wires
F/F jumper wires make it convenient to connect the various pins on the circuit boards, and can be soldered to the resistors, capacitor, etc., after a connector is cut off on one end.

[10cm F/F jumpers ($9.99 for 100)](https://www.amazon.com/gp/product/B07GJLTHH5/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1) and [15cm F/F jumpers ($9.99 for 100)](https://www.amazon.com/gp/product/B07GJG25DJ/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1), more than enough.

***
### 3D printed shell
To hold everything together, a 3D printed shell is needed. Files will be posted soon.

***
### Styrofoam head
We topped off our bot with a styrofoam head -- amusing, yet creepy!

[styrofoam head, $7.99](https://www.michaels.com/floracraft-male-foam-head/10477859.html)

***