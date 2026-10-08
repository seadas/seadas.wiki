  **Release Date:** October 15, 2026

  We are pleased to announce the release of **SeaDAS 12.0.0.**

  **Highlights of what's new:**

- **Enhanced Earthdata Cloud Data Browser** – Added support for searching multiple products in a single search and downloading a list of data file URLs.
- **Earthdata Cloud Subset Tool** – Added spatial and variable subsetting support for HARP2 and SPEXone Level-2 products. Enhanced variable subsetting to support 3D variables, including PACE OCI Rrs data, and preserve Level-2 quality flags across all supported missions.
- **File Reader Enhancements** – Added support for Version 4 HARP2 and SPEXone Level-2 data. Improved file opening and loading performance through SNAP 14's new file reader caching, particularly for large Level-3 mapped files. Significantly accelerated loading of large Level-3 mapped files in equidistant cylindrical projection.
- **Improved Image Display** – Fixed pixel alignment issues in highly zoomed-in images, ensuring accurate alignment between image data and pixel boundaries.
- **Automated OCSSW Docker Management** – SeaDAS now automatically starts the OCSSW Docker container when needed, launches Docker Desktop, downloads the required container image if necessary, and restarts the container if it stops.
- **Platform and Performance Updates** – Integrated with SNAP 14.0.1 and increased the default maximum JVM heap size to 12 GB.

  SeaDAS and all related documentation are available on NASA Earthdata:
  https://www.earthdata.nasa.gov/data/tools/seadas

  For more details, read the full v12.0.0 Release Notes:
  https://github.com/seadas/seadas/wiki/SeaDAS-12-Release-Note-(Draft)