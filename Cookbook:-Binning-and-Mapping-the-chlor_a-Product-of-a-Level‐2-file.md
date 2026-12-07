# UNDER CONSTRUCTION 

## Overview: 


**Goal and Specifics:** Bin and map the `chlor_a` product of a `PACE-OCI` `level-2` file with a primary focus on flag masking.

  * Use a publicly distributed `PACE-OCI` `level-2` `BGC` file
  * Use only the `chlor_a` product.
  * Maintain near-native resolution (in this case 1km).
  * Use the science processors: `l2bin` and `l3mapgen`.
  * The output files are a `level-3 binned` file and a `level-3 mapped` file.
  * Three flagging scenarios (to help understand the range and effects of flagging):
    * Scenario 1: Apply limited flag masking (preserves the level-2 data).
    * Scenario 2: Apply default flag masking (at `level-3` science quality).
    * Scenario 3: Apply extensive flag masking.


 


**Input:** `PACE-OCI` `level-2` `BGC` file (image is of `chlor_a` product):  

<p align="center">
<img height="500" alt="PACE_OCI_20250625T095156_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/c2617ea0-cc2f-44a8-8d8d-2bf2802a37c8" />
</p>

> [!NOTE]
>* Input `level-2` file used in this cookbook entry (link could be subject to change):
>    * [PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc)



**Output: Scenario 1** - Limited flag masking:
 
For this scenario, the applied flag masking restriction is much less than that of the full science quality (default) masking retaining all the data present in the level-2 file.  The advantage is getting more retrievals to better retain much of the source level-2 data.  This scenario will mask out only `NAVFAIL` and `ATMFAIL`.  Of note is that for any standard `level-2` `BGC` file, flags such as `HILT`, `CLDICE` and `LAND` have already been masked out in the original creation of the `level-2` file, so their further inclusion would be superfluous.

The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):
 
<p align="center">
<img width="500" alt="PACE_OCI_20250625T095156_L3m_DAY_chlor_a_limitedFlags_chlor_a" src="https://github.com/user-attachments/assets/2a62bb66-832d-4b5e-b5c6-2f89d081c0b9" />
</p>



**Output: Scenario 2** - Default flag masking:  
This scenario applies full science quality (default) masking.  

The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):

<p align="center">
<img  height="500" alt="PACE_OCI_20250625T095156_L3m_DAY_chlor_a_defaultFlags_chlor_a" src="https://github.com/user-attachments/assets/76dda22b-efd7-4905-823e-2dc5c23d4576" />
</p>


For this particular scene, some key flags affecting the difference between `scenario 2` and `scenario 1` are:
  * The `HISATZEN` flag has significantly reduced the east-west extent of the scene.
  * The `COCCOLITH` flag has removed much of the data in the Black Sea.
  * The `NAVWARN` flag has removed all the tilt data (near the bottom of the scene), in this case much of the Red Sea.


**Output: Scenario 3** - Extensive flag masking:  

The inclusion of even more flags along with the default flags, (for example including `MODGLINT`, `ABSAER`, `TURBIDW`, `OPSHAL` along with all the default flags of `scenario 2`) would further mask out data.

The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):

<p align="center">
<img width="500"  alt="PACE_OCI_20250625T095156_L3m_DAY_chlor_a_moreFlags_chlor_a" src="https://github.com/user-attachments/assets/adc05bc7-ffb4-4bcc-8c9d-5545a1f1afa0" />
</p>


> [!TIP]
> A good way to get a handle on what flags are affecting a particular `level-2` file is to view the `level-2` file in the SeaDAS GUI.  
> * Open `Mask Manager` and toggle the individual flag mask layers to see all pixels affected by the selected flag.
> * Open `Pixel Info`, click `Flags`, and then hover your mouse over the scene to view all flags set for any particular pixel.   


## Workflow:

**Step 1:**
<p align="center">

<img width="583" alt="Screenshot 2026-12-04 at 10 14 02 AM" src="https://github.com/user-attachments/assets/b972ecbd-dcb0-4e95-b24a-71d9e054cba7" />


</p>

**Step 2:**
<p align="center">
<img width="670" alt="Screenshot 2026-12-04 at 10 14 09 AM" src="https://github.com/user-attachments/assets/46a6ab64-332d-4da4-aab1-ede5ca819c94" />


</p>











## Running from the command line:

<a name="Step1"></a>
### Step 1 (Command Line): 

Run the science processor `l2bin` (with desired flags set for masking) to create a `level-3 binned` file.  The two scenarios presented here differ only in the setting of the parameter `flaguse`.

Command:
```
l2bin par=l2bin.par
```

Contents of text-based file `l2bin.par` (only `flaguse` differs between all scenarios):

