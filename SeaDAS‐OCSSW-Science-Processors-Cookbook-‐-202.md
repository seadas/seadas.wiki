# !!Under Construction!!


## Overview: 
This cookbook entry illustrates how to create a `level-3 binned` file and a `level-3 mapped` file containing the `chlor_a` product of a scene which spans multiple source `level-2` files.  

The example presented here involves `level-2` source data from a single orbit on a single day.  This would also work for source `level-2` files spanning multiple orbits and multiple days, however image artifacts can be introduced caused by changing conditions over time, such as moving clouds, and mixing low resolution pixels with high resolution pixels.  Depending on the the number of days and the amount of data to be aggregated, refinements such as using a binning scheme, increasing the flags masked out, reducing the resolution, can possibly reduce image artifacts.  These issues can be addressed in other cookbook entries.

Two examples of `level-2 flag` mask selection are presented here to help illustrate the effects of flag masking.  Two examples of map projections are presented to help illustrate effects of map projection selection on large scenes.


**Goals and Specifics:** 
  * Binning Examples: 
    * Binning Example 1: Applies limited flag masking (retains the level-2 data).
    * Binning Example 2: Applies default flag masking (masks at `level-3` science quality).
  * Map Projection Examples: 
    * Map Projection 1: Albers Conic (an equal area projection)
    * Map Projection 2: Plate Carree (a common generic projection)
  * Science processors used: `l2bin` and `l3mapgen`.
  * Input files: Two publicly distributed `PACE-OCI` `level-2` `BGC` files (ideally of the same orbit).
  * Output files: A `level-3 binned` file and a `level-3 mapped` file.
  * Product: `chlor_a`.
  * Resolution: Maintains near-native resolution (in this case 1km).
  * Runtime Environment: Either from the SeaDAS GUI or from the command-line.




 


**Input:** Two `PACE-OCI` `level-2` `BGC` files from a single orbit (images are of `chlor_a` product):  

<p align="center">
<img height="400" alt="PACE_OCI_20261112T175524_L2_OC_BGC_V3_2_NRT_chlor_a" src="https://github.com/user-attachments/assets/a22e4cc7-9cd4-4b7d-be03-9697e2e902b0" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="400" alt="PACE_OCI_20261112T175024_L2_OC_BGC_V3_2_NRT_chlor_a" src="https://github.com/user-attachments/assets/cde79da9-5c08-4531-b651-5b8f960af872" />
</p>





> [!NOTE]
>* Input `level-2` files used in this cookbook entry (link could be subject to change):
>    * [PACE_OCI.20261112T175024.L2.OC_BGC.V3_2.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20261112T175024.L2.OC_BGC.V3_2.nc)
>    * [PACE_OCI.20261112T175524.L2.OC_BGC.V3_2.nc](https://obdaac-tea.earthdatacloud.nasa.gov/ob-cumulus-prod-public/PACE_OCI.20261112T175524.L2.OC_BGC.V3_2.nc)



**Output (Binning Example 1)** - Uses `Limited Flag Masking`:
 
In this example, only the following `level-2` flags are masked out: "`ATMFAIL, LAND, HILT, CLDICE, CHLFAIL, NAVFAIL`".  This limited amount masking retains the data present in the source `level-2` files. Of note is that for any standard `level-2` `BGC` file, the flags listed here will already have been masked out in the original creation of the `level-2` file, so their further inclusion, though redundant, is for reference and clarity in what is getting masked out.


The output is a `level-3 binned` file and a `level-3 mapped` file. The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):

* **Map Projection 1:** - `Albers Conic`; 

<p align="center">
<img  height="600" alt="PACE_OCI_2026111220261112_L3m_DAY_chlor_a_chlor_a" src="https://github.com/user-attachments/assets/e38cf814-ad30-4cc7-adec-415d540a6c84" />
</p>

* **Map Projection 2:** - `Plate Carree`: 
<p align="center">
<img width="600" alt="PACE_OCI_2026111220261112_L3m_DAY_chlor_a_platecarree_chlor_a" src="https://github.com/user-attachments/assets/1ce4e93c-297c-4f2d-bdf9-ca28652cecd1" />
</p>


