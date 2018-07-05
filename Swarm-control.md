Configuration:
```
Companion computer: RPI2 / RPI3 / Odroid XU4
Lidar: rplidar a2
Autopilot*: Pixhawk (Px4) / Ardupilot
            GPS module

```
*- **Autopilot** - used only for navigation and IMU through [mavros](http://wiki.ros.org/mavros) module, PWM control implemented directly through GPIO.


## How it works?

There are several ways to control a group of robots on ROS. The easiest is to use [MultipleMachines](http://wiki.ros.org/ROS/Tutorials/MultipleMachines).<br/>
However, I wanted to make the independent system which would allow to control outside the ROS.<br/>
Fortunately, there is a [RosBridge](http://wiki.ros.org/rosbridge_suite):<br/>

> **Rosbridge** provides a JSON API to ROS functionality for non-ROS programs. There are a variety of front ends that interface with rosbridge, including a WebSocket server for web browsers to interact with. Rosbridge_suite is a meta-package containing rosbridge, various front end packages for rosbridge like a WebSocket package, and helper packages

I've written a small [Python library](https://github.com/GigaFlopsis/rospy_websocker_client) that makes it easy to work with [RosBridge](http://wiki.ros.org/rosbridge_suite) on the client. 


***

Interaction with the server is shown in the diagram. 



![Diagramm](https://drive.google.com/uc?export=download&confirm=no_antivirus&id=1UJb5EBNpKsAbP5B1V5cvWhUPoiJ2M28w)



## Install

1. The first thing you should do is install python library: [rospy_websocker_client](https://github.com/GigaFlopsis/rospy_websocker_client)