* **Scenario 1** - Limited Flag Masking:
```
ifile=[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc
ofile=[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a.nc
prodtype=regional
l3bprod=chlor_a
flaguse=NAVFAIL,ATMFAIL
resolution=1
area_weighting=2
rowgroup=2000
```


* **Scenario 2** - Default Flag Masking:
```
ifile=[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc
ofile=[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT
resolution=1
area_weighting=2
rowgroup=2000
```

* **Scenario 3** - Extensive Flag Masking:
```
ifile=[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc
ofile=[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT,MODGLINT,ABSAER,TURBIDW,OPSHAL
resolution=1
area_weighting=2
rowgroup=2000
```







> [!WARNING] 
> * For `ifile` and `ofile`, you should in general always specify the full path name to the file.  When running from the command line, you can use just the file name without including the path provided that you run this from within the same directory as the input file.  Running from the GUI will likely require the full pathname.


> [!NOTE]
> * If `l3bprod` is not specified then it will bin all the products found in the input `level-2` file(s)
> * If `flaguse` is not specified then the defaults will be used.  For clarity the `flaguse` is filled out here in all scenarios, but for Scenario 2 (default flags) the flaguse use field could be not included.
> * The parameter `area_weighting` is set to `2` (`pixel bounding box`) since the binning resolution is close to or higher than the native resolution of the input `level-2` file(s).  
> * The parameter `rowgroup` is increased here (instead of using the smaller default) to improve performance when run at high resolution for many files.


<a name="Step2"></a>
### Step 2 (Command Line): 

Run the science processor `l3mapgen` to create a `level-3 mapped` file.

Command:
```
l3mapgen par=l3mapgen.par
```

Contents of text-based file `l3mapgen.par` (Same for all three scenarios):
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
> * If `product` is not specified then it will map all the products found in the input `level-3 binned` file(s).  Note that there is inconsistency between the processors in that the name `product` is used in `l3mapgen`, whereas the same field is called `l3bprod` in `l2bin`.
> * The parameter `projection` has been set to `platecarree` because it is a simple and common projection.  There are better projections available to use, but map projections will be the focus of other cookbook entries.
> * The parameter `num_cache` is increased here (instead of using the smaller default setting) to improve performance when run for many files at high resolution.





## Running from the SeaDAS GUI:

### Step 1 (GUI): 

Run the science processor `l2bin` (same for all three scenarios except for specification of `flaguse`).

* Open `l2bin GUI` (located at `Menu > SeaDAS-Toolbox > SeaDAS Processors > l2bin`)
* Select/specify the following:
  * `ifile` = `[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc`
  * `prodtype` = `regional`
  * `l3bprod` = `chlor_a`
  * `resolution` = `1` 
  * `area_weighting` = `2`
  * `rowgroup` = `2000` 
  * `prodtype` = `regional` 
  * `ofile` = `[full_path_to_file]PACE_OCI.20250625T095156.L3b.DAY.chlor_a.nc`


* **Scenario 1** - Limited Flag Masking:
  * `flaguse` = `NAVFAIL,ATMFAIL`

* **Scenario 2** - Default Flag Masking (gets auto-filled by the SeaDAS GUI, but shown is here for reference):
  * `flaguse` = `ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT`


* **Scenario 3** - Extensive Flag Masking:
  * `flaguse` = `ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT,MODGLINT,ABSAER,TURBIDW,OPSHAL`


* Click `Run`




> [!NOTE]
> * For further notes on the parameters see [notes for Step 1](#Step1)

Here's the filled out `l2bin` GUI (for `Scenario 2` - see above for `flaguse` settings for the other scenarios):


<p align="center">
<img width="975"  alt="Screenshot 2026-12-07 at 10 45 49 AM" src="https://github.com/user-attachments/assets/5eff6c0d-3265-4220-a038-00fb29fd37f4" />


<img width="975"  alt="Screenshot 2026-12-07 at 10 30 37 AM" src="https://github.com/user-attachments/assets/80472c03-241d-47a7-b9df-7e45b86df792" />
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
> * For further notes on the parameters see [notes for Step 2](#Step2)


Here's the filled out `l3mapgen` GUI (same for a three scenarios):

<p align="center">
<img width="1131"  alt="Screenshot 2026-12-07 at 10 42 41 AM" src="https://github.com/user-attachments/assets/5bb9d5f8-6640-44b9-85e9-af086a159dcd" />

</p>

## Concluding Note: 
This cookbook entry uses the publicly distributed `SFREFL` `PACE-OCI` `level-2` file which contains the relevant rhos wavelength products for creating True Color imagery.  If this is not available, then a level-2 file can be generated with l2gen to produce these rhos products.  Other cookbook entries will investigate this approach.  Also note that this is a single level-2 scene.  Multiple level-2 scenes would be similar provided that they are in a single orbit, but multiply scenes spanning multiple orbits would be impacted by cloud movement between orbits.  Multi level-2 scenes will be investigated in other cookbook entries.









