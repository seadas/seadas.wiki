# UNDER CONSTRUCTION 

## Overview: 


**Goal and Specifics:** Bin and map the `chlor_a` product of a `PACE-OCI` `level-2` file with a focus on flag masking.

  * Use a publicly distributed `PACE-OCI` `level-2` `BGC` file
  * Use the `chlor_a` product.
  * Maintain near-native resolution (in this case 1km).
  * Use the science processors: l2bin and l3mapgen.
  * Two flagging scenarios:
    * Scenario 1: Apply limited flag masking to preserve much of the level-2 data.
    * Scenario 2: Apply full science quality flag masking.


 


**Input:** `PACE-OCI` `level-2` `BGC` file (image is of `chlor_a` product):  

<p align="center">
<img height="500" alt="PACE_OCI_20250625T095156_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/c2617ea0-cc2f-44a8-8d8d-2bf2802a37c8" />
</p>

> [!NOTE]
>* Input `level-2` file used in this cookbook entry (link could be subject to change):
>    * [PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc)



**Output (Scenario 1 - Limited flag masking):** 
 

For this scenario, the applied flag masking restriction is less than that of the full science quality (default) masking.  The advantage is getting more retrievals to better retain much of the source level-2 data.  This scenario masks out all the default science quality flags except for `STRAYLIGHT`, `COCCOLITH`, `HISATZEN`, `NAVWARN`, `HIGLINT`.

Output files are a `level-3 binned` file and a `level-3 mapped` file.  The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):
 
<p align="center">
<img height="500" alt="PACE_OCI_20250625T095156_L3m_DAY_chlor_a_limitedFlags_chlor_a" src="https://github.com/user-attachments/assets/0a206c06-c47c-4e21-9f94-b031664d8fdc" />

</p>



**Output (Scenario 2 - Full science quality flag masking):**  
This scenario applies full science quality (default) masking.  

Output files are a `level-3 binned` file and a `level-3 mapped` file.  The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):

<p align="center">

<img  height="500" alt="PACE_OCI_20250625T095156_L3m_DAY_chlor_a_defaultFlags_chlor_a" src="https://github.com/user-attachments/assets/76dda22b-efd7-4905-823e-2dc5c23d4576" />


</p>









## Workflow:

**Step 1:**
<p align="center">
<img width="571" alt="Screenshot 2026-12-02 at 8 04 33 AM" src="https://github.com/user-attachments/assets/4bf63e1b-c3a5-4584-8ad2-a494953798b9" />

</p>

**Step 2:**
<p align="center">
<img width="697"  alt="Screenshot 2026-12-02 at 8 04 41 AM" src="https://github.com/user-attachments/assets/9c9c63a8-6703-46d2-891a-a26590e49f75" />

</p>







## Running from the command line:

<a name="Step1"></a>
### Step 1 (Command Line): 

Run the science processor `l2bin`.

Command (Scenario 1 - Limited Flag Masking):
```
l2bin par=l2bin_chlor_a_limitedFlags.par
```


Command (Scenario 2 - Full Flag Masking):
```
l2bin par=l2bin_chlor_a_fullFlags.par
```


Contents of text-based file `l2bin_chlor_a_limitedFlags.par`:
```
ifile=[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc
ofile=[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a_limitedFlags.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,CLDICE,LOWLW,CHLWARN,CHLFAIL,MAXAERITER,HISOLZEN,NAVFAIL,FILTER
resolution=1
area_weighting=2
rowgroup=2000
```



Contents of text-based file `l2bin_chlor_a_fullFlags.par`:
```
ifile=[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc
ofile=[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a_fullFlags.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT
resolution=1
area_weighting=2
rowgroup=2000
```


> [!CAUTION] 
> * You should in general always use the full path name to the file.  However, using just the file name without the path will work provided you run this at the command line from the same directory as the input files.  Most likely the GUI will fail to load if the full pathname is not included.


> [!NOTE]
> * If `l3bprod` is not specified then it will bin all the products found in the input `level-2` file(s)
> * The product `rhos` is a 3D product which is governed by the wavelengths in `output_wavelengths`.  So this example will limit the binned output to just 465nm, 555nm and 620nm wavelengths (which will serve as the basis for producing the True Color RGB image).  If `output_wavelengths` is not specified then all wavelengths in the `level-2` file will be retained in the `level-3 binned` file.
> * If `flaguse` is not specified then the defaults will be used.  The `flaguse` entry shown in this example is only NAVFAIL and ATMFAIL, so essentially everything that can be binned gets binned.
> * The parameter `area_weighting` is set to `2` (`pixel bounding box`) since the binning resolution is close to or higher than the native resolution of the input `level-2` file(s).  
> * The parameter `rowgroup` is increased here (instead of using the smaller default) to improve performance when run at high resolution for many files.











## Running from the command line:

<a name="Step1"></a>
### Step 1 (Command Line): 

Run the science processor `l2bin` (with limited quality masking).

Command:
```
l2bin par=l2bin_chlor_a.par
```

Contents of text-based file `l2bin_chlor_a.par`:

Scenario 1:
```
ifile=[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc
ofile=[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a_limitedFlags.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,CLDICE,LOWLW,CHLWARN,CHLFAIL,MAXAERITER,HISOLZEN,NAVFAIL,FILTER
resolution=1
area_weighting=2
rowgroup=2000
```

Contents of text-based file `l2bin_chlor_a.par`:

Scenario 2:
```
ifile=[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc
ofile=[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a_fullFlags.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT
resolution=1
area_weighting=2
rowgroup=2000
```


