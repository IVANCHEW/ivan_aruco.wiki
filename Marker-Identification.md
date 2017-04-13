## INTRODUCTION

The Fiducial Markers used in our RGB-D Pose Estimation system lacks unique visual features which will allow us to identify each individual marker. Instead, we use the separation distance between the marker and its neighbors to compute unique descriptors which can be matched to a database; allowing the identification of a specific marker.

## GENERAL IDENTIFICATION PROCEDURE

**Step 1:** After the marker is detected and its center is located in the RGB image, its corresponding point cloud position is determine and its 3D coordinate position is retrieved.

**Step 2:** With each marker's 3D coordinate known, the descriptors are computed.

**Step 3:** After the descriptor for each marker is computed, they are searched for a matching descriptor from a pre-defined database.

**Step 4:** If a match is found, the marker and its neighbours involved in the descriptor matching can be uniquely identified.

## STEP 1: MARKER'S 3D POSITION RETRIEVAL

The 3D position of the marker's center is determined through the use of point cloud information. The marker's pixel position can be translated to a corresponding point cloud index from which we are able to obtain the center's X, Y and Z cartesian coordinate with respect to the camera. We retrieve the point cloud and rgb images from the following ROS topics published by the [Kinect Bridge](https://github.com/code-iai/iai_kinect2).
- /kinect2/sd/points
- /kinect2/sd/image_color_rect

The pixel coordinate can be translated to a point cloud index with: 

    cv::Point2f p;
    int index_temp = (p.y) * frame_width + p.x;

![Point Cloud Correspondence](https://ivanchewproject.files.wordpress.com/2017/04/point_cloud_correspondence.jpg)

## STEP 2: DESCRIPTOR COMPUTATION

Given that there are n markers detected within the scene, each marker will have a descriptor of size (n − 1).
And each element of descriptor i will contain the separation distance between element i and a neighbour element,
j, calculated as the Euclidean distance.

After the elements within a descriptor are calculated, they are sorted according to magnitude, beginning with the smallest, using an **Insertion Sort** algorithm.

	for (int n=0; n < feature_desc.size() ; n++){
		bool lowest_score = true;
		int front_of_index;
		std::vector <float> sorted_desc;
		std::vector <int> sorted_index;
		sorted_desc.push_back(feature_desc[n][0]);
		sorted_index.push_back(feature_desc_index[n][0]);
		for (int i=1; i<feature_desc[n].size(); i++){    
			lowest_score = true;  
			for (int  j=0 ; j < sorted_desc.size() ; j++){   
				if(feature_desc[n][i] <= sorted_desc[j]){
					front_of_index = j;
					lowest_score = false;
					break;
				}       
			}
			if (lowest_score==false){
				sorted_desc.insert(sorted_desc.begin() + front_of_index, feature_desc[n][i]);     
				sorted_index.insert(sorted_index.begin() + front_of_index, feature_desc_index[n][i]);           
			}
			else if(lowest_score==true){
				sorted_desc.push_back(feature_desc[n][i]);
				sorted_index.push_back(feature_desc_index[n][i]);
			}
		}
		feature_desc_index[n].swap(sorted_index);
		feature_desc[n].swap(sorted_desc);
	}
	printDescriptors();

![Accuracy Test](https://ivanchewproject.files.wordpress.com/2017/04/accuracy-test-indexed-med-size.jpg)

In the image above containing three markers, the database descriptors will be:
* Marker(0) : 0.080 (1) , 0.200 (2)
* Marker(1) : 0.080 (0) , 0.215 (2)
* Marker(2) : 0.200 (0) , 0.215 (1) 

## STEP 3 AND 4: SEARCH FOR MATCHING DATABASE DESCRIPTORS

There is no possible way to distinguish the identification of individual markers within a scene as they are all visually uniform (As seen from the image below). To identify them, Step 1 and 2 are first executed to obtain a description of each marker, following which, we attempt to match the scene's marker description with that within a database. A matching description allows us to identify a marker.

![Descriptor Matching](https://ivanchewproject.files.wordpress.com/2017/04/descriptor_matching.jpg)

The following algorithm is used to determine a match. Once a match is found, the search is terminated as it allows us to identify at least three markers; which is sufficient for the pose estimation.