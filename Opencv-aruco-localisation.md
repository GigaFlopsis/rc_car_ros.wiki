## 1. Install dependencies
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install build-essential cmake pkg-config
    sudo apt-get install libjpeg8-dev libtiff5-dev libjasper-dev libpng12-dev
    sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
    sudo apt-get install libxvidcore-dev libx264-dev
    sudo apt-get install libgtk-3-dev
    sudo apt-get install libatlas-base-dev gfortran
    sudo apt-get install python2.7-dev python3.5-dev
## 2. Install Opencv
    1)https://opencv.org/releases.html opencv download from here
    2)unzip opencv*.zip (* means version of opencv)
    3)cd opencv*/samples/cpp/tutorial_code/calib3d/camera_calibration
    4)add in camera_calibration.cpp two strings after view0.copyTo(result); to configure camera resolution for example 
    1280x720 :
        Mat nextImage()
        {
            Mat result;
            if( inputCapture.isOpened() )
            {
                Mat view0;
                inputCapture >> view0;
                view0.copyTo(result);
	     inputCapture.set(CAP_PROP_FRAME_WIDTH, 1280);
	     inputCapture.set(CAP_PROP_FRAME_HEIGHT, 720); 
    5)cd ~/opencv-*
    4)mkdir build
    5)cd build
    6)make
    7)sudo make install


## 3. Calibrate on opencv
    5)cd ~/opencv-*
    4)mkdir build
    5)cd build
    6)make
    7)sudo make install
    8)cd bin
    9)copy file cpp-tutorial-camera_calibration in opencv-*/samples/cpp/tutorial_code/calib3d/camera_calibration
    10)in folder opencv-*/samples/cpp/tutorial_code/calib3d/camera_calibration create file default.xml and fill it up with https://github.com/AhmedSamara/OpenCV-camera-calibration/blob/master/default.xml  
    11)adjust parameters of the chessboard in default.xml and numbers of snapshots
  ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSYGJjHmasK7pOftszsZIqGeclcrDe6l0V-lceH2bFK3JHBGbZT)
    
    << for example w=7  h=6>> 
    12)./cpp-tutorial-camera_calibration      press "g" for calibration
    13)here you`ll get out_camera_data.yml for aruco_eye_ros


## 4. Set up aruco
   14)apt-get install ros-kinetic-usb-cam - package for usb camera,to change resolution open usb_cam-test.launch:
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
	    </launch>

   15)aruco_eye_ros https://github.com/joselusl/aruco_eye compile ros package and then change topics in 
   launch file aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_detector.launch and aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_display.launch with topics provided by 
   usb_cam (usb_cam/launch/usb_cam-test.launch),  and then add path to calibration file in both 
   launch files (camera_calibration_file" default="$(find aruco_eye_ros)/config/ out_camera_data.xml). 
    It would be like this:
     
     aruco_eye_ros_detector.launch
     
     aruco_eye/aruco_eye_ros/launch/aruco_eye_ros_display.launch
 

   Markers themselves located here :
   aruco_eye-master\aruco_lib\resources\ArucoMarkers\images
    In file aruco_eye/aruco_eye_ros/config/arUcoList.xml adjust size of markers in meters. 


## 5. Test run
        16)roslaunch usb_cam usb_cam-test.launch
           roslaunch aruco_eye_ros aruco_eye_ros_detector.launch
           roslaunch aruco_eye_ros aruco_eye_ros_display.launch