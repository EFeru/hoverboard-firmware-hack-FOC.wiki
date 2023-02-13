This variant can be used with Pulse Width Modulation remotes for Skateboards/Longboards.<br>
Those remotes use a single PWM Channel for Throttle and Brake.<br>
When the remote is at middle/resting position, the motors are freewheeling (Torque Mode).

## :gear: Configuration/Parameters
Voltage [Control Mode](https://github.com/EFeru/hoverboard-firmware-hack-FOC#foc-firmware) is used by default.<br>
CONTROL_PWM_RIGHT is for the right sensor cable and is set by default to limit the noise as this cable is shorter.<br>
You can use CONTROL_PWM_LEFT instead if you need to use the left sensor cable.<br>
DEBUG_SERIAL will be automatically enabled on the opposite cable.<br>

Please also check the [parameters](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Parameters) that are common to all the variants.

## :electric_plug: Wiring:
* Connect your receiver VCC to 3.3v from programming port, 5v from hall sensor cable, or a voltage regulator, ⚠️ Red wire from sensor cable delivers 15v !!!
* Connect the receiver signal to green wire on right sensor cable(shorter)
* Connect the receiver to ground, ⚠️ On some boards, the black wire is 15v !!! Check with a multi-meter to make sure 15V and ground are not swapped

As the speed/load increases, there can be a lot of noise in the PWM signal, triggering unwanted movements :
* Keep cables short, use shielded cable, use ferrites, stabilize voltage
* You can scratch the pcb and solder 100nf capacitors to ground, that will act as a RC filter and reduce the signal noise  
<img src="https://user-images.githubusercontent.com/20670049/166141871-08b8fc3e-dd4c-4704-8576-0e055b6fabee.jpg" width="200">

## :control_knobs: Calibration:
Proceed with [calibration](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration) for better control.<br>
This variant is expecting only one mid-resting input, calibration will be rejected otherwise.

## :toolbox: Troubleshooting:
If the board is [beeping](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Diagnostics)
* Make sure you are using the sensor cable(left=CONTROL_PWM_LEFT or right=CONTROL_PWM_RIGHT) selected in config.h
* You might have a defective input, because of a fried resistor or MCU pin (e.g. [issue](https://github.com/EFeru/hoverboard-firmware-hack-FOC/issues/244)), you can configure the firmware to work on the other cable

If you get unwanted movements, check the wiring section.