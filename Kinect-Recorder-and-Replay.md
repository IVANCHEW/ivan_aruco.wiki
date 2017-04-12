## INSTRUCTIONS

**STEP 1:** Start the Kinect One Driver (This package uses the driver developed by [IAI Kinect](https://github.com/code-iai/iai_kinect2)).

    roslaunch kinect2_bridge kinect2_bridge.launch 

**STEP 2:** Start the recorder. The .bag file will be **saved into your package's directory** by default.

	roslaunch ivan_aruco kinect_recorder.launch bag_name_:=new_save.bag image_topic_:=/kinect2/sd/image_color_rect point_cloud_topic_:=/kinect2/sd/points

**STEP 3:** Stop the recorder by selecting the image viewer window and pressing any keyboard key.

**STEP 4:** Start the replay. There are two modes available for the replay, continuous mode and single frame, configured by passing a boolean to the single_frame_ parameter through ROS Launch. In single_frame_ mode, you have to press any keyboard key with the image viewer selected to proceed to the next frame.

	roslaunch ivan_aruco rosbag_replay.launch bag_name_:=new_save.bag folder_name_:=/kinect_record_saves/ single_frame_:=false

## RECORDER PROGRAM FLOW

![](https://ivanchewproject.files.wordpress.com/2017/04/kinect_recorder.png)

## USEFUL CODE

**Conversion from cv::Mat to ROS msg**

	cv::Mat image;
	dm.getFrame(image);
	out_msg.encoding = sensor_msgs::image_encodings::BGR8;
	out_msg.image    = image;
	bag.write("image", ros::Time::now(), out_msg.toImageMsg());

**Conversion from pcl to ROS msg**

	pcl::PointCloud<PointType>::Ptr cloud (new pcl::PointCloud<PointType>);
	dm.getCloud(cloud);
	sensor_msgs::PointCloud2 cloud_msg_ros;
	pcl::toROSMsg(*cloud, cloud_msg_ros);
	bag.write("cloud", ros::Time::now(), cloud_msg_ros);

**Retrieval of cv::Mat and pcl objects from ROS bag**

	rosbag::Bag bag;
	bag.open(package_path_ + folder_path_ + bag_name_, rosbag::bagmode::Read);
	std::vector<std::string> topics;
	topics.push_back(std::string("image"));
	topics.push_back(std::string("cloud"));
	rosbag::View view(bag, rosbag::TopicQuery(topics));
	BOOST_FOREACH(rosbag::MessageInstance const m, view)
	{
		sensor_msgs::Image::ConstPtr msg = m.instantiate<sensor_msgs::Image>();
		if (msg != NULL){
			cv::Mat image;
			image = cv_bridge::toCvShare(msg, "bgr8")->image;
			continue;
		}
		
		sensor_msgs::PointCloud2::ConstPtr cloud_from_bag = m.instantiate<sensor_msgs::PointCloud2>();	
		if (cloud_from_bag != NULL)
		{
			pcl::PointCloud<PointType>::Ptr cloud (new pcl::PointCloud<PointType> ());
			pcl::fromROSMsg(*cloud_from_bag,*cloud);
			
		}	
	}
	bag.close();
	