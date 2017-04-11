## INTRODUCTION

This portion of code is specific to the Airbus Inspection Project. It was used to analyze a .bag file recorded during a hanger visit and determine if markers can be successfully identified in an RGB image and its specific position determined on a point cloud.

The launch file will launch two nodes, the rosbag_replay node which retrieves a .bag file and runs through its messages, publishing the image and point cloud messages on the topics: 
* /rosbag_replay/image
* /rosbag_replay/cloud

The second node is replay_analysis.cpp. The node subscribes to the topics mentioned above and utilises the data_manager class. It converts the ROS msgs into openCV and PCL objects, loads them into the data_manager and initiates image processing. The node then visualises the results.

The image processing task in this analysis is the determination of circular markers in the scene and determining the corresponding points in the point cloud.

![Detected Markers](https://ivanchewproject.files.wordpress.com/2017/04/markers_detectedimage.png)

![Corresponding Point Cloud Index](https://ivanchewproject.files.wordpress.com/2017/04/markers_detectedcloud.png)
## CODES

Example Launch File Statement: 

    roslaunch ivan_aruco rosbag_analysis.launch bag_name_:=hanger4.bag viewer_off_:=true delay_time_:=0.04

Example Launch File Statement (For ARUCO):

    roslaunch ivan_aruco rosbag_analysis.launch bag_name_:=xu2.bag viewer_off_:=true delay_time_:=0.04 aruco_detection_:=true

Settings parameters:
* delay_time_, default value = 0.02. This parameter is used to control the visualisation's frame rate.
* viewer_off_, default value = false. Toggle true to shut off the original image and point cloud visualisation.
* bag_name_, default value = "recorder_save.bag"
* folder_name_, default value = "/kinect_record_saves/"

Available image processing parameters:
* blur_param_, default value = 5
* hsv_target_, default value = 145
* hsv_threshold_, default value = 10
* contour_area_min_, default value = 150
* contour_area_max_, default value = 500
* contour_ratio_min_, default value = 6
* contour_ratio_max_, default value = 9
* aruco_detection_, default value = false. Toggle true to identify ARUCO DICT_6X6_250 instead of the circular markers.
