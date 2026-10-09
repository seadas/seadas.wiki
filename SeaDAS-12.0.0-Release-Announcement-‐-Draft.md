  **Release Date:** October 15, 2026

  We are pleased to announce the release of **SeaDAS 12.0.0.**

  **Highlights of what's new:**

- **Earthdata Cloud Data Browser** – Supports searching for multiple products in single search.  Supports downloading the data file URL locations

- **Earthdata Cloud Subset Tool** – Bug Fix to retain level-2 flags when subsetting by variable.  Supports 3D variables.  Supports HARP2 and SPEXone level-2 data.




- **File Reader Enhancements** – Added support for Version 4 HARP2 and SPEXone Level-2 data. Improved file opening and loading performance by integrating SNAP 14's new file reader caching method. Significantly accelerated loading of large Level-3 mapped files in equidistant cylindrical projection.

New to SNAP 14 is the Adds new of file reader caching, which significantly improves system performance when loading and opening files.



Supports Version-4 of HARP2 and SPEXone level-2 data
Improves system performance loading large level-3 mapped files of cylindrical equidistant projection



- **Improved Image Display** – Fixed pixel alignment issues in highly zoomed-in images, ensuring accurate alignment between image data and pixel boundaries.
- **Automated OCSSW Docker Management** – SeaDAS now automatically starts the OCSSW Docker container when needed, launches Docker Desktop, downloads the required container image if necessary, and restarts the container if it stops.
- **Platform and Performance Updates** – Integrated with SNAP 14.0.1 and increased the default maximum JVM heap size to 12 GB.

  SeaDAS and all related documentation are available on NASA Earthdata:
  https://www.earthdata.nasa.gov/data/tools/seadas

  For more details, read the full v12.0.0 Release Notes:
  https://github.com/seadas/seadas/wiki/SeaDAS-12-Release-Note-(Draft)