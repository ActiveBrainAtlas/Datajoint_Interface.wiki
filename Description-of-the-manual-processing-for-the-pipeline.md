* Manual: User determines a "root filepath" and starts the docker
* Automatic: Extract Tiffs from CZI, create viewable thumbnails for each image
* Manual: User creates the sorted_filenames.txt file with built in GUI. (OR pipeline prompts user to find an existing one)
* Manual: User scrolls through thumbnails, can rotate by 90 degree increments (batch or individual) (want rostral=left caudal=right) [10 minutes]
* Automatic: linear 8-bit stretch normalization on NTB images. section-to-section alignment script
* Manual: User corrects erroneous section-to-section alignments [20 minutes to 1 hour]
* Manual: User creates initial masks via interactive GUI. Involves drawing large, blocky polygons around the tissue every 50 sections or so. This provides a starting point for the automatic mask generation (the polygons can only shrink) [15 minutes]
* Automatic: Generate masks automatically using the initial masks made by the user [>12 hours]
* Manual: User correct erroneous masks by creating/deleting/moving vertices that make up the mask polygon. [severa hours for thionin, 30 minutes for NTB]
* Automatic: Create "full brain crop" spanning only the tissue covered by masks, dot product images with masks. All images cropped to the same size. NTB images go through the adaptive intensity normalization now that masks are finished.
* Manual: User create the "brainstem crop" by adjusting 3D bounding box. Uses custom GUI. [5 minutes]
* Automatic: Generate images using this crop. Images reduced in size.
* Manual: User specifies center points of the structures "3N_R" and "12N" as anchor points for a rough, global atlas fit.
* Automatic: Run classifiers on the images. User can specify various parameters.