This guide explains step-by-step how to image sections in array tomography format on the Phenom Pharos desktop scanning electron microscope using the open source software SBEMimage to produce a volume EM dataset. Although the protocol below is enough to get you started, we suggest you familiarise yourself with the Phenom Pharos instruction manual and SBEMimage software manual. Detailed information about SBEMimage can be found on the [SBEMimage github page](https://github.com/SBEMimage/SBEMimage/) and in the [SBEMimage documentation](https://sbemimage.readthedocs.io/).

## Materials
* SEM stub gripper tweezers
* Gloves
* ITO-coated coverslip containing post-stained easyIRF sections prepared as described in this wiki.

## Equipment
* Phenom Pharos desktop scanning electron microscope  

Note: To our knowledge, at the time of upload of the VP-CLEM-Kit paper to BioRxiv in 2025, the Phenom Pharos was the only desktop SEM with a field emission gun, making it suitable for imaging subcellular structure in low contrast ultrathin easyIRF sections. The Phenom Pharos is user friendly and suitable for deployment in a standard lab space, making it accessible to light microscopy facilities and low resource settings. However, for electron microscopists using the VP-CLEM-Kit workflow to perform super-resolution volume CLEM in a well resourced EM facility, any floor-standing field emission gun SEM with a suitable backscattered electron detector can be used for imaging, using either a manual procedure for imaging serial sections, or commercial software for array tomography if available on the system, or by controlling array tomography acquisition with SBEMimage through the application programming interface if available.

# Imaging serial easyIRF sections on the Phenom Pharos desktop SEM

## Loading the sample

1. Wearing gloves and using stub gripper tweezers, `insert the stub` into the Phenom Pharos sample holder.

<img width="75" height="92" alt="1  Mount sample" src="https://github.com/user-attachments/assets/9e850306-08ab-479a-b845-afc64fc9ec91"  />

2. Double-click on the `Phenom Pharos User Interface icon` on the desktop to open Phenom Pharos software.

<img width="75" height="92" alt="2  Open Phenon Software" src="https://github.com/user-attachments/assets/abaec2ea-84c0-498a-b8fd-e7d9e137d2f9" />

3. When the door is ready to open, `lift up the lid`.

4.`Insert the sample holder` into the Phenom Pharos stage holder and `close the lid`.

<img width="75" height="92" alt="3  Insert sample holder" src="https://github.com/user-attachments/assets/4481166f-6efc-4161-9e02-a9ac78899a79 "  />

5. The sample will be visible in the microscope optical camera (NavCAM) window.

![4 NAVCam](https://github.com/user-attachments/assets/0d43e8e7-56e1-4cba-b8e0-8edbf22508c8)

6. `Focus on the sections` using the mouse scroll wheel.

7. Double-click on the `SBEMimage icon` on the desktop to open SBEMimage software.

<img width="71" height="81" alt="5 Open SBEMimage software" src="https://github.com/user-attachments/assets/ff6ae32b-3c7b-4d95-8d2b-2f49b93c9d2b" />

8. This will open SBEMimage console and configuration pop up window.

<img width="957" height="511" alt="6 SBEMimage console" src="https://github.com/user-attachments/assets/290a5af6-fc09-4d27-9f49-d5e62ddc0901" />

<img width="265" height="370" alt="6 Configuration box" src="https://github.com/user-attachments/assets/c12d74ee-4a3a-49e1-9dbe-52ff970e9fa7" />

9. Select configuration `tfs.ini` and press `OK`.

<img width="265" height="370" alt="7 Choose configuration " src="https://github.com/user-attachments/assets/761979fa-b460-4a14-a01b-85bf4a3136f7" />                                                                                                               

## Stub overview imaging with the NavCAM optical camera

10. In SBEMimage, select the `Main Controls` tab **1**, and then in the `Stack Acquisition` **2** click the `Settings` button **(3)** and create a folder where images will be saved (under \Users).

![8 Create a save image folder](https://github.com/user-attachments/assets/4c727049-e670-490a-b7a7-fe0b8700bb6e)

11. In the toolbar under the main viewport window, click the `Image stub` button **(4)**. 

12. A pop up window called `Acquire Stub Overview` will appear **(5)**. Perform the following steps;  
    * Check the `LM mode` box. 
    * For `Centre` enter 0 for `X` and 0 for `Y`.
    * For `Grid size` enter 1 for `rows` and 1 for `cols`.
    * For `Magnification` enter 42.
    * Click `Image stub` to start imaging. 

<img width="246" height="347" alt="9 Acquire Stub" src="https://github.com/user-attachments/assets/1b833ee6-5999-447f-992d-d3380049db3a" />

13. The NavCAM image will appear in the viewport **(6)**. Click `OK` to acknowledge the message once the stub overview acquisition is complete **(7)**. 

![10 NavCAM image](https://github.com/user-attachments/assets/3a8e0fd9-4fa5-47bf-8c9c-eef2875018e6)

## Stub overview imaging with the electron beam and the back scattered electron (BSE) detector

14. Navigate to the Phenom Pharos Interface, and click on the **`+`** symbol **(8)**. This will move the stage from the NavCAM to SEM mode.

![11 Phenom Pharos Interface](https://github.com/user-attachments/assets/0f244fa2-1ae2-44c1-80f0-6267c8997d16)

15. Once on the SEM mode **9**, click on the down arrowhead at the top of the Phenom User Interface **(10)**.

![12 SEM mode](https://github.com/user-attachments/assets/69a7c6a6-1f1d-45ac-bd2b-ae9569e9aa6b)

16. Click on the advanced tab **(11)** and enter the password in order to change the detector settings.

![13  Advance tab](https://github.com/user-attachments/assets/13926c1c-e1a0-4f51-bc99-73b058274dbb)

17. Under accelerated voltage, click on custom and enter 3 kV **(12)**, under beam intensity, click on custom and enter 3,9 **(13)**. 

18. For the detector, choose BSD Full **(14)** and for vacuum chose high (0.10Pa) **(15)**. 

![14 KV setting](https://github.com/user-attachments/assets/361fb11c-16c7-4a39-b169-9b636a7d5c1e)

Note: Detector settings used will depend on the sample preparation protocol, the above settings have been tested for easyIRF samples.

19.  Use the buttons in the menu at the bottom lefthand side of the screen to adjust `Magnification`( ~2000 x) **(16)**, adjust the `Focus` **(17)** and `Astigmatism` **(18)**. Then adjust `Brightness and Contrast` **(19)**.

![15 Setting menu bar](https://github.com/user-attachments/assets/3b6af78d-492e-4504-b505-479389cbf208)

20. Toggle back to SBEMimage, and click the `Image stub` button in the toolbar under the main viewport window **[20]**. A pop up window called `Acquire Stub Overview` will appear **(21)**. Perform the following steps:  
    * For `Centre` enter 0 for `X` and 0 for `Y`. **Double check if this is correct on the Phenom**
    * For `Grid size` increase the number of `rows` and `cols` to include all sections on the coverslip, using the NavCAM image as a guide.
    * For `Magnification` enter 450. **Double check if this is correct on the Phenom**   
    * Click `Image stub` to start imaging. The stage will move from NavCAM to SEM mode and the SEM images will be displayed in the viewport **(18)**.
    * Click `OK` to acknowledge the message once the stub overview acquisition is complete **(19)**.

![Picture 5](https://github.com/user-attachments/assets/2589b8d6-0769-4584-9e7d-91f0ee82fc91)

## Importing section and ROI position data from napari-mass to SBEMimage

21. For the sample being imaged, copy the corresponding overview RL/WF image (generated in step 7ii and 7iii of the VP-CLEM-Kit workflow) and the napari-mass json file (generated in step 11 of the VP-CLEM-Kit workflow) into the folder created in the user directory on the Phenom Pharos workstation.
22. In SBEMimage, select the `Array` tab **(20)** and click the `...` box to the right of 'Array data file` **(21)**.

![Picture 6](https://github.com/user-attachments/assets/008548b2-eeaf-4fac-90e8-9f866c401c87)

23. Select and import the napari-mass json file **(22)**.

![Picture 7](https://github.com/user-attachments/assets/5f537383-a15d-43e9-b741-e9ec846aab62)

**Note:** This will generate a template grid for each ROI, allowing grid settings to be customised for each ROI.

![Picture 8](https://github.com/user-attachments/assets/39ad5126-5ff0-44ce-88bf-97c07c32bd67)

24. Click the `...` box to the right of `Array image file` **(23)**. A pop up window called `Import image` will appear. In this window: 
25. Click the `Folder` icon **(24)** to select and import the RL/WF image file corresponding to the sample in the microscope. 
26. Enter the `Name/description` **(25)**.
27. Change the `Transparency` to 50.00 **(26)**. 

28. Click `OK` **(27)**. The RL/WF image will be imported and displayed in the main viewport window **(28)**.

![Picture 9](https://github.com/user-attachments/assets/6146b7a1-9b64-4298-a2cc-c03bb31548cc)

* Rotate the RL/WF image **(28)** until it is aligned to the EM image as follows:
   * Right-click on the RL/WF image **(28)** to open the `Modify images` pop up window **(check if this is correct)**.
   * Select the image name **(29)** in the `Modify images` window.
   * Click `Modify` **(30)**.
   * In the `Import image` window, change the `Rotation` **(31)** and `Flip Y axis` if needed **(32)**.
   * Click `OK` in the `Import image` window **[33]**. 
   * If the imported image does not directly align to the EM, press `CTRL+ALT+left-click` to drag the imported image.  
Note: Keyboard shortcuts can be found by clicking on the **`?`** symbol **(34)** in the toolbar under the main viewport window.

![Picture 10](https://github.com/user-attachments/assets/9cf8fdfe-b699-4385-9b3f-805b0c17d4ff)

**Note:** In the `Image import` window `Pixel size`, `Image centre` and `Rotation` are automatically populated if they are present in the metadata. To ensure these are present in the metadata, save images in a suitable format such as **ome.tif**.

* Once the RL/WF image is aligned to the stub overview EM image **(35)**, click `Create ROI grids` in the `Array` tab of SBEMimage **(36)** to define the ROIs that will be imaged in array tomography mode. 

![Picture 11](https://github.com/user-attachments/assets/96789399-1560-4884-8507-ffa2d248a19e)

## Imaging at medium resolution - 200 pixel size
After ribbon mapping and before imaging regions of interest (ROI) at higher resolution, it might be necessary to map sections at higher resolution , e.g. 200 nm pixel size to visualise appropriate features and also making sure that the ROI placement is accurate.

* Under Main controls button, tile grids, click on the dropdown arrow and select all grid 0 **[35]**
* Click the tiles settings button **[36]** a pop up box for grid 0 acquisition settings will appear **[37]**. Perform the following steps;  
    * Under Size, change the number of rows and columns to cover section ribbons
    * Under Tile size, choose appropriate pixel size **(check on the phenom Pharos what value to recommend)**
    * Under Tile overlap, the recommended is 12% but these needs to be tested for a pixel size
    * Under pixel size enter 200 nm 
    * Under dwell time, should 5 us. 
    * Under bit depth, should 16 bit
    * Click Select grid active and click on save settings for grid 0
Under main controls, click start acquisition **[38]*** 


## Imaging high resolution - 20/10 nm pixel size

* Right click on ROI tile box **[37]**, a pop up box will appear. 
* Perform the following 
    * Change pixel size to 10 nm
    * Under Tile size, choose 3840 x 2400
    * Under Tile overlap, the recommended is 12% but these needs to be tested for a pixel size
    * Under dwell time, should 10 us. 
    * Under bit depth, should 16 bit
    * Click Select grid active and click on save settings for ROI #
    * Right click and select update all ROIs **[ check how to do this] 

* Find a cell to focus on near the ROI, zoom in high to focus sample. Correct astigmatism if needed

*Under Focus tools button, select appropriate ROI. 
    * Make sure all the tiles are selected
    * Under ROI, choose tile 1 and click set
    * Repeat for all the tiles

*Under Main focus button, click start acquisition 


##  NOTES

### Image calibration

The imported array image can be manipulated like regular imported images and moved, rotated and scaled as desired.

_Alternatively_, a landmark calibration can be performed by selecting the 'Image calibration' button. This requires landmarks defined in the array data file, and in the dialog that opens setting corresponding positions using the device stage movement for each corresponding landmark.
ROI settings can be adjusted for each ROI by selecting the 'Set' button **[35]** each corresponding column

### Activating ROI tiles

ROI grid tiles can be activated by selecting the desired Section/ROIs in the table or using the 'Select all' button. The selected ROIs grid tiles can then be activated with the 'Check' button.

###  Imaging

All active ROI grid tiles can be imaged by starting acquisition normally, or alternatively a single grid or tile can be imaged by right-clicking these and selecting Acquire Grid or Acquire Tile.
