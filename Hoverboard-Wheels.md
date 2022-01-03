Hoverboard wheels come in different sizes(4.5",6.5",8",8.5",10"), different printing, with tube or tubeless.<br>
![Hoverboard Wheel](https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/master/docs/pictures/hoverboard_wheel.JPG)

All have been successfully used with this firmware as the wheel share those same characteristics:
- same motor winding
- 30 pole pairs
- Wye/star wiring
- Hall sensors are 120° apart
- 4° resolution

<img src="https://github.com/EFeru/hoverboard-firmware-hack-FOC/blob/master/docs/pictures/motor_winding.png" width="700"><br>

Unfortunately the quality of the wheel might differ, over the years the inner design has been modified to cut costs down:
- different stator and magnet size (20mm,25mm,30mm)
- different number of coil parallel wires(3,4,5) and thickness 

In fact, you can end up with wheels being rated 250W,300W or 350W.<br>
Depending on your project you might want to open your wheels and check how it's built, as it can result in less power and more heating.<br>

# Using the firmware with other wheels
The firmware might work with different type of Motor/Wheels.<br>
Phases/hall sensor wires might have to be swapped.<br>
You might have to update the number of [pole pairs parameter](https://github.com/EFeru/bldc-motor-control-FOC#parameters) in the FOC model for accurate  RPM/Speed measurement.

# Wiring from Star to Delta
Hoverboard wheels can be rewired from Star to Delta to trade Torque for Speed.<br>
It should work with the firmware (to be confirmed), but will introduce a 30° phase shift, so the wheel will spin faster in one direction, which shouldn't be a problem for Scooter or Bike projects.<br>
For Kart projects, as the wheels spin in opposite direction, you might need to swap phases so that the wheels spin fast in the right direction, knowing that reverse will be slower.

# Links
Here are a few interesting builds with hoverboard wheels, you will find many more on Youtube !!!
* [Mounting bigger tires on a 6.5" wheel](https://www.youtube.com/watch?v=oUuCi9lp9IE)
* [Extending the shaft on a 6.5" wheel](https://www.youtube.com/watch?v=aJ_qoiFvPzs)
* [Mounting a disk brake on a 6.5" wheel](https://www.youtube.com/watch?v=GWQx6ymAfUk)
* [Delta rewiring ona 6.5" wheel](https://www.youtube.com/watch?v=sO9VX6ElDfY)
* [3D printed Mecanum wheels](https://hackaday.com/2021/06/25/3d-printed-mecanum-wheels-for-hoverboard-motors/)
* [Nice teardown with explanation of the characteristics](https://discourse.odriverobotics.com/t/project-hoverarm/441/2?u=madcowswe)
* [Torque/Price ratio](https://youtu.be/_VUtfK4bCl8?t=33)
* [Great explanation of the hall sensor resolution of a hoverboard wheel](https://www.youtube.com/watch?v=_VUtfK4bCl8&t=533s)

