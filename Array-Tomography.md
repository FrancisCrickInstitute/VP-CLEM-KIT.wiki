This guide explains step-by-step how to image sections in array tomography format on the Phenom Pharos desktop scanning electron microscope using the open source software SBEMimage to produce a volume EM dataset. Although the protocol below is enough to get you started, we suggest you familiarise yourself with the Phenom Pharos instruction manual and SBEMimage software manual. Detailed information about SBEMimage can be found on the [SBEMimage github page](https://github.com/SBEMimage/SBEMimage/) and in the [SBEMimage documentation](https://sbemimage.readthedocs.io/).

## Materials
* SEM stub gripper tweezers
* Gloves
* 14x14 mm ITO-coated coverslip containing post-stained easyIRF sections prepared as described in this wiki.

**Note:** If you are using a 22x22 mm ITO, this will need to be cut smaller as the stage movement of the Phenom Pharos is limited. Therefore we advise using the 14x14 mm or cutting the 22x22 mm ITO before picking up sections to avoid breaking the ITO where the sections are. 
 
## Equipment
* Phenom Pharos desktop scanning electron microscope  

## Imaging serial easyIRF sections on the Phenom Pharos desktop SEM
**Note:** To our knowledge, at the time of upload of the VP-CLEM-Kit paper to BioRxiv in 2025, the Phenom Pharos was the only desktop SEM with a field emission gun, making it suitable for imaging subcellular structure in low contrast ultrathin easyIRF sections. The Phenom Pharos is user friendly and suitable for deployment in a standard lab space, making it accessible to light microscopy facilities and low resource settings. However, for electron microscopists using the VP-CLEM-Kit workflow to perform super-resolution volume CLEM in a well resourced EM facility, any floor-standing field emission gun SEM with a suitable backscattered electron detector can be used for imaging, using either a manual procedure for imaging serial sections, or commercial software for array tomography if available on the system, or by controlling array tomography acquisition with SBEMimage through the application programming interface if available.

## Procedure

### Loading the sample

1. Wearing gloves and using stub gripper tweezers, **insert the stub** into the Phenom Pharos sample holder.

<img width="110" height="127" alt="1  Mount sample" src="https://github.com/user-attachments/assets/9e850306-08ab-479a-b845-afc64fc9ec91"  />

2. **Double-click** on the **Phenom Pharos User Interface icon** on the desktop to open Phenom Pharos software.

<img width="110" height="127" alt="2  Open Phenon Software" src="https://github.com/user-attachments/assets/abaec2ea-84c0-498a-b8fd-e7d9e137d2f9" />

3. When the door is ready to open, **lift up the lid**.

4. **Insert the sample holder** into the Phenom Pharos stage holder and **close the lid**.

<img width="110" height="127" alt="3  Insert sample holder" src="https://github.com/user-attachments/assets/4481166f-6efc-4161-9e02-a9ac78899a79 "  />

5. The sample will be visible in the **microscope optical camera (NavCAM)** window.

![NAVCAM](https://github.com/user-attachments/assets/7e292afa-a002-449c-a33e-99c11f243108)

6. **Focus on the sections** using the mouse scroll wheel. 

    * Shortcuts are available on the Phenom Pharos user documentation.

7. Double-click on the **SBEMimage icon** on the desktop to open SBEMimage software.

<img width="101" height="116" alt="5 Open SBEMimage software" src="https://github.com/user-attachments/assets/ff6ae32b-3c7b-4d95-8d2b-2f49b93c9d2b" />

8. This will open **SBEMimage console** pop up window.

<img width="957" height="511" alt="6 SBEMimage console" src="https://github.com/user-attachments/assets/290a5af6-fc09-4d27-9f49-d5e62ddc0901" />

9. It will also open the **configuration** pop up window.

<img width="265" height="370" alt="6 Configuration box" src="https://github.com/user-attachments/assets/c12d74ee-4a3a-49e1-9dbe-52ff970e9fa7" />

10. Select configuration **tfs.ini** and press **OK**.

<img width="265" height="370" alt="tfs ini" src="https://github.com/user-attachments/assets/c1d1e3ec-d914-4816-8185-ba5cb78db237" />                                                                                                               

### Stub overview imaging with the NavCAM optical camera

11. In **SBEMimage**, click on **Calibration** tab, a pop up window **"Stage Calibration"** will appear. 
    * Check that all the calibration values match the ones below. If yes, **click OK**.  
    * If not, **manually change the values** and **click OK**.

![8 Stage calibration](https://github.com/user-attachments/assets/3252dd44-a8e9-4eb3-aa78-ad04162682f5)

12. In **SBEMimage**, click on **Main controls** tab **[1]**, then in the **Stack Acquisition** **[2]** click the **Settings** button **[3]** and create a folder where images will be saved.

![9 Create a folder to save images](https://github.com/user-attachments/assets/f80e94d7-d244-4d4d-ace3-775352e81e1c)

13. In the toolbar under the **viewport** window, click the **Image stub** button **[4]**. 

14. A pop up window, **"Acquire Stub Overview"** will appear **[5]**. Perform the following steps;  
    * Check the **LM mode** box. 
    * For **Centre** enter 0 for **X** and 0 for **Y**.
    * For **Grid size** enter 1 for **rows** and 1 for **cols**.
    * For **Magnification**, leave it at 42.    
    * Click **Image stub** to start imaging. 

<img width="265" height="370" alt="10 Acquire Stub" src="https://github.com/user-attachments/assets/09fa1be3-e98d-472b-992e-12322ca1095e" />

15. The **NavCAM image** will appear in the viewport **[6]**. 

16. Click **OK** to acknowledge the message once the stub overview acquisition is complete **[7]**. 

![11  NavCAM image](https://github.com/user-attachments/assets/dc0787a6-4145-4687-b67a-845f6353957d)

### Stub overview imaging with the electron beam and the back scattered electron (BSE) detector

17. Navigate back to the **Phenom Pharos Interface**, and click on the **+** symbol **[8]**. This will move the stage from the **NavCAM** to **SEM mode**.

![12 Phenom Pharos interface](https://github.com/user-attachments/assets/a9f0b124-dbb3-4960-9744-e27a0dbd45db)

18. Once in the **SEM mode** **[9]**, click on the **down arrowhead** at the top of the Phenom User Interface **[10]**.

![13 SEM mode](https://github.com/user-attachments/assets/fd54eeec-06b8-4fc5-9474-7584b78747c1)

19. This will open a pop up window for **imaging parameters**.

<img width="800" height="750" alt="14  Advance tab" src="https://github.com/user-attachments/assets/381f72b6-94c6-41ea-9254-fb939e5f8ce1" />

20. Click on the **Advanced tab** **[11]** and enter the password in order to change the detector settings.

21. Under **Acc. Voltage**, click on **custom** and enter **3.0 kV** **(12)**, under **Beam Intensity**, click on **custom** and enter **3.9** **(13)**. 

22. For the **Detector**, choose **BSD Full** **[14]** and for **Vacuum** chose **high (0.10Pa)** **[15]**. 

![15 KV setting](https://github.com/user-attachments/assets/3ea737e4-7386-4fec-97c6-d6be89facb4d)

**Note:** Detector settings used will depend on the sample preparation protocol, the above settings have been tested for easyIRF samples sectioned at 200 nm.

23.  Use the buttons in the menu at the bottom lefthand side of the screen to adjust the **Magnification** (~2,000x) **[16]**, adjust the **Focus** **[17]** and **Astigmatism** **[18]**. Then adjust the **Brightness and Contrast** **[19]**. 

24. Increase the **Magnification** to 20,000x to 40,000x, adjust the **Focus**, **Astigmatism** and **Brightness and Contrast**.

![16 Setting menu bar](https://github.com/user-attachments/assets/eb83377d-ec57-4f66-b3c8-98ede58d35a5)

25. Toggle back to **SBEMimage**, and click the **Image stub** button in the toolbar under the main viewport window **[20]**. 

26. A pop up window, **"Acquire Stub Overview"** will appear **[21]**. Perform the following steps:  
    * For **Centre** enter 0 for **X** and 0 for **Y**. 
    * For **Grid size** increase the number of **rows** and **cols** to include all sections on the coverslip. A good starting point would be **20 rows x 10 cols**, increase or decrease from here.
    * Leave the **Magnification** at 450x. 
    * Click **Image stub** to start imaging. 

![17 EM stub acquire](https://github.com/user-attachments/assets/4925c3b2-aaa3-4999-8c28-cba154b3b6ee)

27. **SEM images** will be displayed in the viewport **[22]**.

![18 EM overview image](https://github.com/user-attachments/assets/a9f5f7bd-988c-4051-a7f5-2062aead8712)

28. Click **OK** to acknowledge the message once the stub overview acquisition is complete **[23]**.

### Optional: Imaging at medium resolution (100 nm to 200 nm pixel size) 

After ribbon mapping and before imaging regions of interest (ROIs) at higher resolution, it might be necessary to map sections at higher resolution (e.g. 100 nm to 200 nm pixel size) to visualise required features and to make sure that the ROI placement is accurate. 

29. Under the **Main controls** button **[24]**, in **tile grids** **[25]**, click on the **dropdown arrow** and select **GRID0** **[26]**.
30. Click the **tiles settings** button **[27]**, a pop up box for **GRID0 acquisition settings** will appear **[28]**. 
31. Perform the steps below. The imaging parameters below worked well for a 200 nm pixel size. 
    * Under **Size (rows/columns)**, increase the number of **rows and columns** to include all the section ribbons, using the **SEM stub image** as a guide **[29]**.
    * Under **Tile size (px)**, select **1400 x 900**.
    * Under **Tile overlap in pixels**, choose **81 px**. See the note below for more information.
    * Under **Pixel size (nm)**, enter **200 nm**.
    * Under **Dwell time (us)**, choose **1 us**.
    * Under **Image bit depth**, leave at **8 bit**.
    * Select **Grid active** to activate the grid.
    * Click on **save settings for GRID0** to save the settings.

**Note:** The recommended tile overlap is **at least 9%** but this needs to be tested for the **tile size** and **pixel size** and adjusted accordingly. Although the pixel size does not play a role in determining the overlap, it will be important to test if the selected tile overlap works well with the chosen pixel size. In this example 126 px provided too much overlap, but 81 px worked fine.

![19 Grid settings](https://github.com/user-attachments/assets/76b3a733-b973-45a0-a054-b75f3fa8da8a)

32. A **grid0 tile** will be created **[30]**. 

33. Check that all tiles are all selected, if not, right click on Grid0. A pop up window with options will appear **[31]**, click on **select all tiles in Grid0**.

34. Under **main controls**, click **start acquisition** **[32]**. 

![20  Grid options](https://github.com/user-attachments/assets/e6fc05d4-a50d-4079-968a-cd3ba511be6b)

35. Once the acquisition is completed, **SEM images** will be displayed in the viewport.

### Importing section and ROI position data from napari-mass to SBEMimage

36. For the sample being imaged, copy the corresponding **overlaid RL/WF image** generated in [**Lateral stitching and overlay of RF and WF images**](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki#Latstitch) in the tomoSTORM workflow and the **data.mass.json** file generated in [**Annotating section positions and selecting fluorescent ROIs using napari-mass**](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki#Annotate) in the Array tomography workflow into the folder created in **step 12** of this workflow.

37. In SBEMimage, select the **Array** tab **[33]** and click the **file browser button** to the right of **Array data file** **[34]**.

![21 Open ArrayTab](https://github.com/user-attachments/assets/0efe0af2-4832-4e29-b8b4-326235b19cd7)

38. A pop up window **"Select Array data file"** will appear. Select the **data.mass.json** file **[35]** and click **open** to import the file **[36]**.

![22 Upload json file](https://github.com/user-attachments/assets/aa70400e-f87a-44b6-ab81-419a5ff767ec)

39. This will generate a **template grid for each ROI** corresponding to the **section number**, allowing for imaging settings for each **ROI** to be customisable. It will also generate a **Set/ multiple Sets** (set O, Set 1 etc) corresponding to the number of **regions of interest**.

<img width="800" height="750" alt="23 ROIs template" src="https://github.com/user-attachments/assets/de823ca4-1cd4-475b-93d2-761d19d37b58" />

40. Click the **file browser button** to the right of **Array image file** **[37]**. 

![24 Import LM image](https://github.com/user-attachments/assets/c9f24fe9-29e4-41e1-833c-63f64f799702)

41. A pop up window **"Import image"** will appear **[38]**. Perform the following;
    * Click the **Folder** icon **[39]** to select and import the **overlaid RL/WF image** file corresponding to the sample on the microscope. 
    * The **Name/description** **[40]** should already be imported. If not, give it a name/description.
    * The **Pixel size**, **Image centre** and **Rotation** are automatically populated if they are present in the metadata. To ensure these are present in the metadata, images must be saved in a suitable format such as **ome.tif**.
    * Change the **Transparency** to 50.00 **[41]**. 
    * Click **OK** **[42]**. 

42. The **Overlaid RL/WF image** will be imported and displayed in the main viewport window **[43]**.

![25 Imported image](https://github.com/user-attachments/assets/489969ad-d220-486d-b534-9c893f22a2e9)

43. Align the **overlaid RL/WF image** to the **SEM stub image/grid0** as follows;

    * Right click on the **overlaid RL/WF image**, this will open the pop up window with options **[44]**. Click on **Modify imported images**. 
    * This will open a pop up window **"Modify images"** **[45]**.
    * Select the **image** **[46]**.
    * Click on **Modify** **[47]**. 
    * This will open a pop up window **"Modify image"** **[48]**.
    * Check **Flip Y axis** **[49]**.
    * Click Apply **[50]**. This will flip the **imported image**
    * Move the **imported image** to align with the SEM image. To move an imported image use **CTRL+ALT+left-click and drag**. 

**Note:** Keyboard shortcuts can be found by clicking on the **?** symbol **(51)** in the toolbar under the **main viewport window**.

![26 Modify imported image](https://github.com/user-attachments/assets/84451c0a-33b6-4783-9ffb-55513b1d7cba)

![27 Modify tab](https://github.com/user-attachments/assets/fd70300b-c48f-4179-a135-179bbb31a0a3)

![28 Flip and rotate](https://github.com/user-attachments/assets/26adaa6a-bd46-4f87-b2ac-71a11fba5290)

44. If the images do not align, it maybe necessary to **rotate the imported image** until it aligns. To do this, perform the following steps;

    * Repeat step 43 points 1 - 5 to open up the **Modify image** window. 
    * Change the **Rotation angle** **[52]**, use smaller increments. 
    * Click **Apply**. 
    * Move the **imported image** to align. 
    * Repeat the steps above until the images align.

45. Once the images are aligned **[53]**, click **Create ROI grids** **[54]** in the **Array** tab of SBEMimage. 

![29 Create ROIs](https://github.com/user-attachments/assets/f73b9095-6b7d-4127-ac46-ee74f99f8e84)

46. This will **create ROIs** for **region of interest 1** (indicated in green) **[55]**, and  **region of interest 2** (indicated in red) **[56]** to be imaged in **array tomography mode**, which can be adjusted depending on the **pixel size** needed.

![30 Created ROIs](https://github.com/user-attachments/assets/dc21a8db-f4c5-458b-9a74-382001f0aab8)

### Imaging at high resolution (e.g. 10 nm pixel size)

47. In the **Array** tab of SBEMimage, click on **Select all** button **[57]**, and then click on **Check** button **[58]** to **activate the ROIs**. 

![31 ActivateROIs](https://github.com/user-attachments/assets/e9544350-21a8-4700-9c13-28833a49df83)

48. Right click on the  **Set** button **[59]**, a pop up box will appear **[60]**.

49. Perform the following:
    * Under **ROI**, select **ROI 0.0**
    * Under **Size (rows and columns)**, leave to the **default**.
    * Under **Tile size (px)**, select **3840 x 2400**.
    * Under **Tile overlap in pixels**, choose **216 px**. 
    * Under **Pixel size (nm)**, enter **10 nm**.
    * Under **Dwell time (us)**, select **0.2 us**.
    * Under **Image bit depth**, leave at **8 bit**.
    * **Grid active** should already be selected, if not **select it**. 
    * Click on **Save settings for ROI 0.0**.
    * Click **Close**.

50.  Navigate to **ROI 0.0** **[61]** and right click. Normally, this would bring up a pop up box to propagate settings for **ROI 0.0** to all the sections. Hhowever, **ROI 0.0** (red box, small) in this example is now inside **ROI 1.1** (green box, big) because of the change in pixel size. Therefore, the pixel size for **ROI 1.1** needs to be changed to make this tile smaller so that ** ROI 0.0** can be selected. To change the pixel size for **ROI 1.1**, please follow step **48** and **49** above.

51. Once this is done, right click on **ROI 1.1** **[62]**. A pop up window with options will appear **[63]**, select **Array|Propagate properties of RO1.1. to all sections|Shortcut P**.  This will propagate imaging parameters for **ROI 1.1** across all sections corresponding to this region. Repeat this step for **ROI 0.0**.

![32 Propagate settings](https://github.com/user-attachments/assets/d04ae068-4813-4b1c-a043-4eea8e79d22e)

52. Imaging parameters for **ROI 0.0** and **ROI 1.1** are propagated across all sections corresponding to **region of interest 1** and **region of interest 2 [64]**. 

![33 PropagatedROIs](https://github.com/user-attachments/assets/98a2176b-0ebd-4938-a5f3-eef44ed6d1be)

53. Find a cell to **focus on** near **ROI 0.0**, zoom in to high magnification (e.g. 20,000x to 40,000x) to check if the cell is in focus. If not, perform **focus** and correct **astigmatism**, and adjust **brightness and contrast** if needed.

54. SBEMimage does not adjust the number of tiles depending on the **pixel size**, therefore this needs to be adjusted manually. To do this, open imaging parameters for **ROI 0.0** and increase the **number of tiles**. A good starting point would be **3 x 3**. 
  
**Note:** The above step adjusts tiles from the corner, not from the centre, therefore the placement of the ROI might have slightly shifted and needs to be verified before imaging at longer dwell time.  

55. Under the **Focus tool** button **[65]**, select **ROI 0.0** **[66]** and perform the following to set the working distance (WD):

    * Under **ROI 0.0**, choose **Tile 0** **[67]** and click **set** **[68]**. A pop up box **"Set Focus/Stigm"** will appear **[69]**. Select **Get current parameters for SEM** and click **OK**.
    * Repeat the above step for all the **tiles in this set**.

**Note:** On the latest SBEMimage version, it is possible to get the **WD of all tiles at once** by selecting e.g. ROI 0.0 and clicking **set**. A pop up box **"Set Focus/Stigm"** will appear, select **Get current parameters for SEM** and click **OK**. This will get the WD for all the tiles in this ROI. Repeat this step for all ROIs.

![34 Set WD](https://github.com/user-attachments/assets/5dc5fa34-7670-49af-9281-c48c3b1db788)

56. Under the **Main controls** button **[70]**, click **start acquisition** **[71]**.

![35 Acquire](https://github.com/user-attachments/assets/65e55816-e481-48a7-984c-f2451dfe0916)

57. Once the acquisition is complete, the acquired tile will be displayed in the viewport **[72]**.

58. Check that the required ROI is within the tile. If not, move the tile or increase the tile size if needed and re-image until the ROI is within the tile. Or in the **Phenom interface**, make sure the region of interest is in the centre of the screen, then go back to **SBEMimage**, and click on the **stage button** **[73]**. This will indicate the position of the region of interest. Drag the tile and place it in the centre in this position and **re-acquire the ROI**.

<img width="800" height="700" alt="36 Stage Tool" src="https://github.com/user-attachments/assets/426b7a2e-524f-4dd9-8f5f-d1816b23f4e4" />

59. Once the ROI is confirmed to be within the tile, change the **Dwell time (us)** to **10 us** and **Image bit depth** to **16 bit** **[60]** and **re-acquire the tile**.

60. Repeat step **53 to 59** until all the ROIs are acquired. 

61. It is possible to **acquire multiple ROIs** at a time. We recommend starting with **maximum of 5 ROIs**. To do this **perform step 53 to 59 for all ROIs**. 

62. Once done, assess if all the tiles were **acquired optimally**. If yes, you could increase the number of ROIs, if no then we advise acquiring ROIs one at a time.

##  NOTES

### Image calibration

The imported array image can be manipulated like regular imported images and moved, rotated and scaled as desired.

_Alternatively_, a landmark calibration can be performed by selecting the **Image calibration** button. This requires landmarks defined in the array data file, and in the dialog that opens setting corresponding positions using the device stage movement for each corresponding landmark.
ROI settings can be adjusted for each ROI by selecting the **Set** button **[59]** in each corresponding column.

### Activating ROI tiles

ROI grid tiles can be activated by selecting the desired Section/ROIs in the table or using the **Select all** button. The selected ROIs grid tiles can then be activated with the **Check** button.

###  Imaging

All active ROI grid tiles can be imaged by starting acquisition normally, or alternatively a single grid or tile can be imaged by right-clicking these and selecting **Acquire Grid** or **Acquire Tile**.

### Troubleshooting

**How to calculate percentage overlap in pixels:**

Example: 9% overlap for a tile size of 3840 x 2400

     * Step 1: Calculate width overlap: 3840 px x 0.09 = 345.6 px

     * Step 2: Calculate height overlap: 2400 px x 0.09 = 216 px

Because only one value can be entered, here we used 216 px because 345.6 px provided too much overlap for the 10 nm pixel size. 

**Image acquisition:**

When imaging, if the acquisition stops half-way or does not acquire at all, you may need to click **reset** under the **main controls**, and select **yes** on the pop up box to **confirm the reset**. Another pop up box will appear to **clear all acquired images**, select **no** here as this will clear everything on the view port including the stub images and imported images. If the acquisition issues persist, find the folder where the images are saved and delete the folder generated for the ROI you are trying to acquire and click acquire again.
 
