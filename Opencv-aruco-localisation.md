## 1. Install dependencies
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential cmake pkg-config
sudo apt-get install libjpeg8-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
sudo apt-get install libgtk-3-dev
sudo apt-get install libatlas-base-dev gfortran
sudo apt-get install python2.7-dev python3.5-dev
```
## 2. Install Opencv

1. Downloan the last version Opencv from [here](https://opencv.org/releases.html)

2. Unpack opencv*.zip (* means version of opencv)

3. Edit configure camera resolution cam. 
```
cd opencv*/samples/cpp/tutorial_code/calib3d/camera_calibration    
```
To do this, add in **camera_calibration.cpp **two strings after view0.copyTo(result) 

after **171 line** for 1280x720:
```
inputCapture.set(CAP_PROP_FRAME_WIDTH, 1280);
inputCapture.set(CAP_PROP_FRAME_HEIGHT, 720); 
```
4. Compile opencv
```
cd ~/opencv-*
mkdir build
cd build
make
sudo make install
```

## 3. Calibrate on opencv
   
5. cd bin  #step goes in **build** folder
6. copy file cpp-tutorial-camera_calibration in opencv-*/samples/cpp/tutorial_code/calib3d/camera_calibration
7. in folder opencv-*/samples/cpp/tutorial_code/calib3d/camera_calibration create file default.xml and fill it up with https://github.com/AhmedSamara/OpenCV-camera-calibration/blob/master/default.xml  
8. adjust parameters of the chessboard in default.xml and numbers of snapshots

[![IMAGE ALT TEXT](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSYGJjHmasK7pOftszsZIqGeclcrDe6l0V-lceH2bFK3JHBGbZT)](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration?action=AttachFile&do=get&target=check-108.pdf "Calibration board")

    
   << for example w=7  h=6>>

9. ./cpp-tutorial-camera_calibration press "g" for calibration
10. here you`ll get out_camera_data.yml for aruco_eye_ros


## 4. Set up aruco
11. apt-get install ros-kinetic-usb-cam - package for usb camera,to change resolution open usb_cam-test.launch:
  ```
<launch>
	 <node name="usb_cam" pkg="usb_cam" type="usb_cam_node" output="screen" >
	   <param name="video_device" value="/dev/video0" />
	   <param name="image_width" value="1280" />     #change on using resolution from step (2.3)
	   <param name="image_height" value="720" />     #change on using resolution from step (2.3)
	   <param name="pixel_format" value="yuyv" />    #here you can change pixel format on mjpeg,uyvy. Most fastest is mjpeg
	   <param name="camera_frame_id" value="usb_cam" />
	   <param name="io_method" value="mmap"/>
	 </node>
	 <node name="image_view" pkg="image_view" type="image_view" respawn="false" output="screen">
	   <remap from="image" to="/usb_cam/image_raw"/>
	   <param name="autosize" value="true" />
	 </node>
   </launch>`
   ```
12. [aruco_eye_ros](https://github.com/joselusl/aruco_eye) compile ros package and then change topics in 
   launch file aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_detector.launch and aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_display.launch with topics provided by 
   usb_cam (usb_cam/launch/usb_cam-test.launch),  and then add path to calibration file in both 
   launch files (camera_calibration_file" default="$(find aruco_eye_ros)/config/ out_camera_data.xml). 
    It would be like this:
     
**aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_detector.launch**
    
```
<!-- Launcher: aruco_eye_ros -->
<launch>
	
	<arg name="aruco_eye_ros_node_name" 	default="aruco_eye_ros_node" />

  <arg name="aruco_list_file" default="$(find aruco_eye_ros)/config/arUcoList.xml"/>

  <!-- <arg name="camera_calibration_file" default="$(find aruco_eye_ros)/config/camera.yml"/> -->
  <arg name="camera_calibration_file" default="$(find aruco_eye_ros)/config/out_camera_data.xml"/>  #path to calibration file
  <arg name="camera_info_topic_name" default="/usb_cam/camera_info"/>                               #change previous topic on this, because this one wasn`t even remaped because it is default setting of usb_cam (4.11)

  <arg name="aruco_detector_frame_name" default="aruco_detector"/>
  <arg name="aruco_marker_child_base_name" default="aruco_marker_"/>

  <arg name="image_topic_name" 	default="/usb_cam/image_raw" />                                      #change on topics from step (4.11)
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
     
```
<!-- Launcher: aruco_eye_ros_display -->
<launch>
	
	<arg name="aruco_eye_ros_display_node_name" 	default="aruco_eye_ros_display_node" />

  <arg name="flag_display_output_image" default="True"/>
  <arg name="display_output_image_window_name" default="arUco_display_window"/>

  <arg name="display_output_image_service_name" default="aruco_eye/enable_display_output_image"/>

  <!-- <arg name="camera_calibration_file" default="$(find aruco_eye_ros)/config/camera.yml"/> -->
  <arg name="camera_calibration_file" default="$(find aruco_eye_ros)/config/out_camera_data.xml"/>  #path to calibration file
  <arg name="camera_info_topic_name" default="usb_camera/camera_info"/>                             #change previous topic on this, because this one wasn`t even remaped because it`s default setting of usb_cam (4.11)

  <arg name="image_topic_name" 	default="usb_cam/image_raw" />                                      #change on topics from step (4.11)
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

   Markers themselves located here :
   aruco_eye-master\aruco_lib\resources\ArucoMarkers\images
    In file aruco_eye/aruco_eye_ros/config/arUcoList.xml adjust size of markers in meters. 


## 5. Test run
13. Now open three terminals and launch in this sequence
```
roslaunch usb_cam usb_cam-test.launch                 # Launches usb_cam topics
roslaunch aruco_eye_ros aruco_eye_ros_detector.launch # Launches aruco_detectors topics and publish pose of makers in topics
roslaunch aruco_eye_ros aruco_eye_ros_display.launch  # Launches graphical visualization for coordinate frames in window
```
