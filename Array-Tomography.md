This guide will explain step-by-step how to image sections in a array tomography format on a Phenom Pharos using SBEMimage to produce a 3D EM data set. Although the protocol below is enough to get you started, we suggest you familiarise yourself with the SBEMimage software. Detailed information about can be found here: https://github.com/SBEMimage/SBEMimage/ and the general documentation can be found here: 
https://sbemimage.readthedocs.io/

## Materials
Stub twizzers
Gloves
Samples

# Imaging section ribbons on the Phenom Pharos 

## Loading of a sample
* Using gloves and stub twizzers, insert the stub on the sample holder
* Double click on the Phenom Pharos User Interface icon on the desktop to open
* When the door is ready to open, lift up the lid
* Insert the sample holder and close the lid [sample will already show under microscope optical camera (NavCAM]
* Focus the sample using the mouse scroll wheel
* Double click on SBEMimage icon on the desktop to open
* Select configuration "tfs.ini" and press OK

![1](https://github.com/user-attachments/assets/0bc6b9b3-68ff-4dda-bbe1-4d07bec842cb)

## Overview imaging with NavCAM

* Create a new folder to save images
* Under SBEMimage, main controls, stack acquisition, select the acquisition settings button **[1]** and choose the folder where images will be  saved
* Click image stub button **[2]** , a pop up box for stub acquisition will appear **[3]** 
    * Check the LM mode box 
    * Under Centre, enter 0 for X and 0 for Y
    * Under Grid size, enter 1 for rows and 1 for column
    * Under Magnification, it should read 42 x
    * Click image stub to start imaging, the NavCAM image will show under the viewport.
    * Click OK once completed **[4]** 

![Picture 2](https://github.com/user-attachments/assets/7865fd1e-69fe-4183-ba04-8088dc537c4d)


![Picture 3](https://github.com/user-attachments/assets/8f628ca5-0cb9-45b9-8efa-1c600214359c)

## Overview imaging with SEM (back scattered electron (BSE) detector)

* Navigate to the Phenom Pharos Interface
* Move from NavCAM to SEM mode
* On the pool down menu at the top, click on advanced settings and set the BSE detector t0 3 kV and beam intensity to 3,9
* Focus the sample
* Adjust Brightness and contrast
* Move to SBEMimage, click image stub button, a pop up box will appear
    * Under Centre, enter 0 for X and 0 for Y
    * Under Grid size, enter 25 for rows and 2 for column
    * Under Magnification, it should read 450 x
    * Click image stub to start imaging, the NavCAM image will show under the viewport.
    * Click OK once completed

## Importing MASS data from NAPARI to SBEMimage
* From NAPARI; copy the MASS data file generated and the image file corresponding to the data file
* Paste the above files on the folder created above to save images
* Under the Array tab (see annotated image below); 

![SBEMimage Array tab annotated](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/9c9eb34a-e5b1-48a7-958e-c88e7b30cebf)

* Click Array data file [1], and select and import a MASS data file

![Picture 1](https://github.com/user-attachments/assets/aa75a9ca-23a8-4572-a3b9-f827225f56dc)

**Note:** This will generate template grids for each ROI, allowing grid settings to be changes for each ROI.

* Click Array image file [2], and select and import a image file corresponding to the data file

![Picture 4](https://github.com/user-attachments/assets/f79120fd-6224-4c0e-b9dc-2b127b09b746)

****Note:** The pixel size, image centre and rotation are used if these are present in the image metadata.** 

* Change the transparency to a value of 50%, and rotate the image until the EM and the imported image align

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


The overlaid RF/WF images and the json file containing xy coordinates of ROIs generated in napari-MASS were imported into SBEMimage. 
The overlaid RF/WF images were aligned to the NavCAM and EM stub overview images (Fig.7d). 
The list of ROI coordinates was then imported into SBEMimage and translated into the SEM space to generate grids to direct electron imaging across sequential sections (Fig.7e). 
A tiled image of each ROI was acquired from sequential sections at medium (20 nm pixels) and high (10 nm pixels) resolution (Fig.7f).
