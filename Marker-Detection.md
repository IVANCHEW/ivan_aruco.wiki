## INTRODUCTION

The Fiducial Markers used by our RGB-D Pose Estimation uses a simple design without unique identification features. Its primary purpose is to allow the computer to compute its center with the lowest computational cost. Therefore, the complexity of its design was minimised, and focus was put on permitting the most efficient methods of segmentisation.

![Marker](https://ivanchewproject.files.wordpress.com/2017/04/single_marker.jpg)

## DESIGN EXPLANATION

**Colors** : The colors were chosen as they were the least observable color within our working environment. The our marker detection process also uses the HSV color space, and these two colors have the furthest separation distance within the HSV color space to give the greatest possible contrast.

**Shape** : A circle was chosen as the basic shape, as the image centroid was an accurate estimate of the actual marker's centroid. Concentric circles were chosen to allow for (1) easier segmentation of the first inner circle from the background and (2) to eliminate false positives by requiring markers to have a pre-defined area ratio between the first and second inner circle.

## DETECTION PIPELINE