**Output (Binning Example 2)** - Uses `Default Flag Masking`:  

* **Binning Example 2** - Uses `Default Flag Masking`:  

In this example, full science quality (default) masking is applied which masks out the following level-2 flags:  "`ATMFAIL, LAND, HILT, HISATZEN, STRAYLIGHT, CLDICE, COCCOLITH, LOWLW, CHLWARN, CHLFAIL, NAVWARN, MAXAERITER, HISOLZEN, NAVFAIL, FILTER, HIGLINT`".  

The output is a `level-3 binned` file and a `level-3 mapped` file.  The resultant `level-3 mapped` file will look like this (image is of `chlor_a` product):

  * **Map Projection 1:** - `Albers Conic`: 

<p align="center">
<img height="600" alt="PACE_OCI_2026111220261112_L3m_DAY_chlor_a_chlor_a" src="https://github.com/user-attachments/assets/deaf0c88-3ac9-4b3f-b405-cee8ae1afb58" />
</p>


* **Map Projection 2:** - `Plate Carree`:
<p align="center">
<img width="500"  alt="PACE_OCI_2026111220261112_L3m_DAY_chlor_a_platecarree_chlor_a" src="https://github.com/user-attachments/assets/d63fe9d5-a636-4f43-9a5c-8e337f10b941" />
</p>

For this particular scene, some key flags causing data to be masked out in `Example 2: Default Flag Masking)` are:
  * The `HISATZEN` flag has greatly reduced the east-west extent of the scene.
  * The `COCCOLITH` flag has removed much of the data in the Argentine Sea.
  * The `STRAYLIGHT` flag has removed data around the cloud edges.



