This variant can be used with PPM-SUM RC Receivers.<br>
As opposed to PWM, it will send all channels on a single wire one after the other.<br>

## :gear: Configuration/Parameters
Voltage [Control Mode](https://github.com/EFeru/hoverboard-firmware-hack-FOC#foc-firmware) is used by default.<br>
CONTROL_PPM_RIGHT is for the right sensor cable and is set by default to limit the noise as this cable is shorter.<br>
You can use CONTROL_PPM_LEFT instead if you need to use the left sensor cable.<br>
DEBUG_SERIAL will be automatically enabled on the opposite cable.<br>
PPM_NUM_CHANNELS is the number of channels for PPM and is 6 by default. As an example Flysky fs-i6ab receiver is sending 8 channels even when used with a 6 channel transmitter<br>

Please also check the [parameters](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Parameters) that are common to all the variants.

## :electric_plug: Wiring:
* Connect your receiver VCC to 3.3v from programming port, 5v from hall sensor cable, or a voltage regulator, ⚠️ Red wire from sensor cable delivers 15v !!!
* Connect PPM port of your receiver to green wire on right sensor cable(shorter)
* Connect the receiver to ground, ⚠️ On some boards, the black wire is 15v !!! Check with a multi-meter to make sure 15V and ground are not swapped

As the speed/load increases, there can be a lot of noise in the PPM signal, triggering unwanted movements :
* Keep cables short, use shielded cable, use ferrites, stabilize voltage
* You can scratch the pcb and solder 100nf capacitors to ground, that will act as a RC filter and reduce the signal noise  
<img src="https://user-images.githubusercontent.com/20670049/166141871-08b8fc3e-dd4c-4704-8576-0e055b6fabee.jpg" width="200">

## Transmitter configuration:
* Enable PPM 
* Assign desired joystick to channel 1(steering) and channel 2(throttle)

## :control_knobs: Calibration:
Proceed with [calibration](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration) for better control.<br>
This variant is using the [deadband](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration#deadband) parameter to prevent jitter around 0 input due to noise. 

## :toolbox: Troubleshooting:

If the board is [beeping](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Diagnostics)
* Check the number of channels, even if you transmitter only handles 6 channels, you receiver might transmit more channels 
* Make sure you enabled PPM on your transmitter
* Make sure you use the PPM port on your receiver
* Make sure you are using the sensor cable(left=CONTROL_PPM_LEFT or right=CONTROL_PPM_RIGHT) selected in config.h
* On some boards the wire colors might differ, try the blue wire
* You might have a defective MCU input, a missing 101 smd resistor or with too high resistance (e.g. [issue](https://github.com/EFeru/hoverboard-firmware-hack-FOC/issues/244)), you can configure the firmware to work on the other cable

If you get unwanted movements, check the wiring section.