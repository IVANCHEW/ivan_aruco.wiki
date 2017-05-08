## INTRODUCTION

The Fiducial Markers used by our RGB-D Pose Estimation uses a simple design without unique visual identification features. Its primary purpose is to allow the computer to compute the marker's center with the lowest computational cost. Therefore, the complexity of its design was minimised, and focus was put on using the most efficient methods of segmentisation.

![Marker](https://ivanchewproject.files.wordpress.com/2017/04/single_marker.jpg)

## DESIGN EXPLANATION

**Colors** : The colors were chosen as they were the least observable color within our working environment. Our marker detection process also the HSV color space, and these two colors have the furthest separation distance within the HSV color space to give the greatest possible contrast.

**Shape** : A circle was chosen as the basic shape, as the image's center of moment is an accurate estimate of the actual marker's centroid. Concentric circles were chosen to allow for (1) easier segmentation of the first inner circle from the background and (2) to eliminate false positives by requiring markers to have a pre-defined area ratio between the first and second inner circle.

## DETECTION PIPELINE

![Detection Pipeline](https://ivanchewproject.files.wordpress.com/2017/04/marker-detection31.png)

**Step 1:** The image is blurred to remove noise. This procedure is useful for grainy images or images taken in low light. However for small markers, this step should be avoided as it could blur out important features.

**Step 2:** A targeted HSV value is specified together with a threshold which allows pixels containing HSV values within the upper and lower limits to be copied onto a binary image. For the marker above, **only the purple pixels are selected, while the green pixels are discarded**.

![Image Processing 1](https://ivanchewproject.files.wordpress.com/2017/04/image_processing.jpg)

**Step 3:** The openCV findContours function is used to identify clusters of pixels, together with their separation boundaries.

**Step 4:** A minimum and maximum area is used to filter the detected contours. This allows the selection of clusters that are of the expected marker size. Do note that the range can vary largely if the camera is moved either towards or away from the marker.

**Step 5:** openCV contour objects contain hierarchy data, which gives information on whether a contour (child) is within another contour (parent). This information was used to select only contours with a single child and no parent, which is a characteristic of a circle with one inner circle.

**Step 6:** Lastly, the areas of the parent and child contours are computed, and their ratio determined. A min and max ratio is used to allow only contours that pass this threshold to be confirmed as a marker, eliminating all other false positives.