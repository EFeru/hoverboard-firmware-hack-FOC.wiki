This wiki page explains how to unlock the flash of an STM32 or a GD32 to allow re-flashing with a custom firmware.

### ⚠️ WARNING ⚠️ 
It's not possible to dump the original firmware and flash it later.<br>
This procedure will erase the stock MCU firmware irreversibly! Perform these steps at your own risk!

Make sure you hold the power button while unlocking the chip, as the STM will release the power latch and switch itself off.<br>

# Method 1: Using ST-Link Utility

* Step 1: Download and install the [ST-Link Utility](https://www.st.com/en/development-tools/stsw-link004.html)
* Step 2: Connect the ST-Link programmer to the MCU programming pins GND, SWDIO, SWCLK. Connect the 3V3 pin only if your MCU is not powered externally.
* Step 3: Open the ST-Link utility and press `Connect to target`

![unlock1](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/wiki_unlock/unlock_mcu_1.png)

* Step 4: If you get the message `Can not read memory!` the MCU is most probably locked
* Step 5: Go to `Target` and click `Option Bytes` 

![unlock2](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/wiki_unlock/unlock_mcu_2.png) 

* Step 6: Select **Disable** in `Read Out Protection` drop-down menu, enable following option bytes and click `Apply`
![image](https://user-images.githubusercontent.com/20670049/204760632-2c34a410-8f81-4047-af29-b0386676ff55.png)

* Step 7: Click `Connect to target`

![unlock4](https://github.com/EmanuelFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/wiki_unlock/unlock_mcu_4.png)

* Step 8: If you see the window above, then you have successfully unlocked your MCU. You can now flash the MCU.

<br>⚠️ Make sure you disconnect st-link utility if you are using another tool for flashgin the firmware later<br>

## :toolbox: Troubleshooting
If you get funny, unexpected behavior from your board after flashing (see this [thread](https://github.com/EmanuelFeru/hoverboard-sideboard-hack-GD/issues/3)), it is most likely that the unlocking process did not succeed properly. To fix it follow these steps:
* Step 1: Lock the GD32 following the Steps above in reverse order
* Step 2: Unlock the GD32 as described above, however at Step 6, check all the boxes for `User configuration option bytes`
* Step 3: Click `OK` if you get any error/warning.
* Step 4: Flash the firmware

See this [video](https://youtu.be/Ow7Ydd3a66c)<br>

Please also check [this](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Compiling-and-flashing-the-firmware#troubleshooting).

# Method 2: Using Ubuntu/Linux

* Step 1: Install the [ST-Flash Utility](https://github.com/texane/stlink)
* Step 2: Install [OpenOCD](https://zoomadmin.com/HowToInstall/UbuntuPackage/openocd)
* Step 3: Connect the ST-Link programmer to the MCU programming pins GND, SWDIO, SWCLK. Connect the 3V3 pin only if your MCU is not powered externally.
* Step 4: Open a terminal and send the following OpenOCD command:
```
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg -c init -c "reset halt" -c "stm32f1x unlock 0"
```
* Step 5: If that does not work. Try:
```
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg -c init -c "reset halt" -c "mww 0x40022004 0x45670123" -c "mww 0x40022004 0xCDEF89AB" -c "mww 0x40022008 0x45670123" -c "mww 0x40022008 0xCDEF89AB" -c "mww 0x40022010 0x220" -c "mww 0x40022010 0x260" -c "sleep 100" -c "mww 0x40022010 0x230" -c "mwh 0x1ffff800 0x5AA5" -c "sleep 1000" -c "mww 0x40022010 0x2220" -c "sleep 100" -c "mdw 0x40022010" -c "mdw 0x4002201c" -c "mdw 0x1ffff800" -c targets -c "halt" -c "stm32f1x unlock 0"
```
```
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg -c init -c "reset halt" -c "mww 0x40022004 0x45670123" -c "mww 0x40022004 0xCDEF89AB" -c "mww 0x40022008 0x45670123" -c "mww 0x40022008 0xCDEF89AB" -c targets -c "halt" -c "stm32f1x unlock 0"
```

