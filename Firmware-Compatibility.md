# Mainboard
The mainboards with a [STM32F103RCT6](https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/master/docs/literature/%5B10%5D_STM32F103xC_datasheet.pdf)/STM32F103RET6 or a [GD32F103RCT6](https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/master/docs/literature/%5B11%5D_GD32F103xx-Datasheet-Rev-2.7.pdf) should be supported by this firmware.<br>
<img src="https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/mainboard_pinout.png" width="700"><br>
For the reverse-engineered schematics of the mainboard, see [20150722_hoverboard_sch.pdf](https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/master/docs/20150722_hoverboard_sch.pdf).<br>

Some boards have 6 wires on the hall sensors cable, with an additional white wire.<br>
For those you can use the alternate mapping by changing parameter BOARD_VARIANT in [config.h](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/master/Inc/config.h)<br>
⚠️ The sideboard on the right hand side is powered with battery voltage on those boards⚠️

It could be that your mainboard was designed differently, please check if the pin mapping is matching with the one in this [section](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Firmware-Compatibility#pin-mapping).

## :toolbox: Troubleshooting
* Motors are cogging/not running in a smooth way - please try to swap the phases. Usually, color-correct mapping (blue to blue, green to green, yellow to yellow) works fine. However, some hoverboards have a different layout then others, and this might be the reason your motor isn't spinning well. It could also be that a defective mosfet is not turning ON
* In speed mode, wheels are running at maximum speed - find the right mapping for hall sensors, firmware probably measures a speed with opposite sign
* With hovercar variant in torque mode, braking actually accelerates - find the right mapping for hall sensors, firmware probably measures a speed with opposite sign
* If you have a problem on a single motor, try to swap the motors to understand if the problem is coming from the board or the wheel. Some boards have a different phase mapping or current sensing on one the wheels (discussed [here](https://github.com/EFeru/hoverboard-firmware-hack-FOC/issues/230) )

In general, if you have doubts about you mainboard's compatibility:
* Try sinusoidal control type with ADC variant first for your tests, this will prove phases/halls are mapped to the right pins
* Then try FOC control type and voltage mode with ADC variant, this will prove phase current sensing is also working fine, this is mandatory for FOC
* Then you can try FOC control type and Speed control mode with ADC variant, this will prove the phases/hall sensor sequence is correct and speed/direction measurement is accurate

## Pin Mapping
This is the pin mapping this firmware is using, you might have to adapt it to your board variant in [defines.h](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/master/Inc/defines.h) file

|Name|Pin<br>Board Variant 0|Alternate Mapping<br>Board Variant 1|Comment|
|---|---|---|---|
|SWCLK|PA14||Used for programming|
|SWDIO|PA13||Used for programming|
|TX/ADC1/PWM|PA2||Left sensor cable|
|RX/ADC2/PWM/PPM/IBUS|PA3||Left sensor cable|
|TX/SCL/PWM|PB10||Right sensor cable|
|RX/SDA/PWM/PPM/IBUS|PB11||Right sensor cable|
|LED|PB2||Missing on some of the boards|
|BUZZER|PA4|PC13|Used for [diagnostic](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Diagnostics) beeps<br>Missing on some of the boards|
|HALL LEFT U|PB5|||
|HALL LEFT V|PB6|||
|HALL LEFT W|PB7|||
|HALL RIGHT U|PC10|||
|HALL RIGHT V|PC11|||
|HALL RIGHT W|PC12|||
|PHASE LEFT U HIGH|PC6|||
|PHASE LEFT U LOW|PA7|||
|PHASE LEFT V HIGH|PC7|||
|PHASE LEFT V LOW|PB0|||
|PHASE LEFT W HIGH|PC8|||
|PHASE LEFT W LOW|PB1|||
|PHASE RIGHT U HIGH|PA8|||
|PHASE RIGHT U LOW|PB13|||
|PHASE RIGHT V HIGH|PA9|||
|PHASE RIGHT V LOW|PB14|||
|PHASE RIGHT W HIGH|PA10|||
|PHASE RIGHT W LOW|PB15|||
|LEFT_DC_CUR|PC0||Used to measure Left motor DC current with a 3.5mΩ or 2x7mΩ shunts<br>Missing on some of the boards, so no dc current limitation|
|LEFT_U_CUR|PA0||Used to measure phase current for FOC through low-side Mosfet RDSon as shunt resistor|
|LEFT_V_CUR|PC3||Used to measure phase current for FOC through low-side Mosfet RDSon as shunt resistor|
|RIGHT_DC_CUR|PC1||Used to measure Right motor DC current with a 3.5mΩ or 2x7mΩ shunts<br>Missing on some of the boards, so no dc current limitation|
|RIGHT_U_CUR|PC4||Used to measure phase current for FOC through low-side Mosfet RDSon as shunt resistor|
|RIGHT_V_CUR|PC5||Used to measure phase current for FOC through low-side Mosfet RDSon as shunt resistor|
|DCLINK|PC2|PA1|Used to measure Battery voltage with adc through a voltage divider|
|OFF|PA5|PC15|Used to maintain the latch on, released to power off|
|BUTTON|PA1|PB9|To power on/off<br>To trigger [auto-calibration](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration#auto-calibration)<br>To set current and speed limits [on the go](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Setup-current-and-speed-limits#gear-setting-up-the-current-and-speed-limits-on-the-go)<br>To change cable length on [transpotter](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Variant-TRANSPOTTER#cable-length)|
|CHARGER|PA12|PA11|Not used in the firmware at the moment|


# Other boards
## Artery boards
Those boards are the cheapest and more common ones available on Aliexpress now, it has a AT32F403RCT6 or AT32F413RCT7 chip, but is not compatible with FOC firmware. Please check following firmware for [AT32F403RCT6](https://github.com/cloidnerux/hoverboard-firmware-hack) and [AT32F413RCT7](https://github.com/thanek/hoverboard-firmware-hack).<br>
 
<img src="https://raw.githubusercontent.com/cloidnerux/hoverboard-firmware-hack/master/pinout.png" width="700">

## Splitboards
For split boards with a STM32F130C8T6, GD32F130C8T6 or GD32F130C6T6 chip, please check following [Firmware](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x).<br>

<img src="https://github.com/flo199213/Hoverboard-Firmware-Hack-Gen2/blob/master/Hardware_Overview_small.png" width="500"><br>
For split boards with a GD32F103C8T6, please check following [Firmware](https://github.com/JohMah/Hoverboard-JC2015.7.31.V2.0-Hack)<br>

<img src="https://user-images.githubusercontent.com/3137332/43365339-733124a0-9323-11e8-897e-572af14a56d6.jpg" width="300"><br>
For split boards with a MM32SPIN05/06/25, please check following [Firmware](https://github.com/AILIFE4798/Hoverboard-Firmware-Hack-Gen2.x-MM32)<br>

<img src="https://github.com/EFeru/hoverboard-firmware-hack-FOC/assets/142502122/7b4061b9-91ce-4163-917d-81c01e4ccb24" width="600"><br>
For split boards with a GD32F130K6 chip, please check the progress on following [repository](https://github.com/JRomainG/GD32F130K6-hoverboard-hack).<br>

<img src="https://github.com/JRomainG/GD32F130K6-hoverboard-hack/blob/master/images/sideboard.jpg" width="500">