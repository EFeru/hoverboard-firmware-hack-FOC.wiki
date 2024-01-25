2 custom firmwares are available for flashing the sideboards that are coming with the hoverboard mainboards.<br>
<img src="https://github.com/EFeru/hoverboard-sideboard-hack-GD/blob/main/docs/pictures/sideboard_pinout.png" width="400">
<img src="https://github.com/EFeru/hoverboard-sideboard-hack-STM/blob/main/docs/pictures/sideboard_pinout.png" width="400">

Those sideboards handle:
* Leds 1/2/3 to show battery status for any variant except the transpotter variant
* Led 5 for reverse and braking with [Hovercar variant](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Variant-HOVERCAR#features)
* Optical sensors that can let you turn on/off some of the features (e.g. [Hovercar variant](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Variant-HOVERCAR#features) )
* RC receiver with iBUS protocol can be connected to the AUX serial Rx pin ([Hovercar variant](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Variant-HOVERCAR))
* An Inertial Measurement Unit that is meant to be used with the [Hoverboard variant](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Variant-HOVERBOARD) ( ⚠️ The balancing is not implemented yet ⚠️ )

Those are not meant to control motors.

The [GD](https://github.com/EFeru/hoverboard-sideboard-hack-GD) firmware can be used on boards with following chips:
* GD32F130C6T6
* GD32F130C8T6

The [STM](https://github.com/EFeru/hoverboard-sideboard-hack-STM) firmware can be used on boards with following chips:
* STM32F103C8T6
* GD32F103C8T6

⚠️ Don't mix mainboards and sideboards that don't belong together unless you checked the polarity on the connectors is not reversed ⚠️

Those boards can have different IMUs, not all are fully supported:
|IMU|Datasheet|Raw<br>Accel.<br>Data|Raw<br>Gyro<br>Data|DMP<br>Available|DMP<br>Supported|Comment|
|---|---|---|---|---|---|---|
|MPU6050|[Link](https://drive.google.com/file/d/18vX9rTdYyMq_d8UrNVVwJXw5FshfTLZK/view?usp=sharing)|✔️|✔️|✔️|✔️||
|MPU6050C||✔️|✔️|✔️|✔️|same as MPU6050C?|
|MPU6052C|[Link](https://drive.google.com/file/d/1DTTw_TAknE0gYZlfTOdOnHFEFR6pCwcD/view?usp=sharing)|✔️|✔️|✔️|✔️||
|MPU6050A|[Link](https://drive.google.com/file/d/18sDOIVKMPTfs7OsJj31l4oNfDKk8KAgi/view?usp=sharing)|✔️|✔️|✔️|❌|It's actually an ICM-20689<br>Raw data available if DMP disabled in config.h|
|ICM-20618|[Link](https://drive.google.com/file/d/1RLuxX0PmOjwHCFR1ZKVVQZFzVGuWybMw/view?usp=sharing)|❓|❓|✔️|❓|
|ICM-20630||||||
|ICM-20681||||||
|BNO055||||||

The Digital Motion Processor handles the calculation of Euler Angles and Quaternions.<br>
<br>

If you find a board with a different IMU, please use the debug variant and try:
- a command : you should see raw Accelerometer data, if you see non zero data, it proves the firmware supports the Accelerometer
- g command : you should see raw Gyroscope data, if you see non zero data, it proves the firmare supports the Gyroscope 
- e command : you should see Euler angles, if you see non zero data, it proves the firmware supports the DMP

Please share your findings so that we can enrich the wiki.

 

