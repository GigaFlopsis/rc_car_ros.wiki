You can set up remote control via ROS node.

1. Connected PWM input according to [this instruction](https://github.com/GigaFlopsis/rc_car_ros/wiki/How-to-connect-sensors)<br/>
2. Launch file: 
```
roslaunch rc_bringup bringup.launch
```

3. Now you can remote control the car by sending msg to topic: **rc_car/cmd_vel** (by default)
For an understanding of control, read this [cmd_vel](http://wiki.ros.org/Robots/TIAGo/Tutorials/motions/cmd_vel) and this [teleop_twist_joy](http://wiki.ros.org/teleop_twist_joy).


***
## [HOME](https://github.com/GigaFlopsis/rc_car_ros/wiki)