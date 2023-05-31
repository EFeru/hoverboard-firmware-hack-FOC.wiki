### The board is not turning ON, you can't hear the power stage buzz noise, there is no melody, the led on the mainboard is OFF
* the top TIP127 mosfet might be defective (Q2 in [schematics](https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/main/docs/20150722_hoverboard_sch.pdf))
<br>

### The board is not turning ON, you hear the power stage buzz noise, there is no melody, the led on the mainboard is OFF
* Can happen if you haven't [flashed](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Compiling-and-flashing-the-firmware) the chip properly, make sure you hold the button while flashing so the chip is always powered
* The chip might be defective, can you connect to it with [st-link utility](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/How-to-Unlock-MCU-Flash) while keeping the button pressed? Even if you feed the board with 3.3v from the st-link ?
* The 5v or 3.3v dc-dc converters could be defective, you can usually find the same dc-dc converters on the sideboards
* If the board draws more than 100mA in idle, it's probably broken
<br>

### The board is not turning ON, you hear the power stage buzz noise, there is no melody, the led on the mainboard is ON
* If the led on the mainboard is ON when you press the button, but the board doesn't stay ON when you release the button, you might want to check if you have [another variant](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Firmware-Compatibility#mainboard) of the board
<br>

### The board is turning ON as soon as the battery or charger is connected, and there is a continuous beep after the melody when you try to turn it OFF
* The top TIP127 mosfet is probably shorted (Q2 in [schematics](https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/main/docs/20150722_hoverboard_sch.pdf)). Use a multi-meter to check the continuity between drain and source. If your multi-meter beeps, the mosfet is shorted so you need to replace it
<br>

### The board is not turning OFF when pressing the ON/OFF button
* It can happen when the battery [voltage](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Battery) is too low
<br>

### When plugging in the battery, the XT60 connector burns
* It could be at least 2 mosfets of the same half-bridge/phase are shorted. Use a multi-meter to check the continuity between drain and source. If your multi-meter beeps, the mosfet is shorted so you need to replace it
<br>

### You are unable to unlock the chip or flash the firmware
* Check [this](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Compiling-and-flashing-the-firmware#troubleshooting) section
<br>

### The board turns ON/OFF/ON/OFF.....
* Make sure all option bytes are checked in [st-link utility](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/How-to-Unlock-MCU-Flash#troubleshooting)
<br>

### The board is turning OFF
* Check the [Battery troubleshooting section](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Battery#toolbox-troubleshooting)
<br>

### The board beeps
* Check [Diagnostics section](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Diagnostics)
* Please also check in the Wiki the troubleshooting section of the variant you are using
<br>

### The board turns ON, there is no double beep after the Power On melody, there are no error beeps, wheels are not spinning
* Make sure you did proper [Auto-Calibration](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Input-Calibration#auto-calibration) 
* Don't use a jumper wire instead of the ON/OFF button, firmware will run only when this input is released
<br>

### Wheels are not spinning in a smooth/normal way, or spin at maximum speed with speed mode
* You board might have phases/hall wires mapped in a different way, check [firmware compatibility section](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Firmware-Compatibility#toolbox-troubleshooting)
<br>