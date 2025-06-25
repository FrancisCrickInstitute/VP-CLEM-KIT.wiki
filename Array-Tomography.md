This guide explains step-by-step how to image sections in a array tomography format on a Phenom Pharos using SBEMimage to produce a 3D EM data set. Although the protocol below is enough to get you started, we suggest you familiarise yourself with the Phenon Pharos instruction manual and SBEMimage software manual. Detailed information about SBEMimage can be found here: https://github.com/SBEMimage/SBEMimage/ and general documentation can be found here: https://sbemimage.readthedocs.io/

## Materials
* SEM stub grip twizzers
* Gloves
* Samples d samples on stubs
* Silver paint

# Imaging section ribbons on the Phenom Pharos 

## Loading of a sample
* Using gloves and stub grip twizzers, insert the stub on the sample holder
* Double click on the Phenom Pharos User Interface icon on the desktop to open
* When the door is ready to open, lift up the lid
* Insert the sample holder and close the lid [sample will already show under microscope optical camera (NavCAM]
* Focus the sample using the mouse scroll wheel
* Double click on SBEMimage icon on the desktop to open
* Select configuration "tfs.ini" and press OK

![1](https://github.com/user-attachments/assets/0bc6b9b3-68ff-4dda-bbe1-4d07bec842cb)

## Overview imaging with NavCAM

* Create a new folder to save images
* Under SBEMimage, main controls, stack acquisition, click the acquisition settings button **[1]** and choose the folder where images will be  saved
* Click image stub button **[2]** , a pop up box for stub acquisition will appear **[3]** 
* Perform the following steps;  
    * Check the LM mode box 
    * Under Centre, enter 0 for X and 0 for Y
    * Under Grid size, enter 1 for rows and 1 for column
    * Under Magnification, it should read 42 x
    * Click image stub to start imaging, the NavCAM image will show under the viewport **[4]**
    * Click OK once completed **[5]** 

![Picture 2](https://github.com/user-attachments/assets/7865fd1e-69fe-4183-ba04-8088dc537c4d)


![Picture 3](https://github.com/user-attachments/assets/8f628ca5-0cb9-45b9-8efa-1c600214359c)

## Overview imaging with SEM [back scattered electron (BSE) detector)]

* Navigate to the Phenom Pharos Interface **[6]** 
* Move from NavCAM to SEM mode **[7]** 
* On the pool down menu at the top **[8]**, click on advanced settings **[9]** set the BSE detector t0 3 kV **[10]** beam intensity to 3,9 **[11]**
* Zoom in (about 30000x) **[12]**, and adjust the focus of the sample **[13]** and astigmatism  **[14]**
* Adjust Brightness and contrast **[15]**
* Toggle back to SBEMimage, click image stub button  **[16]**  a pop up box will appear  **[17]** 
* Perform the following steps;   
    * Under Centre, enter 0 for X and 0 for Y **Double check if this is correct on the Phenom**
    * Under Grid size, increase the number of rows and columns to cover section ribbons (use the NavCAM image of as guide)
    * Under Magnification, it should read 450 x **Double check if this is correct on the Phenom**   
    * Click image stub to start imaging, the stage will move from NavCAM to SEM mode, SEM images will show under the viewport **[18]**
    * Click OK once completed **[19]**

## Importing data from NAPARI to SBEMimage

* Copy the MASS data file generated from NAPARI and the image file corresponding to the data file to the folder created above
* Under the Array tab **[20]**, click Array data file **[21]**
* Select and import a MASS data file **[22]**

![Picture 1](https://github.com/user-attachments/assets/aa75a9ca-23a8-4572-a3b9-f827225f56dc)

**Note:** This will generate template grids for each ROI, allowing grid settings to be changes for each ROI.

* Click Array image file **[23]**, a pop up box for image import will appear, select and import a image file corresponding to the data file **[24]**

  * The pixel size, image centre and rotation are used if these are present on the metadata. Make sure to save images in a proper format (recommended format is **ome.tif**)

![Picture 4](https://github.com/user-attachments/assets/f79120fd-6224-4c0e-b9dc-2b127b09b746)

* Enter the name/description **[25]**
* Change the transparency to 50%, **[26]** 
* Click OK **[27]**, the LM image will be imported and show under the viewport **[28]**
* Rotate the LM image **[28]** until it is aligned to the EM image. 
    * This is done by right clicking on the imported image **[28]** **(check if this is correct)**, select the image **[29]**, click modify  under **[30]**, then change rotation **[31]** and flip the image if needed **[32]** 
* If the imported image does not directly align to the EM, press CTRL + ALT + left click to drag the imported image. Shortcuts are found by clicking on the **?** **[33]** 


![Picture 5](https://github.com/user-attachments/assets/88ecaf78-27f2-4f4d-9b43-5fa0dd6b0192)



## 3. ROI grid settings

Grid settings can be adjusted for each ROI by selecting the 'Set' button in each corresponding column.

## 4. Image calibration

The imported array image can be manipulated like regular imported images and moved, rotated and scaled as desired.

_Alternatively_, a landmark calibration can be performed by selecting the 'Image calibration' button. This requires landmarks defined in the array data file, and in the dialog that opens setting corresponding positions using the device stage movement for each corresponding landmark.

## 5. Create ROI grids

Select the button 'Create ROI grids' to create ROI grids from the imported data file based on the grid settings defined for each ROI. This removes any previously defined array (ROI) grids but respects any other grids.

## 6. Activating ROI tiles

ROI grid tiles can be activated by selecting the desired Section/ROIs in the table or using the 'Select all' button. The selected ROIs grid tiles can then be activated with the 'Check' button.

## 7. Imaging

All active ROI grid tiles can be imaged by starting acquisition normally, or alternatively a single grid or tile can be imaged by right-clicking these and selecting Acquire Grid or Acquire Tile.


The list of ROI coordinates was then imported into SBEMimage and translated into the SEM space to generate grids to direct electron imaging across sequential sections (Fig.7e). 
A tiled image of each ROI was acquired from sequential sections at medium (20 nm pixels) and high (10 nm pixels) resolution (Fig.7f).

Optionally, the overview imaging with SEM could be done using the grid

    * Perform step **6** to **15**, 
    * Toggle back to SBEMimage, under main controls, on the tile grid dropdown menu, select grids 0 **[20]**   
    * Click on the the tiles setting button to open grid 0 settings **[21]**   
    * Under tile size, increase the number of rows and columns to cover section ribbons (use the NavCAM image as guideline)
    * Change the overlap to about 12% 
     * Dwell time to .....
    * ALT left click and drag to move existing grid
    * 
    * The click start to acquire image stub button, a pop up box will appear
    * Click image stub to start imaging, the SEM image will show under the viewport **[15]**.
    * Click OK once completed 
