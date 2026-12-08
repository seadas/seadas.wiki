# !!Under Construction!!


## Overview: 

This cookbook entry illustrates how to bin and map the `chlor_a` product of multiple `PACE-OCI` `level-2` files.

 with a primary focus on flag mask selection.


Composite multiple PACE‐OCI level‐2 scenes to produce chlor_a imagery


**Goal:** Create a `level-3 binned` file and a `level-3 mapped` file of the `chlor_a` product from one or more input `PACE-OCI` `level-2` files.  The primary example uses full science quality masking, but with comments on how to do alternative limited quality masking for full data retention.



This cookbook entry illustrates how to bin and map the `chlor_a` product of a `PACE-OCI` `level-2` file with a primary focus on flag mask selection.

**Goal and Specifics:** 
  * Uses the science processors: `l2bin` and `l3mapgen`.
  * Three flag masking scenarios (to help understand the range and effects of flag masking):
    * Scenario 1: Applies limited flag masking (preserves the level-2 data).
    * Scenario 2: Applies default flag masking (at `level-3` science quality).
    * Scenario 3: Applies extensive flag masking.
  * Uses publicly distributed `PACE-OCI` `level-2` `BGC` file
  * Uses only the `chlor_a` product.
  * Maintains near-native resolution (in this case 1km).
  * The output files: a `level-3 binned` file and a `level-3 mapped` file.
  * User can run from either the SeaDAS GUI or from the command-line.








Composite multiple PACE‐OCI level‐2 scenes to produce chlor_a imagery


## Overview: 

**Goal:** Create a `level-3 binned` file and a `level-3 mapped` file of the `chlor_a` product from one or more input `PACE-OCI` `level-2` files.  The primary example uses full science quality masking, but with comments on how to do alternative limited quality masking for full data retention.


**Input:** Two `PACE-OCI` `level-2` `OC_BGC` files (`chlor_a` product is shown in images).
<p align="center">
<img width="256" height="324" alt="image" src="https://github.com/user-attachments/assets/8be56414-8738-4ba3-a506-5b31a827a2a9" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="256" height="325" alt="image" src="https://github.com/user-attachments/assets/50854166-52bf-41d1-9ff0-c62dc2b12bc3" />
</p>


**Output:** A `level-3 binned` file and a `level-3 mapped` file.  The resultant `level-3 mapped` file will look like this (`chlor_a` product is shown in image):
 
<p align="center">
<img width="750" alt="image" src="https://github.com/user-attachments/assets/ecde9308-6bb9-4206-9179-0c8717578447" />

</p>



