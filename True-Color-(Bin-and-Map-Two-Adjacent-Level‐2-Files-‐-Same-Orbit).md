
_Sometimes a desired 'scene' will span two adjacent level-2 files in the same orbit._


<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> This SeaDAS tutorial demonstrates how to create a true color composite mapped image which combines two adjacent level-2 files of the same orbit.  Tools used are: l2bin, l3mapgen & RGB Image Tool.




<p align="center">
<img width="415" height="352" alt="TC_small3" src="https://github.com/user-attachments/assets/c9df9446-fa0d-4f3a-95d7-19b98a240c37" />
<br><i> Figure 1: True Color mapped image (composite of the above level-2 files) </i>
</p>


&nbsp;




* Goals:
    * Create composite mapped image with default 'Platecarree' projection (see Figure 1)
    * The source input is two level-2 SFREFL files (see Figure 2)
    * Bonus: create composite mapped image with 'Lambert Equal Area' projection (see Figure 3)




<p align="center">
<img width="590" height="346" alt="TC_L2_small" src="https://github.com/user-attachments/assets/95a2efdd-a867-4382-915b-2ea25ef80e52" />
<br><i> Figure 2: True Color images of two level-2 files spanning the Black Sea </i>
</p>


&nbsp;


<p align="center">
<img width="358" height="415" alt="Lambert_small" src="https://github.com/user-attachments/assets/4166aa83-e1dd-4442-ac8e-47daa65bab2a" />
<br><i> Figure 3: True Color mapped image (composite of the above level-2 files): 'Lambert Equal Area' projection </i>
</p>


&nbsp;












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










***


