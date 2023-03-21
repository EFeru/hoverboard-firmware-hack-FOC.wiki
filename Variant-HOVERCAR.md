# Overview

<p align="center">
<img width="800" src="https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/wiki_hovercar/hovercar_pic.png">
</p>

# Schematic

<p align="center">
<img width="1000" src="https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/wiki_hovercar/hovercar_schematic.png">
</p>

# Transmitter

<p align="center">
<img width="800" src="https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/wiki_hovercar/hovercar_rc.png">
</p>

# Components:
- Hoverboard

- Spare Mainboard Kit:
https://s.click.aliexpress.com/e/_dUoKbLT

- Kettler Kettcar Daytona Air:
https://bit.ly/2JKZMdp<br/>
Other models from here can also fit:
https://intl.toys.kettler.net/en/produkte/katalog/n/0/kettcar-1/0/0.html

- ST Link  V2 Programmer:
https://www.banggood.com/custlink/3KKmMaNnvR

- 2 x Pedals: 
https://www.banggood.com/custlink/mmG32e8i46<br/>
https://www.banggood.com/custlink/DKK326ISBM<br/>
or<br/>
https://bit.ly/34iTZoL<br/>
https://www.banggood.com/custlink/vGGmMa4kjb<br/>
https://www.banggood.com/custlink/mKDDka4kjf<br/>


- Front LEDs:
https://www.banggood.com/custlink/G3mKMo0qBd<br/>
https://www.banggood.com/custlink/3KKmqa0qec

- Other possible front LEDs:
https://www.banggood.com/custlink/KmKGzoB2BP<br/>
https://www.banggood.com/custlink/KKKGzOezBi

- Wires:
https://www.banggood.com/custlink/vD3Dqo6wtz

- Connectors: 
https://www.banggood.com/custlink/vDKDqLe2gU<br/>
https://www.banggood.com/custlink/Dvm32agzB7

- M5 Bolts and Nuts:
https://www.banggood.com/custlink/Kvvm2AIwdp<br/>
https://www.banggood.com/custlink/mDvmza4fPF

- Plywood: can be found in the local hardware stores.

### Optional

- DC-DC converter LM2596HV:
https://s.click.aliexpress.com/e/_ATlz43

- Servo min. 25kg:
https://www.banggood.com/custlink/vvDdP7tGZ2

- RC transmitter<br/>
Flysky i6S: https://www.banggood.com/custlink/3KvdPnfDPc <br/>
Flysky i6X: https://www.banggood.com/custlink/KmDy5swKPD

- RC receiver:<br/>
Flysky FS-iA6B: https://www.banggood.com/custlink/KD3RFswKcT

## :gear: Configuration/Parameters
Voltage [Control Mode](https://github.com/EFeru/hoverboard-firmware-hack-FOC#foc-firmware) is used by default.<br>
* ADC_ALTERNATE_CONNECT : to swap the inputs, in case you cannot do it physically
* ADC_PROTECT_THRESH : to adjust the threshold below/above the MIN/MAX ADC values that will trigger ADC protection
* ADC_PROTECT_TIMEOUT : number of wrong / missing input commands before safety state is taken

The default [control mode](https://github.com/EFeru/hoverboard-firmware-hack-FOC#foc-firmware) is VOLTAGE mode, for freewheeling, change it in config.h to TORQUE MODE (TRQ_MODE)

### :control_knobs: Calibration:
Proceed with [calibration](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration) for better control.<br>
With this variant, the auto-calibration is expecting 2 normal pots, and will reject the calibration if an input is missing or is of incorrect type (e.g. mid-resting pot). <br>
You can change the type of input1(brake) to 0 to disable it if you have a mechanical brake and don't need this input. But you won't be able to use it to reverse anymore.

### :rocket: Features:
| Feature       | Mode | How to use it |
| ------------- | -----| ------------- |
| Reverse  | All | Double-pressing brake at standstill will activate reverse|
| Switch Control Mode | All | Pressing the left optical sensor on the sideboard will switch the control mode (Voltage, Speed, Torque)|
| Field Weakening | All | Pressing the right optical sensor on the sideboard turns Field Weakening ON/OFF|
| Cruise Control | All | If CRUISE_CONTROL_SUPPORT parameter is enabled, pressing the right optical sensor on the sideboard will turn Cruise Control ON/OFF instead of field weakening<br>If you are not using the sideboard, and SUPPORT_BUTTONS and SUPPORT_BUTTONS_LEFT parameters are enabled, pressing a button connected between GND and blue wire on the left sensor board cable will turn Cruise Control ON/OFF<br>When turning Cruise Control ON, firmware will hold current measured speed. Using Cruise Control at at standstill(0 speed) will lock the wheels.Braking will disable Cruise Control|
| Standstill hold | VOLTAGE<br>TORQUE | If STANDSTILL_HOLD_ENABLE parameter is enabled, motors will hold the position when standtill is reached|
| Electric Brake | TORQUE | If ELECTRIC_BRAKE_ENABLE parameter is enabled, it will replace "freewheel" with a constant braking when the input torque(throttle) request is 0.It only makes sense in Torque mode<br>Parameter ELECTRIC_BRAKE_MAX can be used to set the Maximum electric brake to be applied when input torque request is 0 (pedal fully released)<br>Parameter ELECTRIC_BRAKE_THRES is the threshold below at which the electric brake starts engaging|

### :toolbox: Troubleshooting:
- The wheels oscillate when braking: this is normal behavior when there is no load, it won't happen with the wheels on the ground.<br>
[![video](https://i.ytimg.com/vi/MK6H8DIdAH8/hqdefault.jpg?sqp=-oaymwEcCNACELwBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLB4qd4n8jzw-r9MVAx0dDcU3cN72g)](https://www.youtube.com/watch?v=MK6H8DIdAH8)
- If when pressing the brake wheels accelerate, your board probably as a different mapping for hall sensors, firmware measures a speed with opposite sign
- If wheels are not spinning or you get 2 [beeps](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Diagnostics), make sure you have done proper [calibration](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration).
- One or both wheels are not stopping after you release the throttle : this won't happen with wheels on the ground/with load


