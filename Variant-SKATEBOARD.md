This variant can be used with Pulse Width Modulation remotes for Skateboards/Longboards.<br>
Those remotes use a single PWM Channel for Throttle and Brake.<br>
When the remote is at middle/resting position, the motors are freewheeling (Torque Mode).

## Configuration/Parameters
CONTROL_PWM_RIGHT is for the right sensor cable and is set by default to limit the noise as this cable is shorter.<br>
You can use CONTROL_PWM_LEFT instead if you need to use the left sensor cable.<br>
DEBUG_SERIAL will be automatically enabled on the opposite cable.<br>

## Wiring:
* Connect the receiver signal to green wire on right sensor cable(shorter)

⚠️ Red wire from sensor cable delivers 15v !!!
Use 3.3v from programming port, 5v from hall sensor cable, or a voltage regulator.

## Calibration:
Proceed with [calibration](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration) for better control.<br>
This variant is expecting only one mid-resting input, calibration will be rejected otherwise.

## Troubleshooting:
If the board is [beeping](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Diagnostics)
* Make sure you are using the sensor cable(left=CONTROL_PWM_LEFT or right=CONTROL_PWM_RIGHT) selected in config.h