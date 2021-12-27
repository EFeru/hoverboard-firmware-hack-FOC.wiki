This variant can be used with Pulse Width Modulation RC Receivers.


## Wiring:
* Connect channel 1(steering) of your receiver to blue wire and channel 2(speed) to green wire. By default, the right sensor cable(shorter) is used to limit the noise
* PWM is highly prone to noise : keep cables short, use 100nf capacitors, use shielded cable, use ferrites, stabilize voltage

⚠ Red wire from sensor cable delivers 15v !!!
Use 3.3v from programming port, 5v from hall sensor cable, or a voltage regulator.

## Transmitter configuration:
* Assign desired joystick to channel 1(steering) and channel 2(throttle)

## Calibration:
Proceed with [calibration](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Calibration) for better control. 

## Troubleshooting:
If the board is [beeping](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Diagnostics)
* Make sure you are using the sensor cable(left or right) selected in config.h
* You might have a defective input, because of a fried resistor or MCU pin (e.g. [issue](https://github.com/EFeru/hoverboard-firmware-hack-FOC/issues/244)), you can configure the firmware to work on the other cable