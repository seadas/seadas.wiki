
  **Release Date:** October 15, 2026

  We are pleased to announce the release of **SeaDAS 12.0.0.**

**  Highlights of what's new:**

  - Enhanced Earthdata Cloud Data Browser – Multi-product searches, file name filtering, saving data file URLs to a text file, browse
    images for both NRT and refined data, HARP2 and SPEXone search, and easier download directory setup. The mission and product list
    is refreshed from NASA's CMR each time the browser opens, so newly released OB_CLOUD collections appear without a SeaDAS update,
    and all OB_CLOUD missions are listed with their valid date ranges.
  - Earthdata Cloud Subset Tool – Spatial and variable subsetting for HARP2 and SPEXone Level-2 data, and level-2 quality flags
    (l2_flags) are now kept when subsetting by variable. The Subset button is shown only for Level-2 files.
  - Improved Data Handling – Support for V4 HARP2 and SPEXone Level-2 data, decimal wavelengths for support data files, a new
    preference to skip bad navigation lines at the beginning and end of a data set, and precise alignment of highly zoomed-in images
    with pixel borders.
  - OCSSW in Docker – OCSSW installation and processing through Docker validated on Windows, including OCSSW V2026.4 with PACE OCI
    support and OCI Level-1B to Level-2 processing with l2gen. SeaDAS now starts the OCSSW Docker container automatically, and fixes
    include the l2gen Parameter XML error and missing band files when processing Landsat data.
  - Science Processor GUI Updates – Duplicate suite entries removed from L2Bin and L3Mapgen, a corrected L2Bin preference default, new
    projection options in L3Mapgen, and a new auto-filled output file (ofile) field in L3Bindump.
  - Platform and Installers – Integrated with SNAP 14 and Java 21. Installers with and without a bundled JRE for Windows, Linux and
    Apple Silicon macOS. Default virtual memory increased to 12 GB. Intel-based Macs remain unsupported.

  SeaDAS and all related documentation are available on NASA Earthdata:
  https://www.earthdata.nasa.gov/data/tools/seadas

  For more details, read the full v12.0.0 Release Notes:
  https://github.com/seadas/seadas/wiki/SeaDAS-12-Release-Note-(Draft)

  --
  SeaDAS Team

  ---