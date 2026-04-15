

This SeaDAS <img width="16" height="16" alt=" " src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> tutorial demonstrates how to create and save your own custom user region which will be selectable in the '**User Regions**' selector of the **Earthdata Cloud Browser GUI**.  


* This tutorial is based on `SeaDAS 11.0.0`




***

## Specific Objectives of this Demo: 

* Create a selectable region which spans the Arctic Circle from Iceland to Norway.
    * In the **Earthdata Cloud Browser GUI** the region '**Arctic Circle: Iceland-Norway**' will be available as a selectable region entry in the '**User Regions**' selector.  
    * When the user selects this region it will auto-populate the '**North**', '**South**', '**West**' and '**East**' fields with the region's bounding box criteria.
* The specific bounds for this custom user region are: 

    * North = 70.0°N
    * South = 60.0°N
    * West = 25.0°W
    * East = 10.0°E

    * <img width="500" height="187" alt="GreenlandNorway2" src="https://github.com/user-attachments/assets/5ce34c73-252c-410d-a31c-8af5c3855965" />

* <img width="824" height="345" alt="Earthdata_Cloud_0" src="https://github.com/user-attachments/assets/b29d580c-fc72-44b9-a9a4-b9b5452b4020" />












***

## Demo Start: 



### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 1. Open the Earthdata Cloud Data Browser
1. Select '****Menu > Earthdata-Cloud > OB_CLOUD Data Browser****'.

2. If the selector '****User Regions****' does not appear in the **Earthdata Cloud GUI**, go to **Step 2** otherwise skip ahead to **Step 4**.

* <img width="824" height="326" alt="Earthdata_Cloud_1" src="https://github.com/user-attachments/assets/e98a992f-354f-44e2-83e8-eb71408c0e7b" />




### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 2. Add the User Regions Selector
1. To add the selector '****User Regions****' to the GUI, go to the **Earthdata Cloud Preferences GUI**.


    * (For **Mac, Linux**): Select '**Menu > SeaDAS > Settings > Seadas-Toolbox >Earthdata-Cloud**'.
    * (For **Windows**): Select '**Menu > Tools > Options > Seadas-Toolbox > Earthdata-Cloud**'.


2. Check the box '**Include 'User Regions' selector**'.
3. Click '**OK**'

* <img width="515" height="468" alt="Earthdata_Cloud_Pref" src="https://github.com/user-attachments/assets/6205ba12-3ade-4b36-9660-340b08634979" />



### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 3. Close and Reopen the Earthdata Cloud Data Browser


1. Close and reopen the **Earthdata Cloud Browser GUI** and the '**User Regions**' selector will now be enabled in the GUI.


* <img width="824" height="345" alt="Earthdata_Cloud_2b" src="https://github.com/user-attachments/assets/fc57e722-bc6c-4ed1-8a29-b4ef8ef0c47a" />


### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 4. Add the New Region to the 'User Regions' Selector
1. There is no GUI editor for adding and removing entries for the '**User Regions**' selector.  But this can be done manually by editing  the following file: '****~/.seadas/auxdata/regions/user_regions.txt****'. 

2. Add the following line to the file:
``Arctic Circle: Iceland-Norway = 70.0°N, 60.0°N, 25.0°W, 10.0°E``

    * The formatting is: `Name = North, South, West,  East` 
    * The coordinates can be space and/or comma delimited.


3. Save the file.  Make sure that your editor doesn't add any extra formatting to the file.  It needs to remain a **plain text** file.


### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 5. Close and Reopen the Earthdata Cloud Data Browser
1. To re-initialize the 'User Regions' selector you will need to close and reopen the **Earthdata Cloud Browser GUI**.


* <img width="824" height="345" alt="Earthdata_Cloud_0" src="https://github.com/user-attachments/assets/b29d580c-fc72-44b9-a9a4-b9b5452b4020" />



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

The background color is `#00ffff` for light mode and `#00ff00` for dark mode.


$\color{red}{\text{Your colored text here}}$

- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@

<code style="color : name_color">text</code>


$${\color{red}Red}$$ | Red
-- | --
$${\color{green}Green}$$ | Green
$${\color{lightgreen}Light \space Green}$$ | Light Green
$${\color{blue}Blue}$$ | Blue
$${\color{lightblue}Light \space Blue}$$ | Light Blue
$${\color{black}Black}$$ | Black
$${\color{white}White}$$ | White
$${\color{yellow}Yellow}$$ | Yellow
$${\color{orange}Orange}$$




$${\color{red}Red}$$ | Red
-- | --
$${\color{green}Green}$$ | Green
$${\color{lightgreen}Light \space Green}$$ | Light Green
$${\color{blue}Blue}$$ | Blue
$${\color{lightblue}Light \space Blue}$$ | Light Blue
$${\color{black}Black}$$ | Black
$${\color{white}White}$$ | White
$${\color{yellow}Yellow}$$ | Yellow
$${\color{orange}Orange}$$





> Note May 19, 2025 is a good scene for PACE OCI


