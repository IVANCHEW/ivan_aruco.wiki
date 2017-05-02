## INTRODUCTION

This node serves as a utility to the RGB-D SLAM package used to reconstruct large models. The outputs from the SLAM reconstruction are (1) Transformed point clouds and (2) RGB images. This node serves to (1) combine all point clouds into a single point cloud and (2) identify the fiducial markers within the RGB images and create a point cloud consisting of the position of each marker's center.

## REQUIREMENTS

1. The RGB image's pixels and Point Cloud's points should have a one to one correspondence.
2. The Point Cloud's should all be transformed to a common datum.

## USE

First pass the directory of the point cloud and images into the argument fields. Refer to the launch file for other possible configurable parameters.

    roslaunch ivan_aruco SLAM_reconstructor.launch image_path_:=/slam_data/thirdtake/rgb cloud_path_:=/slam_data/thirdtake/cloud contour_area_min_:=50 contour_ratio_min_:=7 contour_ratio_max_:=9

## DETAILS

#1: Although the Point Cloud and Image may share the same number of points, NAN points may exists within the Point Cloud which should also be removed from the Image. An example of an original image and an image with NAN points removed is shown below:

![Original Image](https://ivanchewproject.files.wordpress.com/2017/05/slam_rgb_raw.png)
![Nan Removed](https://ivanchewproject.files.wordpress.com/2017/05/slam_rgb_nanremoved.png)

#2: The Markers are detected from the images and their correspondence found within the point cloud. The detected points are stored within a point cloud and are shown as the red points in the visualisation. 

#3: The Original Point clouds are added together into a single point cloud and down-sampled at the end of each sum. The final result is shown below:

![Reconstructed Wing](https://ivanchewproject.files.wordpress.com/2017/05/slam_reconstructed_marker_position.png)
![Marker Distribution](https://ivanchewproject.files.wordpress.com/2017/05/slam_marker_2.png)

#4: However, as can be seen from the image, there is a significant spread of marker position. To account for the error in the distribution, the centroid of the cluster is determined to be the actual position of the marker. The centroid is highlighted as the green point.

![Centroid](https://ivanchewproject.files.wordpress.com/2017/05/marker_centroid.png)