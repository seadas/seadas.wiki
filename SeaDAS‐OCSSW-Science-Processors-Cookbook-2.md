# !!Under Construction!!


## Overview: 


This cookbook entry illustrates how to composite (using binning and mapping) the `chlor_a` product from multiple source `PACE-OCI` `level-2` files to produce a single `level-3 binned` file and a single `level-3 mapped` file.  The primary focus is on flag mask selection.  This is similar to the cookbook entry on processing the `chlor_a` product of a single `level-2`, but is tailored specific to using multiple files.

**Goal and Specifics:** 
  * Uses the science processors: `l2bin` and `l3mapgen`.
  * Three flag masking scenarios (to help understand the range and effects of flag masking):
    * Scenario 1: Applies limited flag masking (preserves the level-2 data).
    * Scenario 2: Applies default flag masking (at `level-3` science quality).
    * Scenario 3: Applies extensive flag masking.
  * Uses two publicly distributed `PACE-OCI` `level-2` `BGC` files
  * Uses only the `chlor_a` product.
  * Maintains near-native resolution (in this case 1km).
  * The output files: a `level-3 binned` file and a `level-3 mapped` file.
  * User can run from either the SeaDAS GUI or from the command-line.




 


**Input:** Four `PACE-OCI` `level-2` `BGC` files spanning 2 days (images are of `chlor_a` product):  

<p align="center">
<img height="300" alt="PACE_OCI_20250626T102709_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/a953a6cb-629e-4596-a563-5bd57f27369f" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250627T110222_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/31c7e204-c3a2-4b66-ae69-06b6a88b2978" />
<br>
<img height="300" alt="PACE_OCI_20250627T092901_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/e20f659b-fb0a-470d-b37d-d4c346bbabf5" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250627T092401_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/d29c4248-b10e-45c3-9b80-a0310d7d37c1" />

</p>



<p align="center">

<img height="300" alt="PACE_OCI_20250626T102709_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/a953a6cb-629e-4596-a563-5bd57f27369f" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250627T110222_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/31c7e204-c3a2-4b66-ae69-06b6a88b2978" />
<br>
<img height="300" alt="PACE_OCI_20250627T092901_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/e20f659b-fb0a-470d-b37d-d4c346bbabf5" />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250627T092401_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/d29c4248-b10e-45c3-9b80-a0310d7d37c1" />

<br>




<img height="300" alt="PACE_OCI_20250625T130838_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/801db50f-6632-491b-8a16-d8851f0ac41c" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250625T113017_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/d5f052b3-a528-423e-a701-cb08fabb681c" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250625T095156_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/9e3e48a4-2418-40c4-9dd4-77397615eba9" />

<br>


<img height="300" alt="PACE_OCI_20250626T120530_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/ac25a032-b22e-4c1d-b1ed-740ad152c762" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250626T102709_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/a953a6cb-629e-4596-a563-5bd57f27369f" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250626T084848_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/31d1ba15-9f4c-4a5f-87ce-8ce7a1e6031b" />




<br>

<img height="300" alt="PACE_OCI_20250627T124042_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/170f375b-c80b-4a7e-a00a-c49fd89a7151" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250627T110222_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/31c7e204-c3a2-4b66-ae69-06b6a88b2978" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="300" alt="PACE_OCI_20250627T092901_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/e20f659b-fb0a-470d-b37d-d4c346bbabf5" />

<br>



<img height="300" alt="PACE_OCI_20250627T092401_L2_OC_BGC_V3_2_chlor_a" src="https://github.com/user-attachments/assets/d29c4248-b10e-45c3-9b80-a0310d7d37c1" />
</p>





> [!NOTE]
>* Input `level-2` files used in this cookbook entry (link could be subject to change):
>    * [PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc)
>    * [PACE_OCI.20250625T113017.L2.OC_BGC.V3_2.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250625T113017.L2.OC_BGC.V3_2.nc)
>    * [PACE_OCI.20250626T084848.L2.OC_BGC.V3_2.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250626T084848.L2.OC_BGC.V3_2.nc)
>    * [PACE_OCI.20250626T102709.L2.OC_BGC.V3_2.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250626T102709.L2.OC_BGC.V3_2.nc)




**Scenario 1** - `Limited` flag masking:
 
For this scenario, the applied flag masking restriction is much less than that of the full science quality (default) masking retaining all the data present in the level-2 file.  The advantage is getting more retrievals to better retain much of the source level-2 data.  This scenario will mask out only `ATMFAIL`, `LAND`, `HILT`, `CLDICE`, `CHLFAIL`, and `NAVFAIL`.  

Of note is that for any standard `level-2` `BGC` file, the flags listed here in `Scenario 1` will already have been masked out in the original creation of the `level-2` file, so their further inclusion, though redundant, is for reference and clarity in what is getting masked out.

The output is a `level-3 binned` file and a `level-3 mapped` file. The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):
 
<p align="center">
<img width="1000" alt="PACE_OCI_20250625T095156_L3m_DAY_chlor_a_chlor_a" src="https://github.com/user-attachments/assets/9fefd97e-9499-4c62-9b7a-d87abd9b3249" />
</p>



