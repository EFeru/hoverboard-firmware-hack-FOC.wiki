This variant can be used with Wii Nunchuk (not the Wiimote).

## Wiring:
* Connect blue wire to SCL and green wire to SDA on right sensor board cable(shorter)
* ⚠ 100k Pull up resistors connected to 3.3v are recommended to prevent the board to go full speed if nunchuk is disconnected

|SCL|--|3.3v|
|-|-|-|
|GND|--|SDA|

Recommendation: Nunchuk Breakout Board https://github.com/Jan--Henrik/hoverboard-breakout

⚠️ Red wire from sensor cable delivers 15v !!!
Use 3.3v from programming port or a voltage regulator.

## Calibration:
Proceed with [calibration](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration) for better control.

## Troubleshooting:

If the board is [beeping](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Diagnostics)
* On some boards the wire colors might differ, try switching blue and green cable
* Keep cable short, use shielded cable, use ferrits, stabilize voltage in nunchuk


