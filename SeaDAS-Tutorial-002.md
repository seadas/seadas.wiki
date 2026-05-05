
# SeaDAS Tutorial ‐ L3Mapgen Regional Scene Lambert Equal Area Projection

<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> This tutorial demonstrates how to create a level-3 mapped regional scene image using a 'Lambert Equal Area' projection.  



* ### SeaDAS Tools:
    * **_Science Processors_**: `l3mapgen`
    * **_General Tools_**: `RGB Image Tool`




* ### Objectives
    * _**Sources/Inputs**_: Level-3 binned file
    * _**Create**_: Level-3 mapped image using '**Lambert Equal Area**' projection. (_see [Figure 1](#Figure_1)_)
    * _**Preceding Binning Tutorials**_:
        * SeaDAS Tutorial: [L3Mapgen Regional Scene Platecarre Projection](https://github.com/seadas/seadas/wiki/1.-New-%E2%80%90-SeaDAS-Tutorial-%E2%80%90-L3Mapgen-Regional-Scene-Lambert-Equal-Area-Projection)   



<a name="Figure_1"></a>
<p align="center">
<img width="436" height="545" alt="Lambert" src="https://github.com/user-attachments/assets/6331b1fb-bff3-499b-8818-6c4886f0a757" />
<br><i> Figure 1: True Color mapped image: 'Lambert Equal Area' projection </i>
</p>


&nbsp;














## Demo

> Instructions are intentionally brief.  See [Commentary & Notes](#Commentary_Notes) for any expanded discussion. 

&nbsp;
### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> _Step 0_ : Start with Level-3 Binned File

* Level-3 binned file: `[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc`
    * To create level-3 binned file see 'Step 3' of<br>[SeaDAS Tutorial: Create True Color Composite Map of Adjacent Level‐2 Files (Same Orbit)](https://github.com/seadas/seadas/wiki/1.-NEW-%E2%80%90-SeaDAS-Tutorial:-Create-True-Color-Composite-Map-of-Adjacent-Level%E2%80%902-Files-(Same-Orbit))





&nbsp;
### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> _Step 1_ : Map the Binned File (_'Lambert Equal Area' Projection_)


* _**In the GUI:**_

    * Open '**l3mapgen**' GUI: (Menu > SeaDAS-Toolbox > SeaDAS Processors > l3mapgen)
    * Select '**ifile**': `[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc`
    * Specify '**ofile**': `[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3m.TC_BRS_1km.laea.nc`
    * Specify '**projection**': `+proj=laea +lon_0=35.0 +lat_0=44.0`
    * Specify '**north**': `67.0`
    * Specify '**south**': `20.0`
    * Specify '**west**': `18.0`
    * Specify '**east**': `56.0`
    * Select '**resolution**': `1km`
    * Click '**Run**'



* _**or At the Command-Line:**_

    * Create par file: `l3mapgen_laea.par` (_* must be a plain-text file_)

            ifile=[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3b.TC_BRS_1km.nc
            ofile=[FILE_DIRECTORY]/PACE_OCI.2025062520250625.L3m.TC_BRS_1km.laea.nc
            projection=+proj=laea +lon_0=35.0 +lat_0=44.0
            north=67.0
            south=20.0
            west=18.0
            east=56.0
            resolution=1km


    * Run the processor: **l3mapgen** 

            l3mapgen par=l3mapgen_laea.par





&nbsp;
### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> _Step 2_ : Create True Color Image

* _**In the GUI:**_

    * Load mapped file (_'ofile' from Step 1_) into SeaDAS: (_Menu > File > Open File_) <img width="34" height="24" alt="File_Tool_Icon" src="https://github.com/user-attachments/assets/83299456-0174-473e-b495-35b8a2c3b6d3" />

    * Open '**RGB Image**' Tool: (_Menu > Window > RGB Image_) <img width="34" height="25" alt="RGB_Tool_Icon" src="https://github.com/user-attachments/assets/074a4a31-19fe-4bd1-ac6a-42f5dd3e1ef0" /> 


        * Select '**Profile**': `OCI_TC_BRS_620_555_465.rgb` (_Most of the fields get auto-filled_)

        * Click '**OK**' (_Image is create: see [Figure 1](#Figure_1)_)





&nbsp;
&nbsp;

<a name="Commentary_Notes"></a>







## Commentary & Notes

> [!NOTE]
> This tutorial is based on `SeaDAS 11.0.0`.  









