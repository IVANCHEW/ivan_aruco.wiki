## INTRODUCTION

The ability to determine the pose of an object allows us to take snapshots of an object from different viewing angles and realign the point clouds to a datum position to be stitched together.

## SETUP

The following marker pattern was used to perform the pose estimation. Ensure that at least 3 of the two markers can be seen. 

You may choose to use a larger marker pattern, but remember to edit the codes accordingly.

![Marker Pattern](https://ivanchewproject.files.wordpress.com/2017/04/accuracy_test2.jpg)

## LAUNCH CODES

    roslaunch ivan_aruco kinect_model_reconstruction.launch blur_param_:=1 contour_area_min_:=50 contour_ratio_min_:=1 contour_ratio_max_:=15 hsv_target_:=155 debug:=true gc_size_:=0.005 gc_threshold_:=2 desc_match_thresh_:=0.005 debug:=false  

## INSTRUCTIONS

Press 'd' to take a snapshot
Press 's' to conclude the reconstruction and save the point cloud