  **Release Date:** October 15, 2026

  We are pleased to announce the release of **SeaDAS 12.0.0.**

  **Highlights of what's new:**

- **Earthdata Cloud Data Browser** – Supports searching for multiple products in single search.  Supports downloading the data file URL locations

- **Earthdata Cloud Subset Tool** – Bug fix to retain level-2 flags when subsetting by variable.  Supports 3D variables.  Supports HARP2 and SPEXone level-2 data.




- **File Reader Enhancements** – Implements file reader caching to significantly improves system performance when loading and opening files.  Supports Version-4 of HARP2 and SPEXone level-2 data



- **Improved Image Display** – Fixes display issue where highly zoomed-in images were not precisely aligning the data image of the pixel with the pixel borders.


- **Automated OCSSW Docker Management** – SeaDAS now automatically starts the OCSSW Docker container when needed, launches Docker Desktop, downloads the required container image if necessary, and restarts the container if it stops.
- **Platform and Performance Updates** – Integrated with SNAP 14.0.1 and increased the default maximum JVM heap size to 12 GB.

  SeaDAS and all related documentation are available on NASA Earthdata:
  https://www.earthdata.nasa.gov/data/tools/seadas

  For more details, read the full v12.0.0 Release Notes:
  https://github.com/seadas/seadas/wiki/SeaDAS-12-Release-Note-(Draft)