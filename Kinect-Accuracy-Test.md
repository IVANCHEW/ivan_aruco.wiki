## Introduction

This section evaluates the accuracy of the pose estimation by measuring the accuracy of the feature point retrieval process. A set of fiducial markers are printed on a plane with their positions known with respect to the neighbouring markers. The RGB image is used to determine the centroid of each marker and the centroid's positions are retrieved from Point Cloud data. 

The separation distance between the marker identified as "Marker 0" and its neighbouring markers are computed and compared with a ground truth, 200 sample measurements were taken at each distance. The test is then repeated by varying the distance between the marker board and the camera (From the nearest possible distance to the furthest, with an increment of 10cm per experiment). Two sets of graph are plotted:

(1) One graph to show the spread of the measurement over each distance
(2) One graph to show the spread of the measurement over time and distance

## Setup

![Setup](https://ivanchewproject.files.wordpress.com/2017/05/setup.jpg)

## Results: Spread of Measurement over each Distance

![Graph1](https://ivanchewproject.files.wordpress.com/2017/05/factors_graph.jpg)

## Results: Spread of Measurement over Time and Distance

![Graph2](https://ivanchewproject.files.wordpress.com/2017/05/timebased_graph.jpg)

## Discussion

At distances between 1.5m and 1.8m, the measurement "clusters" can be clearly observed. I have not yet determined the reason for such measurement behavior; and the pattern for such a measurement exists in both calibrated and calibrated cameras.

The distance at which measurements are most repeatable is at a distance of 1.4m from the marker board. At 1.9m from the marker board, the measurement has the least variance. 

Additional experiments were conducted at 1.4m and 1.9m to verify the repeat-ability of the results.

The distribution of the measured between Marker 0 and Marker 1 can be seen below, a best fit polynomial function 2 degrees was determined using the numpy polyfit function:

![Marker0-1 Distribution](https://ivanchewproject.files.wordpress.com/2017/05/distribution.png)