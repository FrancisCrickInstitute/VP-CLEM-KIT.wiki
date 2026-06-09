This guide explains how to align stacks of images acquired from widefield fluorescence (WF) and single molecule localisation microscopy (SMLM) modalities using FIJI plugins like **StackReg**, **Linear Stack Alignment with SIFT**, and **TrakEM2**. Image stacks can be aligned automatically or manually or sometimes a combination of both. First try to align the stacks automatically using either **StackReg**, **Linear Stack Alignment with SIFT**, or **TrakEM2**. If the results are unsatisfactory or need finer adjustments, TrakEM2 allows stacks to be manually aligned.

This guide provides a step-by-step example using WF images, but the same process applies to SMLM and EM images. For more challenging cases, consult the plugin documentation.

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
  - **File > Save as > tif**. 
 
### Aligning with StackReg

  - Navigate to **Plugins > Registration > StackReg**.  
  - Select **Rigid Body** as the transformation method (allows rotations). If no rotations are expected, select **Translation**.  
  - Run the algorithm and verify the results. 
  - Save results as tif file

### Aligning with Linear Stack Alignment with SIFT**

1. Navigate to **Plugins > Registration > Linear Stack Alignment with SIFT**.  
2. Keep the default parameters and choose **Rigid** as the expected transformation.  
3. Check the alignment results. If unsatisfactory, tweak the parameters and re-run.
4. Save results as tif file.


### Aligning with TrakEM2

1. **Organize the stack**  
   - Create a new folder containing the image stack.  
   - Open it in FIJI as a **virtual stack**.  

2. **Check metadata**  
   - Ensure the pixel size and bit depth are correct by navigating to **Image > Properties**.  
   - Optionally, adjust the contrast and convert the image to **8-bit** format via **Image > Type > 8-bit**.  

3. **Open TrakEM2**  
   - Go to **File > New > TrakEM2 (blank)** and select the folder containing the image stack.  

4. **Import the stack**  
   - Right-click on the black canvas and select **Import > Import Stack**.  

<img width="500" alt="trakem2_import" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/4726a0c9-4778-4273-8cc3-29c0e25a8f00">
  
5. After importing the stack, right-click on the canvas and select **Align > Least Squares > Align Layers**. 
6. Choose the range of slices to process (first, reference and last). It is important to choose a good reference slice for alignment. 
7. Experiment with different transformations (e.g., **Affine** or **Rigid**) and parameters. We recomend starting with affine for expected transformation and rigid for desired transformation. If automatic alignment does not provide satisfactory results, manually align images using the protocol below.
---

## Manual Alignment with TrakEM2

If automatic alignment doesn't provide satisfactory results, you can manually align images using TrakEM2 using landmarks or moving sections on top of one another. It is also possible to combine results obtained with automatic alignment with TrakEM2 with manual steps for finer adjustments.  

8.  After importing stacks in step 4,  **Unlink sections**  
   - To independently transform sections, in the **Patches** mode, unlink sections by unchecking the chain symbol below the thumbnail on the left hand side or right-click and select **Link > Unlink All**.

For sections requiring manual adjustments:  

9. **Align individual sections with landmarks** 
  - Right-click on the workspace and select **Align > Align Layers with landmarks**. 
  - In the layers mode, navigate to the sections to be transformed/aligned and add the same landmark in each of the sections. A good starting point is four landmarks in per section.

10. Or **Adjust individual sections by moving sections**  
   - Scroll to the image you want to transform/align (e.g section 2).  
  
<img width="300" alt="trakem2_link" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/14f8701a-26b1-429e-afea-ca9cce5cc91f">

2. **Transform the section**  
   - Click on Layers.
   - Right click on the section above it (e.g section1)and set channel as green.
   - Right-click the image and press `T` (or select **Transform**).  
   - Drag the red channel to align to the green channel. It may be necessary to rotate the image to align it using the rotation tool (circle with the line). As last resort if the images still do not align, the yellow box handles can be used to scale the image.  
   - Press `Enter` or **Apply Transform** to save changes.  
<img width="500" alt="trakem2_transform" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/39774017-10b0-4b74-9567-6611941f30c9">

3. **Overlay for reference**  
   - In the **Layers** mode, set the reference image to the red channel and adjust transparency to check alignment.  

4. **Resize the Canvas**  
   - Use **Display > Rescale Display** to adjust the canvas size before saving.  

5. **Save and Export**  
   - Save the project using **File > Save As**.  
   - Export the aligned stack via **Export > Make Flat**.  
