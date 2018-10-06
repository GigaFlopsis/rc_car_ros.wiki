## 1. Install dependencies

``` bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential cmake pkg-config
sudo apt-get install libjpeg8-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
sudo apt-get install libgtk-3-dev
sudo apt-get install libatlas-base-dev gfortran
sudo apt-get install python2.7-dev python3.5-dev
sudo apt-get install ros-${ROS_DISTRO}-usb-cam
sudo apt-get install ros-${ROS_DISTRO}-vision-opencv
```
## 2. Install Opencv

1. Downloan the last version Opencv from [here](https://opencv.org/releases.html) (normal work is 3.4.1 ver.)

2. Unpack opencv*.zip (* means version of opencv)

3. Compile opencv

``` bash
cd ~/opencv-*
mkdir build
cd build
cmake ..
make
sudo make install
```

## 3. Calibrate on opencv
Use this is expamle:  http://wiki.ros.org/camera_calibration

![IMAGE ALT TEXT](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSYGJjHmasK7pOftszsZIqGeclcrDe6l0V-lceH2bFK3JHBGbZT)

1. Run camera:
```
roslaunch usb_cam usb_cam-test.launch
```

2. Start camera calibrator:
```
rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.035 image:=/usb_cam/image_raw camera:=/usb_cam
```
where 
--square= chessboard square size in meters.
--size= chessboard size as NxM, counting interior corners (e.g. a standard chessboard is 7x7)

3. After calibration, specify the path to .yaml with camera parameters in the 
file **usb_cam/launch/usb_cam-test.launch**
``` xml
    <param name="camera_info_url" value="file:///camera_param.yaml" />
```

## 4. Install aruco_ros
Download and install:<br>
[pugixml](https://github.com/joselusl/pugixml)<br>
[aruco_eye](https://github.com/joselusl/aruco_eye)<br>
[perception_msgs](https://github.com/joselusl/perception_msgs)<br>
[robot_component_srvs](https://github.com/joselusl/robot_component_srvs)<br>

## Set up .launch files

In usb usb_cam package for usb camera,to change resolution open usb_cam-test.launch:
Adjust **image_width** , **image_height** and **pixel_format**. I found for myself that **mjpeg** fastest format

 ``` xml
<launch>
	 <node name="usb_cam" pkg="usb_cam" type="usb_cam_node" output="screen" >
	   <param name="video_device" value="/dev/video0" />
	   <param name="image_width" value="1280" />     
	   <param name="image_height" value="720" />     
	   <param name="pixel_format" value="yuyv" />  
	   <param name="camera_frame_id" value="usb_cam" />
	   <param name="io_method" value="mmap"/>
	 </node>
	 <node name="image_view" pkg="image_view" type="image_view" respawn="false" output="screen">
	   <remap from="image" to="/usb_cam/image_raw"/>
	   <param name="autosize" value="true" />
	 </node>
   </launch>`
   ```
2. In [Aruco_eye_ros](https://github.com/joselusl/aruco_eye) you  need to change params in 
   launch files: <br>
**aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_detector.launch**<br> **aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_display.launch** <br>

**image_topic_name** to  **"/usb_cam/image_raw"** <br>
**camera_info_topic_name** to **"/usb_cam/camera_info"** <br>
**camera_calibration_file** to **{location to calibration file}.xml** <br>
**aruco_eye/aruco_eye_ros/config/arUcoList.xml** adjust size of markers in meters. <br>



<details>
  <summary>It would be like this:(Click to expand)</summary>
    
``` xml
<!-- Launcher: aruco_eye_ros -->
<launch>
	
<arg name="aruco_eye_ros_node_name" 	default="aruco_eye_ros_node" />

  <arg name="aruco_list_file" default="$(find aruco_eye_ros)/config/arUcoList.xml"/>

  <!-- <arg name="camera_calibration_file" default="$(find aruco_eye_ros)/config/camera.yml"/> -->
  <arg name="camera_calibration_file" default="$(find aruco_eye_ros)/config/out_camera_data.xml"/>
  <arg name="camera_info_topic_name" default="/usb_cam/camera_info"/>

  <arg name="aruco_detector_frame_name" default="aruco_detector"/>
  <arg name="aruco_marker_child_base_name" default="aruco_marker_"/>

  <arg name="image_topic_name" 	default="/usb_cam/image_raw" />
  <arg name="aruco_list_topic_name" 	default="aruco_eye/aruco_observation" />


	<node name="$(arg aruco_eye_ros_node_name)" pkg="aruco_eye_ros" type="aruco_eye_ros_detector" output="screen">

    <param name="aruco_list_file" value="$(arg aruco_list_file)" type="string"/>

    <param name="camera_calibration_file" value="$(arg camera_calibration_file)" type="string"/>
    <param name="camera_info_topic_name" value="$(arg camera_info_topic_name)" type="string"/>

    <param name="aruco_detector_frame_name" value="$(arg aruco_detector_frame_name)" type="string"/>
    <param name="aruco_marker_child_base_name" value="$(arg aruco_marker_child_base_name)" type="string"/>

    <param name="image_topic_name" value="$(arg image_topic_name)" type="string"/>
    <param name="aruco_list_topic_name" value="$(arg aruco_list_topic_name)" type="string"/>

	</node>

</launch>
```

**aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_display.launch**
     

``` xml
<!-- Launcher: aruco_eye_ros_display -->
<launch>
	
	<arg name="aruco_eye_ros_display_node_name" 	default="aruco_eye_ros_display_node" />

  <arg name="flag_display_output_image" default="True"/>
  <arg name="display_output_image_window_name" default="arUco_display_window"/>

  <arg name="display_output_image_service_name" default="aruco_eye/enable_display_output_image"/>

  <!-- <arg name="camera_calibration_file" default="$(find aruco_eye_ros)/config/camera.yml"/> -->
  <arg name="camera_calibration_file" default="$(find aruco_eye_ros)/config/out_camera_data.xml"/>
  <arg name="camera_info_topic_name" default="usb_camera/camera_info"/>

  <arg name="image_topic_name" 	default="usb_cam/image_raw" />
  <arg name="output_image_topic_name" 	default="aruco_eye/aruco_observation_image/image_raw" />
  <arg name="aruco_list_topic_name" 	default="aruco_eye/aruco_observation" />


	<node name="$(arg aruco_eye_ros_display_node_name)" pkg="aruco_eye_ros" type="aruco_eye_ros_display" output="screen">

    <param name="display_output_image_window_name" value="$(arg display_output_image_window_name)" type="string"/>    
    <param name="flag_display_output_image" value="$(arg flag_display_output_image)" type="Boolean"/>

    <param name="display_output_image_service_name" value="$(arg display_output_image_service_name)" type="string"/>  

    <param name="camera_calibration_file" value="$(arg camera_calibration_file)" type="string"/>
    <param name="camera_info_topic_name" value="$(arg camera_info_topic_name)" type="string"/>

    <param name="image_topic_name" value="$(arg image_topic_name)" type="string"/>
    <param name="output_image_topic_name" value="$(arg output_image_topic_name)" type="string"/>
    <param name="aruco_list_topic_name" value="$(arg aruco_list_topic_name)" type="string"/>

	</node>

</launch>
```
</details>



## 5. Test run
13. Now open three terminals and launch in this sequence
```
roslaunch usb_cam usb_cam-test.launch                 # Launches usb_cam topics
roslaunch aruco_eye_ros aruco_eye_ros_detector.launch # Launches aruco_detectors topics and publish pose of makers in topics
roslaunch aruco_eye_ros aruco_eye_ros_display.launch  # Launches graphical visualization for coordinate frames in window
```