> [!CAUTION] 
> * You should in general always use the full path name to the file.  However, using just the file name without the path will work provided you run this at the command line from the same directory as the input files.  Most likely the GUI will fail to load if the full pathname is not included.


> [!NOTE]
> * If `l3bprod` is not specified then it will bin all the products found in the input `level-2` file(s)
> * The product `rhos` is a 3D product which is governed by the wavelengths in `output_wavelengths`.  So this example will limit the binned output to just 465nm, 555nm and 620nm wavelengths (which will serve as the basis for producing the True Color RGB image).  If `output_wavelengths` is not specified then all wavelengths in the `level-2` file will be retained in the `level-3 binned` file.
> * If `flaguse` is not specified then the defaults will be used.  The `flaguse` entry shown in this example is only NAVFAIL and ATMFAIL, so essentially everything that can be binned gets binned.
> * The parameter `area_weighting` is set to `2` (`pixel bounding box`) since the binning resolution is close to or higher than the native resolution of the input `level-2` file(s).  
> * The parameter `rowgroup` is increased here (instead of using the smaller default) to improve performance when run at high resolution for many files.


<a name="Step2"></a>
### Step 2 (Command Line): 

Run the science processor `l3mapgen` to create a `level-3 mapped` image of the `level-3 binned` file.

Command:
```
l3mapgen par=l3mapgen_chlor_a.par
```

Contents of text-based file `l3mapgen_chlor_a.par` (Same for both Scenario 1 and Scenario 2):
```
ifile=[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a.nc
ofile=[full_path_to_file]PACE_OCI.20250625T095156.L3m.DAY.chlor_a.nc
product=chlor_a
projection=platecarree
resolution=1km
interp=area
num_cache=2000
```

> [!NOTE]
> * If `product` is not specified then it will map all the products found in the input `level-3 binned` file(s)
> * The parameter `projection` has been set to `albersconic` since this is a northern scene and this will display the scene more clearly and naturally than `platecarree` would.  
> * The parameter `num_cache` is increased here (instead of using the smaller default) to improve performance when run for many files at high resolution.

> [!TIP]
> * The `albersconic` projection (as used here without the added parameters) is dynamically determined based on the geographic bounds on the  level-3 binned file.  In this case it uses: `projection="+proj=aea +ellps=WGS84 +datum=WGS84 +lon_0=-19.730164 +lat_0=63.625000 +lat_1=42.890625 +lat_2=84.359375"`. If a consistent projection is desired, you can specify the full proj string, (for example: `projection="+proj=aea +lon_0=-20.0 +lat_0=60.0 +lat_1=50.0 +lat_2=70.0"`).




## Running from the SeaDAS GUI:

### Step 1 (GUI): 

Run the science processor `l2bin` (with full quality masking).

* Open `l2bin GUI` (located at `Menu > SeaDAS-Toolbox > SeaDAS Processors > l2bin`)
* Select/specify the following:
  * `ifile` = `[full_path_to_file]PACE_OCI.20250625T095156.L2.SFREFL.V3_1.nc`
  * `l3bprod` = `rhos`
  * `output_wavelengths` = `465,555,620`
  * `resolution` = `1` 
  * `area_weighting` = `2`
  * `rowgroup` = `2000` 
  * `ofile` = `[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.rhos.nc`
* The following gets auto-filled when 'ifile` or `suite` is selected:
  * `flaguse` = `NAVFAIL,ATMFAIL`
  * `prodtype` = `regional` 
* Click `Run`




> [!NOTE]
> * [See notes for Step 1](#Step1)

Here's the filled out `l2bin` GUI:

<p align="center">
<img width="975" alt="Screenshot 2026-12-02 at 9 29 29 AM" src="https://github.com/user-attachments/assets/0424b763-12d1-4d73-bcd4-0a22a196d26f" />

</p>








### Step 2 (GUI): 

Run the science processor `l3mapgen` to create a `level-3 mapped` image of the `level-3 binned` file.

* Open `l3mapgen GUI` (located at `Menu > SeaDAS-Toolbox > SeaDAS Processors > l3mapgen`)
* Select/specify the following:
* Select/specify the following:
  * `ifile` = `[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.rhos.nc`
  * `product` = `rhos` (if left blank it will map all the products)
  * `projection` = `platecarree` 
  * `resolution` = `1km` 
  * `interp` = `area` 
  * `num_cache` = `2000`
  * `ofile` = `[full_path_to_file]PACE_OCI.20250625T095156.L3m.DAY.rhos.nc`
* Click `Run`


> [!NOTE]
> * [See for notes for Step 2](#Step2)


Here's the filled out `l3mapgen` GUI:

<p align="center">
<img width="1131"  alt="Screenshot 2026-12-02 at 9 30 06 AM" src="https://github.com/user-attachments/assets/bdce6091-3e36-4e70-896b-af312a46d1d8" />

</p>

## Concluding Note: 
This cookbook entry uses the publicly distributed `SFREFL` `PACE-OCI` `level-2` file which contains the relevant rhos wavelength products for creating True Color imagery.  If this is not available, then a level-2 file can be generated with l2gen to produce these rhos products.  Other cookbook entries will investigate this approach.  Also note that this is a single level-2 scene.  Multiple level-2 scenes would be similar provided that they are in a single orbit, but multiply scenes spanning multiple orbits would be impacted by cloud movement between orbits.  Multi level-2 scenes will be investigated in other cookbook entries.