**Alternative:** It can be observed in the above output, that a lot of data of the Black Sea (that was originally in the `level-2` files, has been masked out in the output `level-3 binned` file, and consequently the `level-3 mapped` image.  This is due to applying full science quality masking.  Relaxing the masks used can better retain the original data if that is desired.  To retain all the `level-2` data without doing any quality masking, in [Step 1](#Step1), set the `l2bin` parameter `flaguse=NAVFAIL`.  The resultant `level-3 mapped` file would then look like this (`chlor_a` product is shown in image):

 
<p align="center">

<img width="750" alt="PACE_OCI_2025062620250626_L3m_DAY_BGC_limited_masking_chlor_a" src="https://github.com/user-attachments/assets/1500d80b-d73b-4120-939a-8b28b34c36a7" />
</p>

> [!NOTE]
>* Direct links to input `level-2` files used in this cookbook (subject to change):
>    * https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250626T084848.L2.OC_BGC.V3_2.nc
>    * https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20250626T102709.L2.OC_BGC.V3_2.nc




## Workflow:

**Step 1:**
<p align="center">
<img width="597" height="165" alt="Screenshot 2026-11-06 at 11 28 10 AM" src="https://github.com/user-attachments/assets/10ef2f87-144c-40e3-ba68-561a11ffc8bd" />
</p>

**Step 2:**
<p align="center">
<img width="675" height="80" alt="Screenshot 2026-11-06 at 11 28 01 AM" src="https://github.com/user-attachments/assets/58fe110f-3227-4495-9213-9a188c2fe3de" />
</p>





### Step 0:

Create a text-based file containing all input `level-2` file names.

Contents of text-based file `l2files_BGC.txt`:

```
[full_path_to_file]PACE_OCI.20250626T084848.L2.OC_BGC.V3_2.nc
[full_path_to_file]PACE_OCI.20250626T102709.L2.OC_BGC.V3_2.nc
```

> [!CAUTION] 
> * You should in general always use the full path name to the file.  However, using just the file name without the path will work provided you run this at the command line from the same directory as the input files.  Most likely the GUI will fail to load if the full pathname is not included.



## Running from the command line:

<a name="Step1"></a>
### Step 1 (Command Line): 

Run the science processor `l2bin` (with full quality masking).

Command:
```
l2bin par=l2bin_chl_full_masking.par
```

Contents of text-based file `l2bin_chl_full_masking.par`:
```
ifile=l2files_BGC.txt	
ofile=PACE_OCI.2025062620250626.L3b.DAY.chl_full_masking.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT
resolution=1
area_weighting=2
rowgroup=2000
```


> [!NOTE]
> * If `l3bprod` is not specified then it will bin all the products found in the input `level-2` file(s)
> * If `flaguse` is not specified then the defaults will be used.  The `flaguse` entry shown in this example is the defaults, but its inclusion is optional.
> * The parameter `area_weighting` is set to `2` (`pixel bounding box`) since the binning resolution is close to or higher than the native resolution of the input `level-2` file(s).  
> * The parameter `rowgroup` is increased here (instead of using the smaller default) to improve performance when run at high resolution for many files.


<a name="Step2"></a>
### Step 2 (Command Line): 

Run the science processor `l3mapgen` to create a `level-3 mapped` image of the `level-3 binned` file.

Command:
```
l3mapgen par=l3mapgen_chl_full_masking.par
```

Contents of text-based file `l3mapgen_chl_full_masking.par`:
```
ifile=PACE_OCI.2025062620250626.L3b.DAY.chl_full_masking.nc
ofile=PACE_OCI.2025062620250626.L3m.DAY.chl_full_masking.nc
product=chlor_a
projection=platecarree
resolution=1km
interp=area
num_cache=2000
```

> [!NOTE]
> * If `product` is not specified then it will map all the products found in the input `level-3 binned` file(s)
> * The parameter `num_cache` is increased here (instead of using the smaller default) to improve performance when run for many files at high resolution.

> [!TIP]
> * The `platecarree` projection (the most common and simple projection) is being used here as the purpose of this tutorial is more on the binning.  There are many better projections such as `projection=albersconic` or specific to this scene `projection=+proj=laea +lon_0=40.0 +lat_0=40.0`.



## Running from the SeaDAS GUI:

### Step 1 (GUI): 

Run the science processor `l2bin` (with full quality masking).

* Open `l2bin GUI` (located at `Menu > SeaDAS-Toolbox > SeaDAS Processors > l2bin`)
* Select/specify the following:
  * `ifile` = `l2files_BGC.txt`
  * `l3bprod` = `chlor_a`
  * `resolution` = `1` 
  * `area_weighting` = `2` 
  * `rowgroup` = `2000` 
  * `ofile` = `PACE_OCI.2025062620250626.L3b.DAY.chl_full_masking.nc`
* The following gets auto-filled when 'ifile` or `suite` is selected:
  * `flaguse` = `ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT`
  * `prodtype` = `regional` 
* Click `Run`


> [!NOTE]
> * [See notes for Step 1](#Step1)

Here's the filled out `l2bin` GUI:

<p align="center">
<img alt="Screenshot 2026-11-06 at 11 58 57 AM" src="https://github.com/user-attachments/assets/29a1116c-988b-4ea0-b8d4-1119d0469f2e" />
</p>








### Step 2 (GUI): 

Run the science processor `l3mapgen` to create a `level-3 mapped` image of the `level-3 binned` file.

* Open `l3mapgen GUI` (located at `Menu > SeaDAS-Toolbox > SeaDAS Processors > l3mapgen`)
* Select/specify the following:
* Select/specify the following:
  * `ifile` = `PACE_OCI.2025062620250626.L3b.DAY.chl_full_masking.nc`
  * `product` = `chlor_a` (if left blank it will map all the products)
  * `projection` = `platecarree` 
  * `resolution` = `1km` 
  * `interp` = `area`
  * `num_cache` = `2000`
  * `ofile` = `PACE_OCI.2025062620250626.L3m.DAY.chl_full_masking.nc`
* Click `Run`

> [!NOTE]
> * [See for notes for Step 2](#Step2)


Here's the filled out `l3mapgen` GUI:

<p align="center">
<img alt="l3mapgen_full_masking" src="https://github.com/user-attachments/assets/44a48d9f-f8e3-44a0-9516-5d0be8a46e40" />
</p>

## Concluding Note: 
This cookbook entry focuses on producing an aggregated mean of the `chlor_a` product.  The approach to binning and mapping would be similar for many other products, though the selection of which flags to mask (what value of `flaguse` to use for `l2bin`) is product dependent.    Besides producing an aggregated mean, there are also other approaches to binning not addressed here, such as using a binning scheme (with no data aggregation) based on a max or min value of a particular product.










