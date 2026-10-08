  Release Date: October 15, 2026

  We are pleased to announce the release of SeaDAS 12.0.0.
  Highlights of what's new:

- Enhanced Earthdata Cloud Data Browser – Added support for searching multiple products in a single search and downloading a list of data file URLs.
- Earthdata Cloud Subset Tool – Added spatial and variable subsetting support for HARP2 and SPEXone Level-2 products. Enhanced variable subsetting to support 3D data and preserve Level-2 quality flags across all supported missions.
- Improved Data Handling – Corrected east-west image orientation for HARP2, SPEXone, and Sentinel-3A/3B OLCI Level-2 products. Added support for Version 4 HARP2 and SPEXone Level-2 products, improved loading performance for large Level-3 mapped files, and fixed pixel alignment issues at high zoom levels.
- OCSSW Docker Integration – SeaDAS now automatically starts and configures the OCSSW Docker container, simplifying access to science processing capabilities.
- Platform and Installer Updates – Integrated with SNAP 14.0.1 and Java 21. Increased the default maximum JVM heap size to 12 GB and introduced an improved Windows installer.

  SeaDAS and all related documentation are available on NASA Earthdata:
  https://www.earthdata.nasa.gov/data/tools/seadas

  For more details, read the full v12.0.0 Release Notes:
  https://github.com/seadas/seadas/wiki/SeaDAS-12-Release-Note-(Draft)