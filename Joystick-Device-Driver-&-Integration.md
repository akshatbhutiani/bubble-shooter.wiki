# Hardware Design
An ADA512 2-axis Analog Joystick and Button is used for controlling the movement of the launcher and shooting the ball. The data from the joystick is read using the ADC pins of the SJTwo board. The button switch is detected using a digital pin on the board.
### Features of the joystick:
* Usable with any voltage up to 5V
* Analog outputs
* 1 mA draw when used with 5V
* On-board button
* High sensitivity

![Soldered Joystick](https://github.com/akshatbhutiani/bubble-shooter/blob/main/Images/Soldered_and_working.jpg) ![Breakout diagram](https://github.com/akshatbhutiani/bubble-shooter/blob/main/Images/Break_out_board.jpg)


# Software Design & Implementation
The ADA512 joystick's device driver works on the principle that the ADC pins will be able to read the x and y values. The joystick consists of 2 inbuilt potentiometers that provide output (x and y directions) according to the way the joystick is moved.

| X values and mapping  | Y values and mapping |
| ------------- | ------------- |
| 2297 (center)  | 2100 (center)  |
|  43 (left) | 300 (down) |
|  4095 (right) | 4000 (up) |

### Steps to read joystick data
* Turn on the ADC data peripheral.
* Make the ADC pin operational by setting the appropriate pin functionality using the IOCON registers.
* Set the appropriate ADC clock (12.4 MHz is the maximum clock supported by the ADC)
* Set the ADC pin functionality as input.
* Select the number of channels to read.
* Select burst mode for immediate conversion.

``` 
void adc__initialize(void)
{
Turn ON ADC peripheral;
make ADC operational;
set ADC clock;
Set Pin functions;
select ADC channels;
start burst mode;
}  
data get_data(adc_channel_e x_port, adc_channel_e y_port, gpio_s button_press) {
data s;
s.x_data = adc__get_adc_value(x_port);
s.y_data = adc__get_adc_value(y_port);
if (gpio__get(button_press)) {
s.switch_pressed = true;
} else {
s.switch_pressed = false;
}
return s;
}
```

