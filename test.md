

This SeaDAS <img width="16" height="16" alt=" " src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> tutorial demonstrates how to create and save your own custom user region which will be selectable in the '**User Regions**' selector of the **Earthdata Cloud Browser GUI**.  


* This tutorial is based on `SeaDAS 11.0.0`




***

## Specific Objectives of this Demo: 

* In the **Earthdata Cloud Browser GUI** create a user custom region '**Arctic Circle: Iceland-Norway**' which will be available as a selectable region entry in the '**User Regions**' selector. 

* The specific bounds for this '**Arctic Circle: Iceland-Norway**' region are: 

    * North = 70.0°N
    * South = 60.0°N
    * West = 25.0°W
    * East = 10.0°E



<p align="center">
  <img width="488" height="175" src="https://github.com/user-attachments/assets/39e86b5d-dae8-43b1-b258-2eb04736cab7" />
</p>


$${\color{black}Arctic \space Circle: \space Iceland-Norway}$$

&nbsp;

<p align="center">
<img width="824" height="345" alt="Earthdata_Cloud_0" src="https://github.com/user-attachments/assets/b29d580c-fc72-44b9-a9a4-b9b5452b4020" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector}$$

&nbsp;



> [!NOTE]
> When a region is selected with the '**User Regions**' or '**Preset Regions**' selector, it will auto-populate the '**North**', '**South**', '**West**' and '**East**' fields with the region's bounding box criteria.







***

## Demo Start: 



### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 1. Open the Earthdata Cloud Data Browser
1. Select '****Menu > Earthdata-Cloud > OB_CLOUD Data Browser****'.

2. If the selector '****User Regions****' does not appear in the **Earthdata Cloud GUI**, go to **Step 2** otherwise skip ahead to **Step 3**.



 
&nbsp;

<p align="center">
<img width="824" height="326" alt="Earthdata_Cloud_1" src="https://github.com/user-attachments/assets/e98a992f-354f-44e2-83e8-eb71408c0e7b" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector \space not \space included}$$

&nbsp;





### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 2. Add the User Regions Selector
1. To add the selector '****User Regions****' to the GUI, go to the **Earthdata Cloud Preferences GUI**.


    * (For **Mac, Linux**): Select '**Menu > SeaDAS > Settings > Seadas-Toolbox >Earthdata-Cloud**'.
    * (For **Windows**): Select '**Menu > Tools > Options > Seadas-Toolbox > Earthdata-Cloud**'.


2. Check the box '**Include 'User Regions' selector**'.
3. Click '**OK**'





&nbsp;

<p align="center">
<img width="515" height="468" alt="Earthdata_Cloud_Pref" src="https://github.com/user-attachments/assets/6205ba12-3ade-4b36-9660-340b08634979" />
</p>

$${\color{black}Earthdata \space Cloud \space Preferences \space GUI: \space include \space 'User \space Regions' \space selector}$$

&nbsp;


> [!NOTE]
> Preferences are applied when the Earthdata Cloud Data Browser GUI is opened.  So if your Earthdata Cloud Data Browser GUI is already opened, you will need to close it and reopen it in order for the 'User Regions' selector to appear.


&nbsp;







### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 3. Add the New Region to the 'User Regions' Selector
1. There is no GUI editor for adding and removing entries for the '**User Regions**' selector.  But this can be done manually by editing  the following file: '****~/.seadas/auxdata/regions/user_regions.txt****'. 

2. Add the following line to the file:
``Arctic Circle: Iceland-Norway = 70.0°N, 60.0°N, 25.0°W, 10.0°E``

    * The formatting is: `Name = North, South, West,  East` 
    * The coordinates can be space and/or comma delimited.


3. Save the file.  

&nbsp;

> [!WARNING]
> Make sure that your editor doesn't add any extra formatting to the file.  The file '****~/.seadas/auxdata/regions/user_regions.txt****' needs to remain a **plain text** file.

&nbsp;


### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 4. Close and Reopen the Earthdata Cloud Data Browser
1. To re-initialize the 'User Regions' selector you will need to close and reopen the **Earthdata Cloud Browser GUI**.


&nbsp;

<p align="center">
<img width="824" height="345" alt="Earthdata_Cloud_0" src="https://github.com/user-attachments/assets/b29d580c-fc72-44b9-a9a4-b9b5452b4020" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector \space not \space included}$$

&nbsp;



> [!TIP]
> After adding your region, verify it by selecting it in the GUI to see whether the fields '**North**', '**South**', '**West**' and '**East**' are correctly populated.  Be aware that these fields get converted to a signed decimal format.  So in example, an entry in the '****~/.seadas/auxdata/regions/user_regions.txt****' whose '**West**' component is '**77°30′00″W**' would appear as '**-77.5**' in the '**West**' field of the **Earthdata Cloud Browser GUI**.





***

line 1\
line 2\
line 3



- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:


> [!NOTE]
> this is a note


> [!TIP]
> this is a tip

> [!IMPORTANT]
> this is a important

> [!WARNING]
> this is a warning

> [!CAUTION]
> this is a caution


*italics* \
**bold** \
***bold-italics*** \

test<sup>superscript</sup> \

test<sub>subscript</sub> \

<ins>underline</ins> \


Some code:
```
here is some code
more
```


$${\color{red}Welcome \space \color{lightblue}To \space \color{lightgreen}{github}}$$



Hello $${\color{red}Red}$$


$${\color{black}Hello}$$ $${\color{red}Red}$$


$${hello \space \space \space \space \space hello}$$




$${\color{red}Red}$$ | Red
-- | --
$${\color{green}Green}$$ | Green
$${\color{lightgreen}Light \space Green}$$ | Light Green
$${\color{blue}Blue}$$ | Blue
$${\color{lightblue}Light \space Blue}$$ | Light Blue
$${\color{black}Black}$$ | Black
$${\color{white}White}$$ | White
$${\color{yellow}Yellow}$$ | Yellow
$${\color{orange}Orange}$$ | Orange
$${\color{#009900}Green009900}$$ | DarkGreen









$${hello \space \space \space \space \space hello}$$




$\color{Green}{\textsf{Normal, colored text}}$
Normal, colored text

$\color{Blue}{\textbf{Normal, Bold and colored text}}$
Normal, Bold and colored text

$\color{Purple}\large{\textsf{Large, colored text}}$
Large, colored text

$\color{Yellow}\large{\textbf{Large, Bold and colored text}}$
Large, Bold and colored text

$\color{Red}\Huge{\textsf{Huge, colored text}}$
Huge, colored text

$\color{Orange}\Huge{\textbf{Huge, Bold and colored text}}$
Huge, Bold and colored text



<p align="center">
  Centered Text
</p>


> Note May 19, 2025 is a good scene for PACE OCI


