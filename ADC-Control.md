This variant can be used with potentiometers or hall sensors.

# Wiring:
* Connect blue wire (ADC1) to steering and green wire (ADC2) to speed. Those are the wires from left sensor board cable.
* If you don’t need steering, also connect blue wire to your input, and set **STEERING_COEFFICIENT** to 0 in config.h, you will be able to use auto calibration
* 100k Pull down resistors connected to ground are recommended to prevent issues when inputs are floating (wire is cut or disconnected)

⚠ Use 3.3v from programming port or a voltage regulator, don’t use red wire it delivers 15v

Proceed with calibration [calibration](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/wiki/Calibration) procedure. 

# Extra Features
## Setup current and speed limit:
* press the power button for more than 5 sec and immediately after the beep sound press one more time shortly
* move and hold the pots to a desired limit position for Current(ADC1) and Speed(ADC2), maximum being the values you have put in config.h
* press the power button to confirm or wait for the 10 sec timeout

⚠The settings will be stored in flash memory and will be erased only if you fully delete memory before flashing.<br />
An alternative to bypass those settings is to change **FLASH_WRITE_KEY** in config.h to a value different than 0x1234.

## Support of extra buttons:
Uncomment #define **SUPPORT_BUTTONS_RIGHT** to use right sensor board cable for button inputs. Disable DEBUG_SERIAL_USART3!
Variables button1 and button2 can be later used to implement different behavior


