Variants are a set of parameters to configure FOC firmware for a specific use.
* Platformio - Remove the semicolon in front of the desired Variant in [platformio.ini](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/master/platformio.ini) file
* Others - Uncomment the desired Variant by removing the leading // in Variant selection section of [config.h](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/eb20cc0acad0da91ead7d207fa6a83f1778f03e1/Inc/config.h#L12) file

|<sub>VARIANTS</sub>|[<sub>ADC</sub>](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-ADC)|<sub>[USART](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-USART)</sub>|<sub>[NUNCHUK](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-Nunchuk)</sub>|[<sub>PPM</sub>](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-PPM)|[<sub>PWM</sub>](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-PWM)|[<sub>IBUS</sub>](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-IBUS)|<sub>[HOVERCAR](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-HOVERCAR)</sub>|<sub>[TRANSPOTTER](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-TRANSPOTTER)</sub>|<sub>[SKATEBOARD](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-SKATEBOARD)</sub>|<sub>[HOVERBOARD](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Variant-HOVERBOARD)</sub>|
|---|---|---|---|---|---|---|---|---|---|---|
|<sub>CONTROL</sub>|<sub>ADC</sub>|<sub>USART</sub>|<sub>I2C</sub>|<sub>PPM<sub>|<sub>PWM</sub>|<sub>USART</sub>|<sub>ADC</sub>|<sub>ADC</sub>|<sub>PWM</sub>|<sub>USART</sub>|
|<sub>DEFAULT<br>CABLE</sub>|<sub>LEFT</sub>|<sub>RIGHT</sub>|<sub>RIGHT</sub>|<sub>RIGHT</sub>|<sub>RIGHT</sub>|<sub>RIGHT</sub>|<sub>LEFT</sub>|<sub>LEFT</sub>|<sub>RIGHT</sub>|<sub>BOTH</sub>|
|<sub>CONTROL MODE</sub>|<sub>VOLTAGE</sub>|<sub>VOLTAGE</sub>|<sub>VOLTAGE</sub>|<sub>VOLTAGE</sub>|<sub>VOLTAGE</sub>|<sub>VOLTAGE</sub>|<sub>TORQUE</sub>|<sub>TORQUE</sub>|<sub>TORQUE</sub>|<sub>VOLTAGE</sub>|
|<sub>INPUT<br>CMD1<br>CMD2</sub>|<sub><BR>POT<BR>POT</sub>|<sub><BR><BR></sub>|<sub><BR>MID POT<BR>MID POT</sub>|<sub><BR>MID POT<BR>MID POT</sub>|<sub><BR>MID POT<BR>MID POT</sub>|<sub><BR>MID POT<BR>MID POT</sub>|<sub><BR>POT<BR>POT</sub>|<sub><BR>POT<BR>MID POT</sub>|<sub><BR>N/A<BR>MID POT</sub>|<sub><BR>SIDEBOARD<BR>SIDEBOARD</sub>|
|<sub>MIXER<br>CMD1<br>CMD2</sub>|<sub><BR>STEER<BR>SPEED</sub>|<sub><BR>STEER<BR>SPEED</sub>|<sub><BR>STEER<BR>SPEED</sub>|<sub><BR>STEER<BR>SPEED</sub>|<sub><BR>STEER<BR>SPEED</sub>|<sub><BR>STEER<BR>SPEED</sub>|<sub><BR>BRAKE<BR>THROTTLE</sub>|<sub><BR>DISTANCE<BR>STEER</sub>|<sub><BR>N/A<BR>THROTTLE/BRAKE</sub>|<sub><BR>ANGLE LEFT<BR>ANGLE RIGHT</sub>|
|<sub>AUTO<BR>CALIBRATION</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>NO</sub>|<sub>YES</sub>|<sub>NO</sub>|
|<sub>CURRENT<BR>MAX SPEED<BR>LIMIT</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>YES</sub>|<sub>NO</sub>|<sub>YES</sub>|<sub>NO</sub>|

For the configuration/customizing of the variants, please check each variant's wiki page.

# Dual Inputs
The firmware supports the input to be provided from two different sources connected to the Left and Right cable, respectively. To enable dual-inputs functionality uncomment `#define DUAL_INPUTS` in config.h for the respective variant. Various dual-inputs combinations can be realized as illustrated in the following table:
| Left | Right | Availability |
| --- | --- | --- |
| ADC<sup>(0)</sup> | UART<sup>(1)</sup> | VARIANT_ADC |
| ADC<sup>(0)</sup> | {PPM,PWM,iBUS}<sup>(1)</sup> | VARIANT_{PPM,PWM,IBUS} |
| ADC<sup>(0)</sup> | Sideboard<sup></sup><sup>(1*)</sup> | VARIANT_HOVERCAR |
| UART<sup>(0)</sup> | Sideboard<sup>(1*)</sup> | VARIANT_UART |
| UART<sup>(1)</sup> | Nunchuk<sup>(0)</sup> | VARIANT_NUNCHUK |

<sup>(0)</sup> Primary input: this input is used when the Auxilliary input is not available or not connected.<br/>
<sup>(1)</sup> Auxilliary input: this inputs is used when connected or enabled by a switch<sup>(*)</sup>. If the Auxilliary input is disconnected, the firmware will automatically switch to the Primary input. Timeout is reported **only** on the Primary input.

With slight modifications in config.h, other dual-inputs combinations can be realized as:
| Left | Right | Possibility |
| --- | --- | --- |
| Sideboard<sup>(1*)</sup> | UART<sup>(0)</sup> | VARIANT_UART |
| UART<sup>(0)</sup> | {PPM,PWM,iBUS}<sup>(1)</sup> | VARIANT_{PPM,PWM,IBUS} |
| {PPM,PWM,iBUS}<sup>(1)</sup> | Nunchuk<sup>(0)</sup> | VARIANT_{PPM,PWM,IBUS} |
