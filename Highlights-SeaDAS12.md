

- Increased default virtual memory to 12 Gig.



* **Earthdata Cloud Data Browser:**
  * Supports searching for multiple products in single search
  * Supports downloading the data file URL locations



* **Earthdata Cloud Subset Tool:**
  * Supports HARP2 and SPEXone level-2 data (spatial subset and variable subset)
  * Bug Fix: supports retention of level-2 flags when subsetting by variable




## File Readers
>Modifications to the file readers.

* **File/Sensor Support:** _Support includes features such as reading a file, adding band groupings, flipping scene data, etc._ 
  * Bug Fix: HARP2, SPEXone, OLCI S3A and OLCI S3B level-2 data are now displayed correctly regarding east-west orientation
  * Supports Version-4 of HARP2 and SPEXone level-2 data
  * Improves system performance loading large level-3 mapped files of cylindrical equidistant projection



## General Tools
>Modifications to the general tools.

  * Bug Fix: fixes display issue where highly zoomed-in images were not precisely aligning the data image of the pixel with the pixel borders.



## Science Processors
> Modifications to the GUI support of the SeaDAS science processors (OCSSW)




## Docker
  * SeaDAS starts the OCSSW Docker container automatically when needed, starting Docker Desktop and downloading the
    seadas/ocssw-run:12.0.0 image if necessary, and restarts it if it stops.


