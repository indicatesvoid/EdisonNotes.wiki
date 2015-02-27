# Considerations
* Obviously, we'll need to boost the Edison's 1.8v logic to 3.3v or 5v to effectively drive the servo/motor.
* Any servo or motor is likely to require a secondary power source to adequately supply it as the pins on the Edison will not source enough current
* For a servo, a clean PWM signal needs to be generated. The second processor on the Edison board runs a real time linux kernel and so should be able to do this, or we can use an external board. 
* For a DC motor, an H-Bridge is necessary to boost the output power.

# Servos
## Option 1 - external USB servo driver
[This PDF](http://www.intel-software-academic-program.com/courses/diy/Intel_Academic_-_DIY_-_InternetOfThings/IntelAcademic_IoT-Edison_08_USB_and_Servo_motors.pdf) details driving a servo using a USB servo controller such as the [Pololu Maestro](https://www.pololu.com/product/1350) (~$20)

## Option 2 - PWM expansion board
Sparkfun sells [a PWM shield for the Edison](https://www.sparkfun.com/products/13042) (about $20)

## Option 3 - direct PWM from Edison
The Edison can drive a few PWM outputs natively, but these will have to be level shifted, and may be less 'plug and play' than other options

# DC Motors
DC Motors are much more standard for simple 'move on two wheels' robots.
Best option for this would be to either build our own Dual H-Bridge circuit or buy the [Edison block from Sparkfun](https://www.sparkfun.com/products/13043) ($23).

This will require an external power source for the motors.

# Robot Chassis
These are easily findable if you google them. [Sparkfun sells one](https://www.sparkfun.com/products/12866) for about $15, and [Makershed sells](http://www.makershed.com/products/2wd-arduino-compatible-mobile-platform) a more expensive but also beefier looking one for about $40. Both come complete with two DC motors, wheels, and a mounting chassis for your microcontroller of choice

And then, there's always [this ridiculous piece of work](http://www.trossenrobotics.com/HR-OS1).