## INSTRUCTIONS

1. Start the Kinect One Driver (This package uses the driver developed by IAI Kinect).

2. Start the recorder. The .bag file will be saved into your package's directory by default.

    roslaunch ivan_aruco kinect_recorder.launch bag_name_:=hanger1.bag image_topic_:=/kinect2/sd/image_color_rect point_cloud_topic_:=/kinect2/sd/points

3. Stop the recorder by selecting the image viewer window and pressing any keyboard key.

4. Start the replay. There are two modes available for the replay, continuous mode and single frame, configured by passing a boolean to the single_frame_ parameter through ROS Launch. In single_frame_ mode, you have to press any keyboard key with the image viewer selected to proceed to the next frame.

    roslaunch ivan_aruco rosbag_replay.launch bag_name_:=hanger4.bag folder_name_:=/kinect_recorder_saves/ single_frame_:=false

## RECORDER PROGRAM FLOW

## USEFUL CODE

**Conversion from cv::Mat to ROS msg**

**Conversion from pcl to ROS msg**

**Retrieval of cv::Mat and pcl objects from ROS bag**