this program uses this PID library: [https://playground.arduino.cc/Code/PIDLibrary/](https://playground.arduino.cc/Code/PIDLibrary/)

[here's an explanation of this library by the author of it](http://brettbeauregard.com/blog/2011/04/improving-the-beginners-pid-introduction/)

For one PID loop (PIDA for angle), the input is pitch angle calculated from a gyro board, the output is what acceleration to change the speed of turning the motors at, and the setpoint is the angle that the robot should try to get to. Acceleration changes angle, maintaining a tip angle requires acceleration.

For the second PID loop (PIDS for speed), the input is the speed the motors are turning, the setpoint is the speed the robot should move at, and the output is the angle to tip the robot to fed to PIDA. The speed the robot can be told to go should only be a part of how fast it can actually go so there is some reserve to stay balanced.


This all may seem like like a strange almost circular reference, but I think that's because tipping forwards or backwards changes how much a robot needs to accelerate to remain at the same angle (angle is the change in speed, and while moving at a constant speed, it should stand balanced).
The speed required for self balancing can be sent to each motor, and steering can be done with a small offset for each motor.