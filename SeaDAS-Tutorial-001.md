
# SeaDAS Tutorial: L2Bin for True Color Composite of Adjacent Level‐2 Files (Same Orbit)

<!--
<p align="center">
<i> "Sometimes a desired scene region is split <br>across multiple level-2 files of the same orbit" </i>
</p>
-->



<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> This tutorial demonstrates how to create a true color composite mapped image which aggregates two adjacent level-2 files of the same orbit.  



* ### SeaDAS Tools:
    * **_Science Processors_**: `l2bin`





* ### Objectives

    * _**Sources/Inputs**_: Two level-2 '**SFREFL**' suite files. (_see [Figure 1](#Figure_1)_)
    * _**Create**_: Composite level-3 binned file
    * _**Subsequent Mapping Tutorials**_:
        * SeaDAS Tutorial: [L3Mapgen Regional Scene Platecarre Projection](https://github.com/seadas/seadas/wiki/1.-New-%E2%80%90-SeaDAS-Tutorial-%E2%80%90-L3Mapgen-Regional-Scene-Lambert-Equal-Area-Projection) (_see [Figure 2](#Figure_2)_)
        * SeaDAS Tutorial: [L3Mapgen Regional Scene Lambert Equal Area Projection](https://github.com/seadas/seadas/wiki/1.-New-%E2%80%90-SeaDAS-Tutorial-%E2%80%90-L3Mapgen-Regional-Scene-Lambert-Equal-Area-Projection) (_see [Figure 3](#Figure_3)_)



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














## Demo

> Instructions are intentionally brief.  See [Commentary & Notes](#Commentary_Notes) for any expanded discussion. 

&nbsp;
### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> _Step 0_ : Acquire Level-2 Files

* The level-2 files used in this example are available here:
    * Download: [PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc)
    * Download: [PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc)




&nbsp;
### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> _Step 1_ : Create Text File List of the Level-2 Files

* Create input file: `level2_files.txt` (_* must be a plain-text file_)

        [FILE_DIRECTORY]/PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc
        [FILE_DIRECTORY]/PACE_OCI.20250625T095656.L2.SFREFL.V3_1.nc



&nbsp;
### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> _Step 2_ : Bin the Level-2 Files


* _**In the GUI:**_

    * Open '**l2bin**' GUI: (Menu > SeaDAS-Toolbox > SeaDAS Processors > l2bin)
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







&nbsp;
&nbsp;

<a name="Commentary_Notes"></a>







## Commentary & Notes

> [!NOTE]
> This tutorial is based on `SeaDAS 11.0.0`.  




> [!WARNING]
> * Each level-2 file name must include the full directory path to the file.  (If you are running from command-line in the same directory then full path is not needed)
> * The input text file 'level2_files.txt' must be a plain text file.  Make sure that your editor doesn't add any extra formatting to the file.





***








