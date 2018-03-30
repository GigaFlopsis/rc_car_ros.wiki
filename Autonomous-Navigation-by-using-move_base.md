The first you have read about  [Navigation Stack](http://wiki.ros.org/navigation/Tutorials/RobotSetup).

Ideally, you just need to run the file:
```
roslaunch rc_bringup bringup.launch 
```

And run rviz on GSC Pc:
```
roslaunch rc_bringup view_navigation.launch
```

You should see something like this:<br/>
![](https://i.imgur.com/BLTJOUC.png)

**Importantly!**<br/>
At the beginning, specify your approximate location on the map in rviz using "2d pose estimation" button.<br/>
Then you just set the point to the robot in rviz using "2D nav goal" button.

**Setting planner:**<br/>
the necessary settings of the scheduler are in the folder: **rc_car_ros/rc_bringup/params**<br/>

Refer to these links for the correct settings:<br/>
http://wiki.ros.org/costmap_2d<br/>
http://wiki.ros.org/move_base<br/>
http://wiki.ros.org/dwa_local_planner<br/>
