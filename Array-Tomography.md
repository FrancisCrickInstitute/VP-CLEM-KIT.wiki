This guide will explain step-by-step how to image sections in a array tomography format on a Phenom Pharos using SBEMimage to produce a 3D EM data set. Although the protocol below is enough to get you started, we suggest you familiarise yourself with the SBEMimage software. Detailed information about can be found here: https://github.com/SBEMimage/SBEMimage/ and the general documentation can be found here: 
https://sbemimage.readthedocs.io/

Material needed
Stub twizzers
Gloves
Samples

# Imaging samples on the Phenom Pharos 

## Loading of a sample
* Using gloves and stub twizzers, insert the stub on the sample holder
* Double click on the Phenom Pharos User Interface icon on the desktop
* Lift up the lid
* Insert the sample and close the lid [sample will already show under microscope optical camera (NavCAM]
* Focus the sample using the mouse scroll wheel
* Double click on SBEMimage icon on the desktop to open
* Select tfs.ini and press OK

## Overview imaging with NavCAM

* Create a new folder to save images
* Under SBEMimage, then main controls, and stack acquisition, select the acquisition settings button and choose the folder where images will be  saved
* Click image stub button, a pop up box for stub acquisition will appear
    * Check the LM mode box
    * Under Centre, enter 0 for X and 0 for Y
    * Under Grid size, enter 1 for rows and 1 for column
    * Under Magnification, it should read 42 x
    * Click image stub to start imaging, the NavCAM image will show under the viewport.
    * Click OK once completed

## Overview imaging with NavCAM

* Create a new folder to save images
* Under SBEMimage, then main controls, and stack acquisition, select the acquisition settings button and choose the folder where images will be  saved
* Click image stub button, a pop up box for stub acquisition will appear
    * Check the LM mode box
    * Under Centre, enter 0 for X and 0 for Y
    * Under Grid size, enter 1 for rows and 1 for column
    * Under Magnification, it should read 42 x
    * Click image stub to start imaging, the NavCAM image will show under the viewport.
    * Click OK once completed

## Overview imaging with SEM 
    * Navigate to the Phenom Pharos interface
    * Move to the SEM mode 
    * On the pool down menu, under advanced settings; 
       * Set KV to 3, and ... to 3.9 
    * Focus the sample
    * Adjust Brightness and Contrast
    * Go back to SBEMimage, click image stub button, a pop up box for stub acquisition will appear
    * Under Centre, enter 0 for X and 0 for Y
    * Under Grid size, enter 1 for rows and 1 for column
    * Under Magnification, it should read 42 x
    * Click image stub to start imaging
    * Click OK once completed
The NavCAM image was used to define the area of the stub containing the sections (grid 0) in SBEMimage. 
An overview image of the sections was then acquired with the back scattered electron (BSE) detector in SBEMimage (Fig.7c). 
The overlaid RF/WF images and the json file containing xy coordinates of ROIs generated in napari-MASS were imported into SBEMimage. 
The overlaid RF/WF images were aligned to the NavCAM and EM stub overview images (Fig.7d). 
The list of ROI coordinates was then imported into SBEMimage and translated into the SEM space to generate grids to direct electron imaging across sequential sections (Fig.7e). 
A tiled image of each ROI was acquired from sequential sections at medium (20 nm pixels) and high (10 nm pixels) resolution (Fig.7f).

Importing Mass data from Napari to SBEMimage
MASS data can be imported in SBEMimage, in the Array tab.

Key sections are annotated and referred to below.

![SBEMimage Array tab annotted](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/9c9eb34a-e5b1-48a7-958e-c88e7b30cebf)

## 1. Array data file

Select button #1 (see annotated image above) to select and import a MASS data file

![SBEMimage Array step2](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/1114dc93-6c1c-45b5-ac8a-ae3eb7938788)

This will generate template grids for each ROI, allowing grid settings to be changes for each ROI.

## 2. Array image file

Select button #2 to select and import a image file corresponding to the data file

![SBEMimage Array step4](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/3d296243-f8bd-4c49-b5b0-1112e01fbc79)

The pixel size, image center and rotation are used if these are present in the image metadata. Suggest setting the transparency to a value of 50%.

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
