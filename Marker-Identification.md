## INTRODUCTION

The Fiducial Markers used in our RGB-D Pose Estimation system lacks unique visual features which will allow us to identify each individual marker. Instead, we use the separation distance between the marker and its neighbors to compute unique descriptors which can be matched to a database; allowing the identification of a specific marker.

## GENERAL IDENTIFICATION PROCEDURE

**Step 1:** After the marker is detected and its center is located in the RGB image, its corresponding point cloud position is determine and its 3D coordinate position is retrieved.

**Step 2:** With each marker's 3D coordinate known, the descriptors are computed.

**Step 3:** After the descriptor for each marker is computed, they are searched for a matching descriptor from a pre-defined database.

**Step 4:** If a match is found, the marker and its neighbours involved in the descriptor matching can be uniquely identified.

## STEP 1: CORRESPONDENCE RETRIEVAL

We retrieve the point cloud and rgb images from the following ROS topics published by the [Kinect Bridge](https://github.com/code-iai/iai_kinect2).
- /kinect2/sd/points
- /kinect2/sd/image_color_rect

The pixel coordinate can be translated to a point cloud index with: 

    cv::Point2f p;
    int index_temp = (p.y) * frame_width + p.x;

![Point Cloud Correspondence](https://ivanchewproject.files.wordpress.com/2017/04/point_cloud_correspondence.jpg)

## STEP 2: DESCRIPTOR COMPUTATION