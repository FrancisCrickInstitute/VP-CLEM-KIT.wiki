This guide explains how to align stacks of images acquired from widefield fluorescence (WF) and single molecule localisation microscopy (SMLM) modalities using FIJI plugins like **StackReg**, **Linear Stack Alignment with SIFT**, and **TrakEM2**. Image stacks can be aligned automatically or manually or sometimes a combination of both. First try to align the stacks automatically using either **StackReg**, **Linear Stack Alignment with SIFT**, or **TrakEM2**. If the results are unsatisfactory or need finer adjustments, TrakEM2 also allows manual alignnment.

This guide provides a step-by-step example using WF images, but the same process applies to SMLM and EM images. For more challenging cases, consult the plugin documentation [here](https://syn.mrc-lmb.cam.ac.uk/acardona/INI-2008-2011/trakem2_manual.html).

## Requirements

Make sure you have the following software and plugins installed:  
- [FIJI](https://imagej.net/software/fiji/)  
- [StackReg plugin](https://bigwww.epfl.ch/thevenaz/stackreg/)
- [Linear Stack Alignment with SIFT plugin](https://imagej.net/plugins/linear-stack-alignment-with-sift)
- [TrakEM2 plugin](https://imagej.net/plugins/trakem2/)

## Automatic alignment with StackReg or Linear Stack Alignment with SIFT or TrakEM2

1. **Prepare images**  
  - Organise the images into a single folder. The file names should include numbers indicating the order of the sections.  

2. **Open images in FIJI**  
  - Drag the folder into FIJI, or open it using **File > Import > Virtual Stack**.  
<img width="500" alt="import_vstack" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/668a0ca1-c878-4af8-a013-debdecdf172d">

3.  **Check metadata**  
   - Ensure the pixel size and bit depth are correct by navigating to **Image > Properties**.  
   - Optionally, adjust the contrast and convert the image to **8-bit** format via **Image > Type > 8-bit**.

4. **Crop the ROI (Optional)**  
  - Use the rectangle selection tool to select the region of interest (ROI).  
  - Press `Command + Shift + X` (or equivalent on your OS) to crop.  
<img width="400" alt="ex_fullROI_WF" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/3d3560ea-95ac-489d-8da4-0f89f23578bb">

5. **Save stack**  
  - **File > Save as > Filename.tif**. 
 
6. **Aligning the stack**

We have tested three ways of aligning the images automatically, only choose one, or try others if the results were not satisfactory. 

_**With StackReg**_

  - Navigate to **Plugins > Registration > StackReg**.  
  - Select **Rigid Body** as the transformation method (allows rotations). If no rotations are expected, select **Translation**.  
  - Run the algorithm and verify the results. 
  - Save results as tif file.

_**With Linear Stack Alignment with SIFT**_

 - Navigate to **Plugins > Registration > Linear Stack Alignment with SIFT**.  
 - Keep the default parameters and choose **Rigid** as the expected transformation.  
 - Check the alignment results. If unsatisfactory, tweak the parameters and or transformation method and re-run.
 - Save results as tif file.

_**With TrakEM2**_

 - Create a new folder containing the image stack saved in step 5.    
 - Navigate to **File > New > TrakEM2 (blank)** and select the folder containing the image stack.    
 - Right-click on the black canvas and select **Import > Import Stack**.  

<img width="500" alt="trakem2_import" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/4726a0c9-4778-4273-8cc3-29c0e25a8f00">
  
 - Check that the default parameters are correct, and if so accept them.

<img width="339" height="225" alt="accept default settings" src="https://github.com/user-attachments/assets/02eb4008-1e3b-404b-b231-f2377dff6055" />

**Note:** It is important to save the TrakEM project in each step in case you have to go back to the previous step as there is no undo buttom. To do this **right-click on the canvas > Project > Save as**.

 - Right-click on the canvas and select **Align > Align Layers**. 
<img width="1008" height="929" alt="align" src="https://github.com/user-attachments/assets/58866a74-985a-48d4-af94-df8cc3966346" />

 - A pop up box will open, under mode choose **Least Squares (linear feature correspondences)**.
 - Select the **range of slices to process** (first, reference and last). It is important to choose a good reference slice for alignment. 

<img width="500" alt="Align_layers" src="https://github.com/user-attachments/assets/90a97879-5c0c-4ac1-960f-cdc2a9706119" />

 - On the next pop up box, accept the default parameters.

<img width="333" height="433" alt="accept default settings2" src="https://github.com/user-attachments/assets/1c830cea-d242-40ab-9aba-7dfb076998f9" />

 - Experiment with different transformations (e.g., **Affine** or **Rigid**) and parameters. We recomend starting with **affine for expected transformation** and **rigid for desired transformation**. 

<img width="314" height="375" alt="affine" src="https://github.com/user-attachments/assets/095ea658-88ae-4673-82a9-e72b2bb513d8" />

<img width="285" height="231" alt="rigid" src="https://github.com/user-attachments/assets/4bf8202f-3934-4b56-820b-3e363ed4ceec" />

 - Check the results, if they are satisfactory, resize the canvas before saving the results. To do this, **right click > Display > Autoresize canvas/layerset**. 

 - Export the aligned stack via **right click > Export > Make Flat**. Choose **8 bit** for image type,  and a **start and end slice** to export (e.g 1-37).

**Note:** If the automatic alignment does not provide satisfactory results, manually align images using the protocol below. If the automated alignment resulted in some sections aligned but others not aligned, for example **section 1-10** is aligned, **11-30** is aligned and **31-37** is aligned, use the **landmark alignment** to add landmarks on section 10 and 11 so that section 1 - 30 can be aligned and do the same for section 30 and 31.

---

## Manual Alignment with TrakEM2

There are two ways to manually align images in a stack, landmarks and layer overlays. It is also possible to combine results obtained with automatic alignment with manual steps on TrackEM for finer adjustments. 

 - After importing image stacks as described above,  **Unlink sections**. 
   - To independently transform sections, in the **Patches** mode, unlink sections by unchecking the chain symbol below the thumbnail on the left hand side or right-click and select **Link > Unlink All**.

_**Align with landmarks**_

 - Right-click on the canvas and select **Align > Align Layers manually with landmarks**. 

<img width="500" alt="landmarks" src="https://github.com/user-attachments/assets/664ce1f4-3b0c-4b53-9b0f-29f476c61fcf" />

 - Add landmarks on each of the section to be transormed. A good starting point is **four landmarks** per section. For example, navigate to **section 1 and add 4 landmarks**, then use the navigation bar at the **bottom left hand corner** to move to the next section to add the same 4 landmarks. Continue to do this until the landmarks are added to all the sections to be transformed.
 - Press **enter** to choose the transormation method and play with different **transformation methods**.

<img width="500" alt="landmarks2" src="https://github.com/user-attachments/assets/a298d085-0942-4fdb-ad2e-56132f942f71" />

 - Asess the results, if satiesfactory export aligned stack as decribed above.

For more information on how to align layers with landmarks, please see details [here](https://syn.mrc-lmb.cam.ac.uk/acardona/INI-2008-2011/trakem2_manual.html#landmarks). 

_**Align with layer overlays**_

 - **Unlink sections** as described above.
 - Click on **layers** and **scroll to the image you want to transform/align** (e.g section 2). This will be assigned a **green colour**. 
 - **Right-click on the section above it** (e.g section1)and **set channel as red**.

<img width="824" height="845" alt="assign colours" src="https://github.com/user-attachments/assets/7cc8d1f0-fe29-4b83-9385-5439881bd440" />

 - Check if the sections are aligned, if not **right-click** the image and press `T` (or select **Transform**). A rotation and resizing tool (yellow box) will appear.

<img width="943" height="945" alt="transorm" src="https://github.com/user-attachments/assets/f0492997-8b8e-41ff-a64a-c438c32e9f4b" />

 - Drag the **green channel image** over the **red channel**. 
   - If the image does not overlay properly, it may be necessary to **rotate** the image to align it using the **rotation tool** (circle with the line). 
   - As last resort if the images still do not align, the **yellow box handles** can be used to scale the image.  
 - Press **Enter** or **right click and apply transform**. Choose either to **apply the transformation to this section** or **propagate them to the last section**.

 - Use the **mouse wheel** to move to the **next section**. 
 - Align **section 3** (now green channel) to **section 2** (now red channel) as previously described.
 - Repeat the **two steps** above until all sections are aligned. 

💡 **Tip**: Press **space** to change opacity/transparency to check the alignment.  

- Once all the sections are aligned, **resize the canvas and export the stack** as previously described above.

For more information on how to align layers with layer overlays, please see details [here](https://www.youtube.com/watch?v=kUyXQRcKWOk&t=268s).
