
_Sometimes a desired 'scene' will span two adjacent level-2 files in the same orbit._


<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> This SeaDAS tutorial demonstrates how to create a true color composite mapped image which combines two adjacent level-2 files of the same orbit.  Tools used are: l2bin, l3mapgen & RGB Image Tool.


* Goals:
    * Start with two level-2 SFREFL files (see Figure 1)
    * Create mapped image with default 'Platecarree' projection (see Figure 2)
    * Bonus: create mapped image with 'Lambert Equal Area' projection (see Figure 3)

<p align="center">
<img width="590" height="346" alt="TC_L2_small" src="https://github.com/user-attachments/assets/95a2efdd-a867-4382-915b-2ea25ef80e52" />
<br><i> Figure 1: True Color images of two level-2 files spanning the Black Sea </i>
</p>


&nbsp;






<p align="center">
<img width="415" height="352" alt="TC_small3" src="https://github.com/user-attachments/assets/c9df9446-fa0d-4f3a-95d7-19b98a240c37" />
<br><i> Figure 2: True Color mapped image (composite of the above level-2 files) </i>
</p>


&nbsp;



<p align="center">
<img width="358" height="415" alt="Lambert_small" src="https://github.com/user-attachments/assets/4166aa83-e1dd-4442-ac8e-47daa65bab2a" />
<br><i> Figure 3: True Color mapped image (composite of the above level-2 files): 'Lambert Equal Area' projection </i>
</p>


&nbsp;








> [!NOTE]
> This tutorial is based on `SeaDAS 11.0.0`.  


<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> This SeaDAS tutorial demonstrates how to create a true color composite mapped image by binning and mapping two adjacent level-2 files (SFREFL) of the same orbit.  Tools used are: l2bin, l3mapgen & RGB Image Tool.


## Demo

### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 0. Acquire Level-2 Files

* The level-2 files used in this example are available here:
    * [PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc)
    * [PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc)




### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 1. Create Text File List of the Level-2 Files

* Create input file: `level2_files.txt` (_* must be a plain-text file_)

        [FILE_DIRECTORY_PATH]/PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc
        [FILE_DIRECTORY_PATH]/PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc






### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 2 . Bin the Level-2 Files

* Create par file: `l2bin.par` (_* must be a plain-text file_)

        ifile=[FILE_DIRECTORY_PATH]/level2_files.txt
        ofile=[FILE_DIRECTORY_PATH]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc
        suite=TC_BRS
        prodtype=regional
        resolution=1

* Run the processor: **l2bin**

        l2bin par=l2bin.par



### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 3 . Map the Binned Files

* Create par file: `l3mapgen.par` (_* must be a plain-text file_)

        ifile=[FILE_DIRECTORY_PATH]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc
        ofile=[FILE_DIRECTORY_PATH]/PACE_OCI.2025062520250625.L3m.TC_BRS_1km.nc
        resolution=1km
        projection=platecarree

* Run the processor: **l3mapgen** 

        l3mapgen par=l3mapgen.par





### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 4 . Display True Color Image

* Load mapped file into SeaDAS: <img width="34" height="24" alt="File_Tool_Icon" src="https://github.com/user-attachments/assets/83299456-0174-473e-b495-35b8a2c3b6d3" />

* Open True Color Tool: <img width="34" height="25" alt="RGB_Tool_Icon" src="https://github.com/user-attachments/assets/074a4a31-19fe-4bd1-ac6a-42f5dd3e1ef0" />




<p align="center">
<img width="607" height="470" alt="RGB_Window" src="https://github.com/user-attachments/assets/9676ecda-a7d3-4b50-992b-271e1a8045a2" />
</p>

$${\color{black}RGB \space Image \space Tool \space GUI}$$

&nbsp;


* Select '**Profile**': `OCI_TC_BRS_620_555_465.rgb` 

* Click: `OK`


* Image is created:
 <p align="center">
<img width="584" height="512" alt="TC_Platecarre_Image" src="https://github.com/user-attachments/assets/ddb33c8a-d76f-412a-a936-ac4cca667376" />
</p>

$${\color{black}Mapped \space Image: \space Platecarree \space Projection}$$

&nbsp;





### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 3B . Create Lambert Equal Area Map of Binned Files

* Create par file: `l3mapgen_laea.par` (_* must be a plain-text file_)

        ifile=[FILE_DIRECTORY_PATH]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc
        ofile=[FILE_DIRECTORY_PATH]/PACE_OCI.2025062520250625.L3m.TC_BRS_1km.laea.nc
        resolution=1km
        projection=+proj=laea +lon_0=35.0 +lat_0=44.0
        north=67.0
        south=20.0
        west=18.0
        east=56.0

* Run the processor: **l3mapgen** 

        l3mapgen par=l3mapgen_laea.par


* Create True Color Image (see Step 4)

<p align="center">
<img width="483" height="598" alt="TC_Lambert_Image" src="https://github.com/user-attachments/assets/d4158bf9-bea2-46ac-95be-a6943f8ae91a" />
</p>

$${\color{black}Mapped \space Image: \space Lambert \space Equal \space Area \space Projection}$$

&nbsp;





