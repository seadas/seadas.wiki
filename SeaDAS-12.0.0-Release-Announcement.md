  ---

  **Release Date**: October 15, 2026

  We are pleased to announce the release of **SeaDAS 12.0.0.**

  **Highlights of what's new:**

  - Enhanced Earthdata Cloud Data Browser
    - Search for multiple products in a single search
    - Filter search results by file name
    - Save the data file URLs to a text file
    - Browse images shown for both NRT and refined data
    - Search for HARP2 and SPEXone data
    - Easier configuration of the download directory
    - Mission and product list refreshed from NASA's CMR each time the browser opens, so newly released OB_CLOUD collections appear
      without a SeaDAS update
    - All OB_CLOUD missions listed, with their valid date ranges
  - Earthdata Cloud Subset Tool
    - Spatial and variable subsetting for HARP2 and SPEXone Level-2 data
    - Level-2 quality flags (l2_flags) kept when subsetting by variable
    - Subset button shown only for Level-2 files
  - Improved Data Handling
    - Support for V4 HARP2 and SPEXone Level-2 data
    - Decimal wavelengths displayed for support data files
    - New preference to skip bad navigation lines at the beginning and end of a data set
    - Highly zoomed-in images now line up exactly with the pixel borders
  - OCSSW in Docker
    - OCSSW installation and science processing through Docker validated on Windows
    - Installation of OCSSW V2026.4 with PACE OCI support verified through the SeaDAS GUI
    - PACE OCI Level-1B to Level-2 processing with l2gen verified through Docker on Windows
    - SeaDAS starts the OCSSW Docker container automatically when needed
    - Fixes for the l2gen "problem creating Parameter XML file" error and for missing band files when processing Landsat data
  - Science Processor GUI Updates
    - L2Bin and L3Mapgen: duplicate suite entries no longer displayed
    - L2Bin: bad preference default value fixed
    - L3Mapgen: new projection options
    - L3Bindump: new output file (ofile) field, filled in automatically from the input file
  - Platform and Installers
    - Integrated with SNAP 14 and Java 21
    - Installers with and without a bundled JRE for Windows, Linux and Apple Silicon macOS
    - Default virtual memory increased to 12 GB
    - Intel-based Macs remain unsupported

  SeaDAS and all related documentation are available on NASA Earthdata:
  https://www.earthdata.nasa.gov/data/tools/seadas

  For more details, read the full v12.0.0 Release Notes:
  https://github.com/seadas/seadas/wiki/SeaDAS-12-Release-Note-(Draft)

  --
  SeaDAS Team

  ---