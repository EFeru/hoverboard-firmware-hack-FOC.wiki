Most of the Hoverboard mainboards use a 10S2P LIPO Batteries (36v Nominal - 42v Charged ).<br />
If you want to use a battery with less or more cells in parallel, change BAT_CELLS parameter in config.h (10 by default).<br />
Batteries up to 12S have been used safely in the community, but do it at your own risk.


## Battery level low alerts:
|Level|Single Cell Voltage|Beeps|On/Off|Sideboard Led|
|---|---|---|---|---|
|LVL5|3.9v|||Green blink|
|LVL4|3.8v|||Yellow|
|LVL3|3.7v|||Yellow blink|
|LVL2|3.6v|Slow beeps|BAT_LVL2_ENABLE|Red|
|LVL1|3.5v|Fast beeps|BAT_LVL1_ENABLE|Red Blink|
|DEAD|3.37v|Shutdown||Off|

You can adjust the levels to your needs in config.h.

## Calibration:
Battery voltage has to be calibrated to have a more accurate reading, for this you need [Debug Serial](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Debug-Serial) to be active
* Measure battery voltage with a multimeter and write the value * 100 to parameter BAT_CALIB_REAL_VOLTAGE in config.h
* Turn the board on and wait for a few minutes for the Battery ADC to stabilize
* Read value BatAdc or 5 from Debug Serial Output and write it to parameter BAT_CALIB_ADC in config.h
* Save, compile and flash the board
* Value BatV or 6 in Debug Serial should match with the measured battery voltage now

## Troubleshooting:
If the board is beeping
* Make sure you have updated the number of cells in config.h if you use a battery with less parallel cells
* With a battery of low quality/health, pulling a lot of current will result in a big battery voltage drop and can lead the board to turn off

If the board shuts down and won't restart
* The battery BMS will shut the power off if too much current is being drawn
* The battery BMS will shut the power off if battery is fully charged and too much current is flowing back (regenerative braking)

You will have to unplug the battery and plug it again.