> [!WARNING]
> * Each level-2 file name must include the full directory path to the file.  (If you are running from command-line in the same directory then full path is not needed)
> * The input text file 'level2_files.txt' must be a plain text file.  Make sure that your editor doesn't add any extra formatting to the file.













Note if "install_ocssw" not in environment path then give relative or full path:

        ./install_ocssw --install_dir $OCSSWROOT --tag V2022.0 --seadas


***

## Specific Objectives of this Demo: 

* In the **Earthdata Cloud Browser GUI** create a custom user region '**Arctic Circle: Iceland-Norway**' which will be available as a selectable region entry in the '**User Regions**' selector. 

* The specific bounds for this '**Arctic Circle: Iceland-Norway**' region are: 

    * North = 70.0°N
    * South = 60.0°N
    * West = 25.0°W
    * East = 10.0°E



<p align="center">
  <img width="488" height="175" src="https://github.com/user-attachments/assets/39e86b5d-dae8-43b1-b258-2eb04736cab7" />
</p>


$${\color{black}Arctic \space Circle: \space Iceland-Norway}$$

&nbsp;

<p align="center">
<img width="824" height="345" alt="Earthdata_Cloud_0" src="https://github.com/user-attachments/assets/b29d580c-fc72-44b9-a9a4-b9b5452b4020" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector}$$

&nbsp;



> [!NOTE]
> When a region is selected with the '**User Regions**' or '**Preset Regions**' selector, it will auto-populate the '**North**', '**South**', '**West**' and '**East**' fields with the region's bounding box criteria.







***

## Demo Start: 



### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 1. Create Input (Text) File Listing all Level-2 Input Files

1. Create a text file ('**level2_files.txt**') which contains the files to be binned:

        /Users/dknowles/Downloads/BlackSea/PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc
        /Users/dknowles/Downloads/BlackSea/PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc

> [!WARNING]
> * Each level-2 file name must include the full directory path to the file.  (If you are running from command-line in the same directory then full path is not needed)
> * The input text file 'level2_files.txt' must be a plain text file.  Make sure that your editor doesn't add any extra formatting to the file.


 
&nbsp;

<p align="center">
<img width="824" height="326" alt="Earthdata_Cloud_1" src="https://github.com/user-attachments/assets/e98a992f-354f-44e2-83e8-eb71408c0e7b" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector \space not \space included}$$

&nbsp;





### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 2. Add the User Regions Selector
1. To add the selector '****User Regions****' to the GUI, go to the **Earthdata Cloud Preferences GUI**.


    * (For **Mac, Linux**): Select '**Menu > SeaDAS > Settings > Seadas-Toolbox >Earthdata-Cloud**'.
    * (For **Windows**): Select '**Menu > Tools > Options > Seadas-Toolbox > Earthdata-Cloud**'.


2. Check the box '**Include 'User Regions' selector**'.
3. Click '**OK**'





&nbsp;

<p align="center">
<img width="515" height="468" alt="Earthdata_Cloud_Pref" src="https://github.com/user-attachments/assets/6205ba12-3ade-4b36-9660-340b08634979" />
</p>

$${\color{black}Earthdata \space Cloud \space Preferences \space GUI: \space include \space 'User \space Regions' \space selector}$$

&nbsp;


> [!NOTE]
> Preferences are applied when the Earthdata Cloud Data Browser GUI is opened.  So if your Earthdata Cloud Data Browser GUI is already opened, you will need to close it and reopen it in order for the 'User Regions' selector to appear.


&nbsp;







### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 3. Add the New Region to the 'User Regions' Selector
1. There is no GUI editor for adding and removing entries for the '**User Regions**' selector.  But this can be done manually by editing  the following file: '****~/.seadas/auxdata/regions/user_regions.txt****'. 

2. Add the following line to the file:
``Arctic Circle: Iceland-Norway = 70.0°N, 60.0°N, 25.0°W, 10.0°E``

    * The formatting is: `Name = North, South, West,  East` 
    * The coordinates can be space and/or comma delimited.


3. Save the file.  

&nbsp;

> [!WARNING]
> Make sure that your editor doesn't add any extra formatting to the file.  The file '****~/.seadas/auxdata/regions/user_regions.txt****' needs to remain a **plain text** file.

&nbsp;


### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 4. Close and Reopen the Earthdata Cloud Data Browser
1. To re-initialize the 'User Regions' selector you will need to close and reopen the **Earthdata Cloud Browser GUI**.


&nbsp;

<p align="center">
<img width="824" height="345" alt="Earthdata_Cloud_0" src="https://github.com/user-attachments/assets/b29d580c-fc72-44b9-a9a4-b9b5452b4020" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector \space not \space included}$$

&nbsp;



> [!TIP]
> After adding your region, verify it by selecting it in the GUI to see whether the fields '**North**', '**South**', '**West**' and '**East**' are correctly populated.  Be aware that these fields get converted to a signed decimal format.  So in example, an entry in the '****~/.seadas/auxdata/regions/user_regions.txt****' whose '**West**' component is '**77°30′00″W**' would appear in the '**West**' field as '**-77.5**'.





***


> Note May 19, 2025 is a good scene for PACE OCI


