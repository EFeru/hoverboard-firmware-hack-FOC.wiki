Debug Serial will allow you to get information from the board as Human readable ASCII output to:
* Calibrate the battery voltage reading
* Calibrate the temperature reading
* See input Calibration results
* Debug
* Plot the results


## Wiring:
* Connect GND and RX of a 3.3v uart-usb/FTDI adapter to the left (USART2) or right sensor board cable (USART3) depending on config.h settings

⚠ Red wire from sensor cable delivers 15v !!!

## Output:

Use a serial terminal/monitor to read the output at 115200 bauds (could be 38400 bauds if you use a previous version of the firmware).<br />
DEBUG_SERIAL_ASCII output is:
`in1:345 in2:1337 cmdR:0 cmdL:0 BatADC:0 BatV:0 TempADC:0 Temp:0\n`

|Field|Ouput|
|---|---|
|in1|Input1|
|in2|Input2|
|cmdR|Right Wheel Speed Command (not the measured speed)|
|cmdL|Left Wheel Speed Command (not the measured speed)|
|BatADC|Battery adc-value measured by mainboard|
|BatV|Battery calibrated voltage multiplied by 100 for verifying battery voltage calibration|
|TempADC|For board temperature calibration|
|Temp|Temperature in celcius for verifying board temperature calibration|