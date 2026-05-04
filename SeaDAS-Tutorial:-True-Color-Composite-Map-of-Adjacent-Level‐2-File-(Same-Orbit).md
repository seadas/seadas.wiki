
<p align="center">
<i> "Sometimes a desired scene region is split <br>across multiple level-2 files of the same orbit" </i>
</p>



<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> This tutorial demonstrates how to create a true color composite mapped image which aggregates two adjacent level-2 files of the same orbit.  

### SeaDAS Tools:
* **_Science Processors_**: `l2bin, l3mapgen`
* **_General Tools_**: `RGB Image Tool`



### Goals:
* _**Sources/Inputs**_: Two level-2 '**SFREFL**' suite files. (_see [Figure 1](#Figure_1)_)
* _**Create**_: Composite mapped image with default '**Platecarree**' projection. (_see [Figure 2](#Figure_2)_)
* _**Create**_: Composite mapped image with '**Lambert Equal Area**' projection. (_see [Figure 3](#Figure_3)_)


<a name="Figure_1"></a>
<p align="center">
<img width="490" height="285" alt="L2files" src="https://github.com/user-attachments/assets/70f460d1-d61f-4ce7-9e92-b6a1ca72d4e6" />
<br><i> Figure 1: True Color images of two level-2 files spanning the Black Sea </i>
</p>


&nbsp;













<a name="Figure_2"></a>
<p align="center">
<img width="474" height="412" alt="Platecarree" src="https://github.com/user-attachments/assets/c9501f95-3780-4261-af7a-08e1bcd66c0c" />
<br><i> Figure 2: True Color composite mapped image: default 'Platecarree' projection   </i>
</p>


&nbsp;

<a name="Figure_3"></a>
<p align="center">
<img width="436" height="545" alt="Lambert" src="https://github.com/user-attachments/assets/6331b1fb-bff3-499b-8818-6c4886f0a757" />
<br><i> Figure 3: True Color composite mapped image: 'Lambert Equal Area' projection </i>
</p>


&nbsp;













> [!NOTE]
> This tutorial is based on `SeaDAS 11.0.0`.  





## Demo

> Instructions are intentionally brief.  See [Commentary & Notes](#Commentary_Notes) for any expanded discussion. 

### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 0. Acquire Level-2 Files

* The level-2 files used in this example are available here:
    * Download: [PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc)
    * Download: [PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc)





### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 1. Create Text File List of the Level-2 Files

* Create input file: `level2_files.txt` (_* must be a plain-text file_)

        [FILE_DIRECTORY]/PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc
        [FILE_DIRECTORY]/PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc




### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 2. Bin the Level-2 Files


* _**In the GUI:**_

    * Select '**ifile**': `[FILE_DIRECTORY]/level2_files.txt`
    * Refine '**ofile**' (if desired): `[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc`
    * Select '**suite**': `TC_BRS`
    * Select '**prodtype**': `regional`
    * Select '**resolution**': `1`
    * Click '**Run**'



* _**or At the Command-Line:**_

    * Create par file: `l2bin.par` (_* must be a plain-text file_)


            ifile=[FILE_DIRECTORY]/level2_files.txt
            ofile=[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc
            suite=TC_BRS
            prodtype=regional
            resolution=1

    * Run the processor: **l2bin**

            l2bin par=l2bin.par








### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 3 . Map the Binned Files: (using Default 'Platecarree' Projection)


* _**In the GUI:**_

    * Select '**ifile**': `[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc`
    * Refine '**ofile**' (if desired): `[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3m.TC_BRS_1km.nc`
    * Select '**projection**': `platecarree`
    * Select '**resolution**': `1km`
    * Click '**Run**'



* _**or At the Command-Line:**_

    * Create par file: `l3mapgen.par` (_* must be a plain-text file_)

            ifile=[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc
            ofile=[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3m.TC_BRS_1km.nc
            resolution=1km
            projection=platecarree

    * Run the processor: **l3mapgen** 

            l3mapgen par=l3mapgen.par





### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 4 . Create True Color Image

* Load mapped file into SeaDAS: <img width="34" height="24" alt="File_Tool_Icon" src="https://github.com/user-attachments/assets/83299456-0174-473e-b495-35b8a2c3b6d3" />

* Open '**RGB Image**' Tool: <img width="34" height="25" alt="RGB_Tool_Icon" src="https://github.com/user-attachments/assets/074a4a31-19fe-4bd1-ac6a-42f5dd3e1ef0" />




<p align="center">
<img width="607" height="470" alt="RGB_Window" src="https://github.com/user-attachments/assets/9676ecda-a7d3-4b50-992b-271e1a8045a2" />
</p>

$${\color{black}RGB \space Image \space Tool \space GUI}$$

&nbsp;


* Select '**Profile**': `OCI_TC_BRS_620_555_465.rgb` 

* Click '**OK**'


* Image is created (_see [Figure 2](#Figure_2)_):







### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 5 . Map the Binned Files: (using 'Lambert Equal Area' Projection)

* Create par file: `l3mapgen_laea.par` (_* must be a plain-text file_)

        ifile=[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc
        ofile=[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3m.TC_BRS_1km.laea.nc
        resolution=1km
        projection=+proj=laea +lon_0=35.0 +lat_0=44.0
        north=67.0
        south=20.0
        west=18.0
        east=56.0

* Run the processor: **l3mapgen** 

        l3mapgen par=l3mapgen_laea.par




### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 6 . Create True Color Image

* Follow same instructions as in Step 4, but now using the mapped file created in Step 5:  `PACE_OCI.2025062520250625.L3m.TC_BRS_1km.laea.nc`

* Image is created (_see [Figure 3](#Figure_3)_):



<a name="Commentary_Notes"></a>
## Commentary & Notes

> [!WARNING]
> * Each level-2 file name must include the full directory path to the file.  (If you are running from command-line in the same directory then full path is not needed)
> * The input text file 'level2_files.txt' must be a plain text file.  Make sure that your editor doesn't add any extra formatting to the file.










***



 <p align="center">
<img width="584" height="512" alt="TC_Platecarre_Image" src="https://github.com/user-attachments/assets/ddb33c8a-d76f-412a-a936-ac4cca667376" />
</p>

$${\color{black}Mapped \space Image: \space Platecarree \space Projection}$$

&nbsp;



<p align="center">
<img width="483" height="598" alt="TC_Lambert_Image" src="https://github.com/user-attachments/assets/d4158bf9-bea2-46ac-95be-a6943f8ae91a" />
</p>

$${\color{black}Mapped \space Image: \space Lambert \space Equal \space Area \space Projection}$$

&nbsp;




