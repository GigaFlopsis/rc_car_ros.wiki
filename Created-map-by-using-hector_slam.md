[Hector_map](http://wiki.ros.org/hector_slam) is a SLAM approach that can be used without odometry as well as on platforms that exhibit roll/pitch motion (of the sensor, the platform or both).

**1. Set up hector param located this file:**
```
rosed rc_bringup mapping_default.launch
```
Description of the parameters are on the [official page](http://wiki.ros.org/hector_mapping)


**2. To created a map, you need to run:**
```
roslaunch rc_bringup create_map.launch
```
This is .launch file includes *rc_remote*, *tf* and *hector settings*.<br/>
Moving through the room via remote control to create a map.<br/>
If you open **rviz** you will see a map<br/>
![](http://i66.tinypic.com/16aw66x.png)


**3. Save map**<br/>
When you are satisfied with the map, run the following command of [map_server](http://wiki.ros.org/map_server):

```
rosrun map_server map_saver [-f mapname]
```
map_saver retrieves map data and writes it out to map.pgm and map.yaml. Use the -f option to provide a different base name for the output files.<br/>
**Example**
```
rosrun map_server map_saver -f mymap
```

**4. Add created map to launch**<br/>

Set the path in the desired map to the file: **rc_car_ros/rc_bringup/launch/bringup.launch**

like this<br/>
```
  <arg name="map_file" default="$(find rc_bringup)/map/laba.yaml"/>
```

***
## [HOME](https://github.com/GigaFlopsis/rc_car_ros/wiki)