**Scenario 2** - `Default` flag masking:  
This scenario applies full science quality (default) masking.  

The output is a `level-3 binned` file and a `level-3 mapped` file.  The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):

<p align="center">
<img  height="500" alt="PACE_OCI_20250625T095156_L3m_DAY_chlor_a_defaultFlags_chlor_a" src="https://github.com/user-attachments/assets/76dda22b-efd7-4905-823e-2dc5c23d4576" />
</p>


For this particular scene, some key flags affecting the difference between `Scenario 2` and `Scenario 1` are:
  * The `HISATZEN` flag has significantly reduced the east-west extent of the scene.
  * The `COCCOLITH` flag has removed much of the data in the Black Sea.
  * The `NAVWARN` flag has removed all the tilt data (near the bottom of the scene), in this case much of the Red Sea.


**Scenario 3** - `Extensive` flag masking:  

The inclusion of even more flags along with the default flags, (for example including `MODGLINT`, `ABSAER`, `TURBIDW`, `OPSHAL` along with all the default flags of `Scenario 2`) would further mask out data.

The output is a `level-3 binned` file and a `level-3 mapped` file.  The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):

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





### Step 0:

Create a text-based file containing all input `level-2` file names.

Contents of text-based file `l2files_BGC.txt`:

```
[full_path_to_file]PACE_OCI.20250625T095156.L2.OC_BGC.V3_2.nc
[full_path_to_file]PACE_OCI.20250625T113017.L2.OC_BGC.V3_2.nc
[full_path_to_file]PACE_OCI.20250626T084848.L2.OC_BGC.V3_2.nc
[full_path_to_file]PACE_OCI.20250626T102709.L2.OC_BGC.V3_2.nc
```

> [!CAUTION] 
> * You should in general always use the full path name to the file.  However, using just the file name without the path will work provided you run this at the command line from the same directory as the input files.  Most likely the GUI will fail to load if the full pathname is not included.






## Running from the command line:

<a name="Step1"></a>
### Step 1 (Command Line): 

Run the science processor `l2bin` (with desired flags set for masking) to create a `level-3 binned` file.  The three scenarios presented here differ only in the setting of the parameter `flaguse`.

Command:
```
l2bin par=l2bin.par
```

Contents of text-based file `l2bin.par` (only `flaguse` differs between all scenarios):

* **Scenario 1** - Limited Flag Masking:
```
ifile=[full_path_to_file]l2files_BGC.txt
ofile=[full_path_to_file]PACE_OCI.2025062520250626.L3b.DAY.chlor_a.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,CLDICE,CHLFAIL,NAVFAIL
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
ifile=[full_path_to_file]PACE_OCI.2025062520250626.L3b.DAY.chlor_a.nc
ofile=[full_path_to_file]PACE_OCI.2025062520250626.L3m.DAY.chlor_a.nc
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
  * `flaguse` = `ATMFAIL,LAND,HILT,CLDICE,CHLFAIL,NAVFAIL`

* **Scenario 2** - Default Flag Masking (gets auto-filled by the SeaDAS GUI, but shown is here for reference):
  * `flaguse` = `ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT`


* **Scenario 3** - Extensive Flag Masking:
  * `flaguse` = `ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT,MODGLINT,ABSAER,TURBIDW,OPSHAL`


* Click `Run`




> [!NOTE]
> * For further notes on the parameters see [notes for Step 1](#Step1)

Here's the filled out `l2bin` GUI (for `Scenario 1` - see above for `flaguse` settings for the other scenarios):


<p align="center">
<img width="975"  alt="Screenshot 2026-12-08 at 10 37 36 AM" src="https://github.com/user-attachments/assets/037ff064-f9e2-407a-a771-78f14aafd067" />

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


Here's the filled out `l3mapgen` GUI (this is the same for all three scenarios):

<p align="center">
<img width="1131"  alt="Screenshot 2026-12-07 at 10 42 41 AM" src="https://github.com/user-attachments/assets/5bb9d5f8-6640-44b9-85e9-af086a159dcd" />

</p>


## Concluding Notes and Comments: 
* This cookbook entry deals with binning and mapping the `chlor_a` product as the **only** product.  If instead, multiple products are binned together, then data retrieval may be lessened due to the nature of the binning algorithm, which enforces that for each pixel being binned, there must be valid data across all the bands being binned.  For example the `level-2` `BGC` file also contains the product `pic`, and for this sample scene there are indeed some pixels where `pic` has NaN (no data) and `chlor_a` has valid data.  So, in this example, if binning `chlor_a` together with `pic`, then the number of pixels binned would be less than if `chlor_a` were binned on its own. For this reason, you should avoid using the `PRODFAIL` flag in `flaguse`.  The `PRODFAIL` flag indicates that one of the products contained in the `level-2` file has NaN data.

* Many other ocean color products such as `Rrs` could be binned and mapped similar to this example.

* The focus of this cookbook entry is flag selection.  Other topics such as using multiple scenes, different products, etc. will be addressed in other cookbook entries.








