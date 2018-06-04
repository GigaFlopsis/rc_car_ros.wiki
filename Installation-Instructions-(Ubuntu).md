To install this package with [ROS Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu):

**1. Install additional system dependencies:**

```
sudo apt-get install python-wstool python-catkin-tools ros-kinetic-cmake-modules libyaml-cpp-dev
sudo apt-get install ros-kinetic-hector-slam ros-kinetic-map-server ros-kinetic-amcl ros-kinetic-rplidar-ros  ros-kinetic-laser-scan-matcher ros-kinetic-move-base ros-kinetic-costmap-2d ros-kinetic-dwa-local-planner ros-kinetic-global-planner ros-kinetic-teb-local-planner ros-kinetic-ackermann-msgs ros-kinetic-usb-cam ros-kinetic-mavros* -y
```

**2. Install pigiod lib** [for this instruction](http://abyz.me.uk/rpi/pigpio/download.html)<br/>

**Importantly!** This library is designed to work with GPIO (there are no jitter from ESC), but it requires running a daemon

When RPI is loaded, to start the daemon do:

```
sudo pigpiod
```

Or add this daemon to autostart:
added next line to /etc/rc.local

```
pigpiod &   #this loads the pigpio daemon
exit 0
```


**3. Set up a catkin workspace (if not already done):**

```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
cd ~/catkin_ws/
catkin_make
echo source devel/setup.bash >> ~/.bashrc  
```

**5. Clone repositories (if not already done):**

```
cd ~/catkin_ws/src
git clone https://github.com/GigaFlopsis/rc_car_ros.git
cd ~/catkin_ws/
catkin_make
```


