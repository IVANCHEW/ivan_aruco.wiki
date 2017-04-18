## INTRODUCTION

Once the markers have been detected and identified, we are able to compute an estimated pose. 

## SETUP

The following setup was used to test the pose estimation system.

![Experimental Setup](https://ivanchewproject.files.wordpress.com/2017/04/experiment_setup2.jpg)

## REQUIREMENT

* A point cloud with points representing the known position of each marker with respect to a datum. This point cloud will be known as the **Database** point cloud.

![Database Cloud](https://ivanchewproject.files.wordpress.com/2017/04/model_cloud.jpg)

* A point cloud extracted from the original scene point cloud retrieved from the Kinect, containing the position of each marker detected within the scene. This point cloud will be known as the **Scene** point cloud.

![Scene Cloud](https://ivanchewproject.files.wordpress.com/2017/04/point_cloud_correspondence2.jpg)

## PROCESS

**Step 1:** Correspondence between the two point clouds mentioned above are manually defined. 

![Correspondence](https://ivanchewproject.files.wordpress.com/2017/04/correspondence.png)

**Step 2:** PCL's Geometric Consistency Grouping package is used to estimate a pose using the two point clouds and the correspondence defined. The following PCL package must be included into the code:

    #include <pcl/recognition/cg/geometric_consistency.h>

**Step 3:** If an initial pose estimate is obtained, the two point clouds and the initial estimate is passed through PCL's Iterative Closest Points (ICP) function to refine the pose and get a better estimate.


    