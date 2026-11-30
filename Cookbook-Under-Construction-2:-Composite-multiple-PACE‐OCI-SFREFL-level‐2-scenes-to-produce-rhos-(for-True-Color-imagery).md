# UNDER CONSTRUCTION 

## Overview: 

**Goal:** Create a `level-3 binned` file and a `level-3 mapped` file of the `rhos` product (for the purposes of True Color imagery) from one or more input `PACE-OCI` `level-2` files.  This specific example uses 4 input `level-2` files which span two orbits.  Limited quality masking is used for full data retention.


**Input:** Four `PACE-OCI` `level-2` `SFREFL` files (True Color image of `rhos` products is shown in images).  These span two adjacent orbits, and within each orbit are two adjacent files.
<p align="center">

<img width="250"  alt="PACE_OCI_20260621T135122_L2_SFREFL_V3_1_RGB" src="https://github.com/user-attachments/assets/9086b76e-7227-4327-8a1d-21f928e703ae" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="250" alt="PACE_OCI_20260621T121304_L2_SFREFL_V3_1_RGB" src="https://github.com/user-attachments/assets/646fb47c-7206-484e-bb5a-2c43e7155501" />

<br>
<img width="250" alt="PACE_OCI_20260621T134622_L2_SFREFL_V3_1_RGB" src="https://github.com/user-attachments/assets/50eb880d-fe03-4226-9f01-cc8ccbb48cae" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="250"  alt="PACE_OCI_20260621T120804_L2_SFREFL_V3_1_RGB" src="https://github.com/user-attachments/assets/c81a2729-1f93-459b-83a9-0ffdf3b3d3e5" />


</p>


**Output:** A `level-3 binned` file and a `level-3 mapped` file.  The resultant `level-3 mapped` file will look like this (RGB image of the `rhos` product is shown in image):
 
<p align="center">
<img width="500"  alt="PACE_OCI_2026062120260621_L3m_DAY_rhos_NoMasking_1km_RGB" src="https://github.com/user-attachments/assets/11c22dfc-5348-4958-9d9d-a68877571439" />


</p>

**Challenges:** When creating True Color imagery which span multiple orbits, dynamic components (such as clouds moving between orbits) can present artifacts (as seen in the above image).  The approach in this cookbook entry is a standard aggregation, which makes no attempt at removing those artifacts.  Other cookbook examples which use binning schemes will address some alternative approaches.

* Cookbook alternate approaches:
  * link




> [!NOTE]
>* Direct links to input `level-2` files used in this cookbook (subject to change):
>    * https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20260621T120804.L2.SFREFL.V3_1.nc
>    * https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20260621T121304.L2.SFREFL.V3_1.nc
>    * https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20260621T134622.L2.SFREFL.V3_1.nc
>    * https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20260621T135122.L2.SFREFL.V3_1.nc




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

Contents of text-based file `l2files_SFREFL.txt`:

```
[full_path_to_file]PACE_OCI.20260621T120804.L2.SFREFL.V3_1.nc
[full_path_to_file]PACE_OCI.20260621T121304.L2.SFREFL.V3_1.nc
[full_path_to_file]PACE_OCI.20260621T134622.L2.SFREFL.V3_1.nc
[full_path_to_file]PACE_OCI.20260621T135122.L2.SFREFL.V3_1.nc
```

> [!CAUTION] 
> * You should in general always use the full path name to the file.  However, using just the file name without the path will work provided you run this at the command line from the same directory as the input files.  Most likely the GUI will fail to load if the full pathname is not included.



## Running from the command line:

<a name="Step1"></a>
### Step 1 (Command Line): 

Run the science processor `l2bin` (with limited quality masking).

Command:
```
l2bin par=l2bin_rhos_NoMasking.1km.par
```

Contents of text-based file `l2bin_rhos_NoMasking.1km.par`:
```
ifile=[full_path_to_file]l2files_SFREFL.txt
ofile=[full_path_to_file]PACE_OCI.2026062120260621.L3b.DAY.rhos_NoMasking.1km.nc
prodtype=regional
l3bprod=rhos
output_wavelengths=465,555,620
flaguse=NAVFAIL,ATMFAIL
resolution=1
area_weighting=2
rowgroup=4000
```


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
l3mapgen par=ll2bin_rhos_NoMasking.1km.par
```

Contents of text-based file `l2bin_rhos_NoMasking.1km.par`:
```
ifile=[full_path_to_file]PACE_OCI.2025062620250626.L3b.DAY.chl_full_masking.nc
ofile=PACE_OCI.2025062620250626.L3m.DAY.chl_full_masking.nc
product=chlor_a
projection=platecarree
resolution=1km
interp=area
num_cache=2000

ifile=[full_path_to_file]PACE_OCI.2026062120260621.L3b.DAY.rhos_NoMasking.1km.nc
ofile=[full_path_to_file]PACE_OCI.2026062120260621.L3m.DAY.rhos_NoMasking.1km.nc
projection=albersconic
resolution=1km
interp=area
num_cache=4000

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
  * `ifile` = `l2files_BGC.txt`
  * `l3bprod` = `chlor_a`
  * `resolution` = `1` 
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










