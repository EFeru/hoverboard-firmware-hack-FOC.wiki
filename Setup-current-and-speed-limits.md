## :zap: Current Limit
I_MOT_MAX parameter is the maximum single motor current limit in Amps. It uses the phase current and is only valid for FOC control type.<br>
I_DC_MAX parameter is the maximum stage 2 DC Link current limit in Amps. It uses the DC current and is the only current protection for Commutation and Sinusoidal control types. Above this value, current chopping is applied.<br>

To avoid both current limitation to compete when using FOC, set I_DC_MAX to I_MOT_MAX + 2A.<br>

Some boards are missing the components to measure the DC Link current, so the current measured on PC0/PC1 will be zero, this means current limiting won't work with Commutation and Sinusoidal, FOC control type should be used in this case.<br>
<img src="https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/mainboard_pinout.png" width="700"><br>

⚠ Current and speed limits will be stored in flash memory if you set them up on the go or if you do the auto-calibration, so changing it in config.h file won't have any effect anymore. It will be only erased from flash memory if you fully delete memory before flashing.<br>
An alternative to bypass those settings is to change **FLASH_WRITE_KEY** in [config.h](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/master/Inc/config.h).

## :o: Speed Limit
You can adjust N_MOT_MAX in [config.h](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/master/Inc/config.h) file to decrease/increase the speed limit(RPMs).<br>

⚠ Current and speed limits will be stored in flash memory if you set them up on the go or if you do the auto-calibration, so changing it in config.h file won't have any effect anymore. It will be only erased from flash memory if you fully delete memory before flashing.<br>
An alternative to bypass those settings is to change **FLASH_WRITE_KEY** in [config.h](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/master/Inc/config.h).

This is only limiting the speed, the speed you will actually reach depends on:
* The [battery](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Battery) you are using, higher voltage will result in higher speed
* [Control type/Control mode](https://github.com/EFeru/hoverboard-firmware-hack-FOC#foc-firmware), FOC is slower than Sinusoidal Control Type as it limits PWM duty cycle to ~90% for current measurement, but it's more efficient and makes freewheeling possible
* [Phase advance/Field weakening](https://github.com/EFeru/hoverboard-firmware-hack-FOC#field-weakening--phase-advance) can help operate the motor at higher than rated speed, but it also consumes a lot more current as it's less efficient, and can trigger the overvoltage protection of your BMS when braking
* Type of [wheel/wiring](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Hoverboard-Wheels) and wiring, Delta wiring will result in higher speed
* The [input calibration](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration), proper calibration will make sure you use the full input range
* [Speed coefficient](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Parameters#coefficients)
* [Current limit](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Setup-current-and-speed-limits#zap-current-limit)

Be aware that the firmware has a hard limit of 2000 RPMs to prevent overflows.<br>
This [issue](https://github.com/EFeru/hoverboard-firmware-hack-FOC/issues/86) explains how to reach high speeds, but use it at your own risk.<br>
The speed can overshoot the limit, this is a known [issue](https://github.com/EFeru/hoverboard-firmware-hack-FOC/issues/132).<br>

## :gear: Setting up the Current and Speed limits on the go
This feature lets you change the Max Current(I_MOT_MAX) and Max Speed(N_MOT_MAX) on the go without having to modify [config.h](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/master/Inc/config.h) and flash the board
* press the power button for more than 5 sec and immediately after the beep sound press one more time shortly
* move and hold the pots to a desired limit position for Max Current(INPUT1) and Max Speed(INPUT2), maximum being the values you have put in config.h
* press the power button to confirm or wait for the 10 sec timeout

⚠ Current and speed limits will be stored in flash memory if you set them up on the go or if you do the auto-calibration, so changing it in config.h file won't have any effect anymore. It will be only erased from flash memory if you fully delete memory before flashing.<br>
An alternative to bypass those settings is to change **FLASH_WRITE_KEY** in [config.h](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/master/Inc/config.h).

## :keyboard: Debug Protocol
Another way to change those settings without flashing the board is the [debug protocol](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Debug-Serial#debug-protocol). You will be able to change the settings via commands through the serial port.