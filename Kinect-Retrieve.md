# INTRO

A c++ script is included in the package which provides code for users to retrieve and subsequently process images and point cloud from ROS topics. The camera system used in this instance is the Kinect One.

# USAGE

After running the Kinect Driver

    roslaunch kinect2_bridge kinect2_bridge.launch

Run the following code to retrieve the image **and** point cloud

    rosrun ivan_aruco kinect_retrieve 

By default, the point cloud will be retrieved from:

    /kinect2/sd/points

While the image will be retrieved from:

    /kinect2/sd/image_color_rect

You may choose to modify the code to retrieve from different ros topics, from /src/kinect_retrieve.cpp

# ADDITIONAL INFO

The point cloud is retrieve as: pcl::PointCloud<pcl::PointXYZ>::Ptr to allow for subsequent processes with PCL.

While the image is retrieve as: cv::Mat to allow for subsequent processes with openCV.

