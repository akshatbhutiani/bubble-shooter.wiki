# Hardware Design
An ADA512 2-axis Analog Joystick and Button is used for controlling the movement of the launcher and shooting the ball. The data from the joystick is read using the ADC pins of the SJTwo board. The button switch is detected using a digital pin on the board.
### Features of the joystick:
* Usable with any voltage up to 5V
* Analog outputs
* 1 mA draw when used with 5V
* On-board button
* High sensitivity

# Software Design & Implementation
The ADA512 joystick's device driver works on the principle that the ADC pins will be able to read the x and y values. The joystick consists of 2 inbuilt potentiometers that provide output (x and y directions) according to the way the joystick is moved.

| X values and mapping  | Y values and mapping |
| ------------- | ------------- |
| 2297 (center)  | 2100 (center)  |
|  43 (left) | 300 (down) |
|  4095 (right) | 4000 (up) |
