## Pipeline Steps

## Preprocess Steps

* Done in new pipeline
* All operations except are logged in a database table.
* CZI file to TIF - done on muralis, approx 6 minutes per czi file.
  * Slides table gets updated with status, time and file size of each czi file
  * Slides_czi_to_tif table gets updated with status, time and file size of each tif file
* Set depth to 8 for all images.
* Flip, rotate all images.
* Linear normalize for counter stain channel, normalize other channels according to new algorithm.
* Adaptive normalization.
* Channels combined into one image for sections.
* Scaled down images set available for viewing.

## Alignment process
* Done in existing GUI that has been upgraded to Python 3. 
* All necessary GUI files and supporting files imported in the new pipeline project.
* All files cleaned up of any unnecessary code and ported to Python 3.
* All files run through pylint

## Post processing
* Files renamed to proper numbering.
* Precomputing step for Neuroglancer
* Precomputed files placed in appropriate dir for access by web server.