> [!TIP]
> A good way to get a handle on what flags are affecting a particular `level-2` file is to view the `level-2` file in the SeaDAS GUI and use its tools such as the `Mask Manager` or `Pixel Info.  
> * To display masks as a layer over the scene image:  Open `Mask Manager` and toggle the individual flag mask layers to see all pixels affected by the selected flag.
> * To see a per pixel listing of flags: Open `Pixel Info`, click `Flags`, and then hover your mouse over the scene to view all flags set for the hovered pixel.   


## Workflow:

**Step 1:**
<p align="center">


<img width="819" alt="Screenshot 2026-12-14 at 1 23 25 PM" src="https://github.com/user-attachments/assets/8ba5bb6a-895b-4f90-adb1-37ee2b59f2c6" />


</p>

**Step 2:**
<p align="center">


<img width="702" alt="Screenshot 2026-12-14 at 1 23 36 PM" src="https://github.com/user-attachments/assets/1284961e-74f0-4c12-817a-d4183a6038e8" />

</p>


<hr>


### Step 0:

Create a text-based file (give it a name, for example `l2files.txt`) containing all input `level-2` file names.  This text file will serve as your input file to the processor `l2bin`.

Contents of text file `l2files.txt`:

```
[full_path_to_file]PACE_OCI.20261112T175024.L2.OC_BGC.V3_2.nc
[full_path_to_file]PACE_OCI.20261112T175524.L2.OC_BGC.V3_2.nc
```

> [!NOTE] 
> * The files contained in the text file do not have to physically reside in the same directory, just make sure each file has the full path included.
> * The text file does not need to reside in the same directory as the file listed within it, but the text file will serve as the input file and the default run location and default log messages location will be the directory of the text file.
> * If you are using only a single source `level-2` file, you can either have it as the only file listed in the text file, or you can instead directly use the single source `level-2` file itself as input to `l2bin`.

> [!CAUTION] 
> * You should in general always use the full path name to the file.  However, using just the file name without the path will work provided you run this at the command line from within the same directory as the input files.  Most likely the GUI will fail to load if the full pathname is not included.






## Running from the command line:

<a name="Step1"></a>
### Step 1 (Command Line): 

Run the science processor `l2bin` to create a `level-3 binned` file.  The two examples presented here differ only in the setting of the parameter `flaguse`.

Command:
```
l2bin par=l2bin.par
```

Contents of text-based file `l2bin.par`:

* **Binning Example 1** - `Limited Flag Masking`:
```
ifile=[full_path_to_file]l2files.txt
ofile=[full_path_to_file]PACE_OCI.2026111220261112.L3b.DAY.chlor_a.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,CLDICE,CHLFAIL,NAVFAIL
resolution=1
area_weighting=2
rowgroup=2000
```


* **Binning Example 2** - `Default Flag Masking`:
```
ifile=[full_path_to_file]l2files.txt
ofile=[full_path_to_file]PACE_OCI.2026111220261112.L3b.DAY.chlor_a.nc
prodtype=regional
l3bprod=chlor_a
flaguse=ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT
resolution=1
area_weighting=2
rowgroup=2000
```






<a name="Step1Notes"></a>

> [!WARNING] 
> * For `ifile` and `ofile`, you should in general always specify the full path name to the file.  When running from the command line, you can use just the file name without including the path provided that you run this from within the same directory as the input file.  Running from the GUI will likely require the full pathname.


> [!NOTE]
> * If `l3bprod` is not specified then it will bin all the products found in the input `level-2` file(s)
> * If `flaguse` is not specified then the defaults will be used.  For clarity `flaguse` is filled out here in both examples, but for `Binning Example 2 - Default Flag Masking` the flaguse use field could optionally be not included with the same results.
> * The parameter `area_weighting` is set to `2` (`pixel bounding box`) since the binning resolution is close to or higher than the native resolution of the input `level-2` file(s).  
> * The parameter `rowgroup` is increased here (instead of using the smaller default) to improve performance when run at high resolution for many files.


<hr>
<a name="Step2"></a>

### Step 2 (Command Line): 

Run the science processor `l3mapgen` to create a `level-3 mapped` file.  The two examples presented here differ only in the setting of the parameter `projection`.

Command:
```
l3mapgen par=l3mapgen.par
```

Contents of text-based file `l3mapgen.par`:

* **Mapping Example 1** - `Albers Conic`:
```
ifile=[full_path_to_file]PACE_OCI.2026111220261112.L3b.DAY.chlor_a.nc
ofile=[full_path_to_file]PACE_OCI.2026111220261112.L3m.DAY.chlor_a.nc
product=chlor_a
projection=albersconic
resolution=1km
interp=area
num_cache=2000
```

* **Mapping Example 2** - `Plate Carree`:
```
ifile=[full_path_to_file]PACE_OCI.2026111220261112.L3b.DAY.chlor_a.nc
ofile=[full_path_to_file]PACE_OCI.2026111220261112.L3m.DAY.chlor_a.nc
product=chlor_a
projection=platecarree
resolution=1km
interp=area
num_cache=2000
```

<a name="Step2Notes"></a>

> [!NOTE]
> * If the parameter `product` is not specified then it will map all the products found in the input `level-3 binned` file.  
> * Note that there is inconsistency among the processors regarding the naming of the product parameter: 
>   * `l2gen`: names it `l2prod`
>   * `l2bin`: names it `l3bprod`
>   * `l3bin`: names it `prod`
>   * `l3mapgen`: names it `product`
> * In example 1, the parameter `projection` has been set to `albersconic` with its dependent parameters not being specified.  In this case: `central_meridian`, `lon_0`, `lat_0`, lat_1`, lat_2` are not specified (or left blank in the GUI).  When these projection parameters are not specified, then a default value is determined dynamically based on the bounds of the scene.  Other cookbook entries will look more closely at the specifics of setting projection parameters.
> * The parameter `num_cache` is increased here (instead of using the smaller default setting) to improve performance when run for multiple files at high resolution.





## Running from the SeaDAS GUI:

### Step 1 (GUI): 

Run the science processor `l2bin` to create a `level-3 binned` file.  The two examples presented here differ only in the setting of the parameter `flaguse`.

* Open `l2bin GUI` (located at `Menu > SeaDAS-Toolbox > SeaDAS Processors > l2bin`)
* Specify the following:
  * `ifile` = `[full_path_to_file]l2files.txt`
  * `prodtype` = `regional`
  * `l3bprod` = `chlor_a`
  * `resolution` = `1` 
  * `area_weighting` = `2`
  * `rowgroup` = `2000` 
  * `prodtype` = `regional` 
  * `ofile` = `[full_path_to_file]PACE_OCI.2026111220261112.L3b.DAY.chlor_a.nc`


* **Binning Example 1** - `Limited Flag Masking`:
  * `flaguse` = `ATMFAIL,LAND,HILT,CLDICE,CHLFAIL,NAVFAIL`

* **Binning Example 2** - `Default Flag Masking`: <br>
  * `flaguse` = `ATMFAIL,LAND,HILT,HISATZEN,STRAYLIGHT,CLDICE,COCCOLITH,LOWLW,CHLWARN,CHLFAIL,NAVWARN,MAXAERITER,HISOLZEN,NAVFAIL,FILTER,HIGLINT`



* Click `Run`




> [!NOTE]
> Parameter `flaguse` gets auto-filled by the SeaDAS GUI (dependent on selection of `ifile` and `suite`), but shown is here for reference. 
> * For further notes on the parameters see [notes for Step 1](#Step1Notes)

Here's the filled out `l2bin` GUI (for `Binning Example 1`):


<p align="center">
<img width="975" alt="Screenshot 2026-12-14 at 1 12 23 PM" src="https://github.com/user-attachments/assets/25aecd74-f461-4c4c-a3e8-e4ec4db64bd9" />
</p>







<hr>

### Step 2 (GUI): 

Run the science processor `l3mapgen` to create a `level-3 mapped` file.  The two examples presented here differ only in the setting of the parameter `projection`.

* Open `l3mapgen GUI` (located at `Menu > SeaDAS-Toolbox > SeaDAS Processors > l3mapgen`)
* Specify the following:
  * `ifile` = `[full_path_to_file]PACE_OCI.2026111220261112.L3b.DAY.chlor_a.nc`
  * `product` = `chlor_a` (if left blank it will map all the products)
  * `resolution` = `1km` 
  * `interp` = `area` 
  * `num_cache` = `2000`
  * `ofile` = `[full_path_to_file]PACE_OCI.2026111220261112.L3m.DAY.chlor_a.nc`


* **Mapping Example 1** - `Albers Conic`:
  * `projection` = `albersconic` 

* **Mapping Example 2** - `Plate Carree`:
  * `projection` = `platecaree` 

* Click `Run`




> [!NOTE]
> * For further notes on the parameters see [notes for Step 2](#Step2Notes)

Here's the filled out `l3mapgen` GUI (for `Binning Example 1`):

<p align="center">

<img width="1131" alt="Screenshot 2026-12-14 at 1 13 07 PM" src="https://github.com/user-attachments/assets/089ce06b-d37f-424b-bf00-d371cec6e49a" />

</p>


## Concluding Notes and Comments: 
* This cookbook entry deals with binning and mapping the `chlor_a` product as the **only** product.  If instead, multiple products are binned together, then data retrieval may be lessened due to the nature of the binning algorithm, which enforces that for each pixel being binned, there must be valid data across all the bands being binned.  For example the `level-2` `BGC` file also contains the product `pic`, and for this sample scene there are indeed some pixels where `pic` has `NaN` value (no data) and `chlor_a` has valid data.  So, in this example, if binning `chlor_a` together with `pic`, then the number of pixels binned would be less than if `chlor_a` were binned on its own.  Likewise, for this reason, you should avoid using the `PRODFAIL` flag in `flaguse`.  The `PRODFAIL` flag indicates that one or more of the products contained in the `level-2` file has `NaN` data for the pixel.

* Many other ocean color products such as `Rrs` could be binned and mapped similar to this example.

* The focus of this cookbook entry is flag selection.  Other topics such as using multiple scenes, different products, etc. will be addressed in other cookbook entries.








