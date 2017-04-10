## INTRODUCTION

This node will retrieve an image with its corresponding point cloud and perform marker detection and descriptor computation.

The node will also generate and save images processed at different stages of the pipeline into the directory "pose_estimation_frames". 

## Launch

    roslaunch ivan_aruco single_pose_estimation.launch image_path_:=/pose_estimation_frames/hanger_marker5/original_image.png cloud_path_:=/pose_estimation_frames/hanger_marker5/cloud.pcd
