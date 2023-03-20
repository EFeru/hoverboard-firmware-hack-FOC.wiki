Hoverboard wheels come in many different sizes, printings, tires and power ratings.<br>

Disclaimer: the table below is work in progress and will be updated later.
| Picture<br> | Size <br> | Tire<br>Type  | Tire<br>Size | Power<br>Rating  | Magnet<br>Size | Parallel<br>Wires | 
| ------- | ----- | ----- | ---- | ------ | ----- | ----- |
| <img src="https://drive.google.com/thumbnail?id=1jtvE9XcDBZis_5XwyugJQvqIJD7z01X2" width="120"> | 4.5"  | Solid | ??????    | 180W |  20    |   2  |
| <img src="https://drive.google.com/thumbnail?id=10qBZ4eAFGAv8huxfomH0rLl9VlByFQKH" width="120"> | 6.5"  | Solid | 165x45    | 200-300W |      |     |
| <img src="https://drive.google.com/thumbnail?id=1AqRxtBvABjeQYgtRGg2a1OrjbfCo8IA7" width="120"> | 6.5"  | Solid | 165x45    | 200-300W |      |     |
| <img src="https://drive.google.com/thumbnail?id=1xZatEkNU_Rh7sZDLjXGNLhKUtFCsg6pN" width="120"> | 6.5"  | Solid | 165x45    | 200-300W |      |     |
| <img src="https://drive.google.com/thumbnail?id=1eLg0Lg0-6SqROZV6wR4g9FZOCtOlyHj5" width="120"> | 6.5"  | Solid | 165x45    | 200-300W |      |     |
| <img src="https://drive.google.com/thumbnail?id=1LCvLlRESiAXry1dUgXucT6fOZXsHr_5f" width="120"> | 8"    | Solid | 200x50    | 200-300W |      |     |
| <img src="https://drive.google.com/thumbnail?id=1NHY8mpIcQ_T5Z5nTjn0pawj6Ief38EF6" width="120"> | 8.5"  | Solid | 200x90    | 300W |      |     |
| <img src="https://drive.google.com/thumbnail?id=1_G8IgQ6aO0icGKSYZ4HZTQImsYzS3zBR" width="120"> | 8.5"  | Solid |           | 300W |      |     |
| <img src="https://drive.google.com/thumbnail?id=1S5bVLg5aa4_izcL6jKxIG6N4_UobY0Jx" width="120"> | 10"   | Tube  | 10x2.125  | 300W |       |     |
| <img src="https://drive.google.com/thumbnail?id=1Lw8DC6GD5LpjBAyvdXG9lGyMC1HzKuKu" width="120"> | 10"   | Tube  | 10x2.125  | 350W |      |     |
| <img src="https://drive.google.com/thumbnail?id=1DLcLhXhUQAKuehNkI0sbEbFg5GaCgKXF" width="120"> | 10"   | Tubeless | 70/65-6.5 | 300W |      |     |

All have been successfully used with this firmware as the wheel share those same characteristics:
- 3 phase brushless motor
- 15 pole pairs
- Wye/star wiring
- Hall sensors are 120° apart
- 4° resolution

⚠️ No Sensorless support ⚠️ 

<img src="https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/main/docs/pictures/motor_winding.png" width="700"><br>

Unfortunately the quality of the wheel might differ, over the years the inner design has been modified to cut costs down:
- different stator and magnet size (20mm,25mm,30mm)
- different number of coil parallel wires(3,4,5) and thickness 

In fact, you can end up with wheels being rated 250W,300W or 350W.<br>
Depending on your project you might want to open your wheels and check how it's built, as it can result in less power and overheating.<br>

# :toolbox: Troubleshooting
* Motors are cogging/not running in a smooth way - please try to swap the phases. Usually, color-correct mapping (blue to blue, green to green, yellow to yellow) works fine. However, some hoverboards have a different layout then others, and this might be the reason your motor isn't spinning well. It could also be that a defective mosfet is not turning ON
* In speed mode, wheels are running at maximum speed - find the right mapping for hall sensors, firmware probably measures a speed with opposite sign
* With hovercar variant in torque mode, braking actually accelerates - find the right mapping for hall sensors, firmware probably measures a speed with opposite sign
* If you have a problem on a single motor, try to swap the motors to understand if the problem is coming from the board or the wheel. Some boards have a different phase mapping or current sensing on one the wheels (discussed [here](https://github.com/EFeru/hoverboard-firmware-hack-FOC/issues/230) )

# Using the firmware with other wheels
The firmware might work with other Motors/Wheels if they fulfill following characteristics:
* The motor must be sensored
* Hall sensors must be 120° apart

Phases/hall sensor wires might have to be swapped. Check this [section](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Firmware-Compatibility#toolbox-troubleshooting) if you have issues.<br>
Some motors are designed with hall sensors offsetted compared to the phases to generate phase advance. Those motors will then be faster/smoother when spinning in one direction.<br>

Update n_polepairs parameter in [BLDC_controller_data](https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/36953c6fe9ba90593d21150113459b0a4bb4e312/Src/BLDC_controller_data.c) if you have a number of pole pairs different than 15 for accurate RPM/Speed measurement.

# Delta wiring
Hoverboard wheels can be rewired from Star to Delta to trade Torque for Speed.<br>
This will increase the KV rate by a factor of 1.73 times(√3), but also increase the current by the same factor.<br>
It was successfully tested with this firmware in FOC mode, resulting in a speed increase from 640rpms to 1120rpms with no load, so an increase of the Kv rating from 16 to 28, and a 0.39 Ohm phase to phase resistance, on wheels with 30mm magnets and 5 parallel wires.<br>

To be checked : Delta wiring is introducing a 30° phase shift, which will result in a much faster speed in one direction when used with Commutation or Sinusoidal control.

# Links
Here are a few interesting builds with hoverboard wheels, you will find many more on Youtube !!!
* [Mounting bigger tires on a 6.5" wheel](https://www.youtube.com/watch?v=oUuCi9lp9IE), [and tips](https://www.youtube.com/watch?v=JfunCyaqGaQ)
* [Extending the shaft on a 6.5" wheel](https://www.youtube.com/watch?v=aJ_qoiFvPzs)
* [Mounting a disk brake on a 6.5" wheel](https://www.youtube.com/watch?v=GWQx6ymAfUk)
* [Delta rewiring on a 6.5" wheel](https://www.youtube.com/watch?v=sO9VX6ElDfY)
* [Snow tracks with 6.5" wheels](https://www.youtube.com/watch?v=pSZB5cr56EU)
* [3D printed Mecanum wheels](https://hackaday.com/2021/06/25/3d-printed-mecanum-wheels-for-hoverboard-motors/)
* [Nice teardown with explanation of the characteristics](https://discourse.odriverobotics.com/t/project-hoverarm/441/2?u=madcowswe)
* [Torque/Price ratio](https://youtu.be/_VUtfK4bCl8?t=33)
* [Great explanation of the hall sensor resolution of a hoverboard wheel](https://www.youtube.com/watch?v=_VUtfK4bCl8&t=533s)
* [3D models of all of 6.5" wheel's parts](https://grabcad.com/library/6-5-hoverboard-hubmotor-wheel-1)

