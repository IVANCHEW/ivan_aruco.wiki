## INTRODUCTION

This node serves as a utility to the RGB-D SLAM package used to reconstruct large models. The outputs from the SLAM reconstruction are (1) Transformed point clouds and (2) RGB images. This node serves to (1) combine all point clouds into a single point cloud and (2) identify the fiducial markers within the RGB images and create a point cloud consisting of the position of each marker's center.

## USE

The point clouds and RGB image should each be stored in separate directories.

   roslaunch ivan_aruco SLAM_reconstructor.launch image_path_:=/slam_data/thirdtake/rgb cloud_path_:=/slam_data/thirdtake/cloud contour_area_min_:=50 contour_ratio_min_:=7 contour_ratio_max_:=9