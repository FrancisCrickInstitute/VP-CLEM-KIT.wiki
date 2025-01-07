This guide explains how to align 3D stacks of widefield (WF), super-resolution (SR), or electron microscopy (EM) images using FIJI plugins like **StackReg**, **Linear Stack Alignment with SIFT**, and **TrakEM2**.

## Requirements

Make sure you have the following software and plugins installed:  
- [[FIJI](https://imagej.net/software/fiji/)](https://imagej.net/software/fiji/)  
- [[StackReg plugin](https://bigwww.epfl.ch/thevenaz/stackreg/)](https://bigwww.epfl.ch/thevenaz/stackreg/)  
- [[Linear Stack Alignment with SIFT plugin](https://imagej.net/plugins/linear-stack-alignment-with-sift)](https://imagej.net/plugins/linear-stack-alignment-with-sift)  
- [[TrakEM2 plugin](https://imagej.net/plugins/trakem2/)](https://imagej.net/plugins/trakem2/)  

This guide provides a step-by-step example using widefield images, but the same process applies to SR or EM images. For more advanced cases, consult the previous documentation.

---

## Automatic Alignment with StackReg or Linear Stack Alignment with SIFT

### Steps for Automatic Alignment

1. **Prepare Images**  
   Organize the images into a single folder. The file names should include numbers indicating the order of the sections.  

2. **Open Images in FIJI**  
   Drag the folder into FIJI, or open it using **File > Import > Virtual Stack**.  
<img width="500" alt="import_vstack" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/668a0ca1-c878-4af8-a013-debdecdf172d">

3. **Crop the ROI (if needed)**  
   - Use the rectangle selection tool to select the region of interest (ROI).  
   - Press `Command + Shift + X` (or equivalent on your OS) to crop.  
<img width="400" alt="ex_fullROI_WF" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/3d3560ea-95ac-489d-8da4-0f89f23578bb">

### Aligning with StackReg

1. Navigate to **Plugins > Registration > StackReg**.  
2. Select **Rigid Body** as the transformation method (allows rotations). If no rotations are expected, select **Translation**.  
3. Run the algorithm and verify the results.  

### Aligning with Linear Stack Alignment with SIFT

1. Navigate to **Plugins > Registration > Linear Stack Alignment with SIFT**.  
2. Keep the default parameters and choose **Rigid** as the expected transformation.  
3. Check the alignment results. If unsatisfactory, tweak the parameters and re-run.

---

## Manual Alignment with TrakEM2

If automatic alignment doesn't provide satisfactory results, you can manually align images using TrakEM2.  

### Preparation

1. **Organize the Stack**  
   - Create a new folder containing the image stack.  
   - Open it in FIJI as a **virtual stack**.  

2. **Check Metadata**  
   - Ensure the pixel size and bit depth are correct by navigating to **Image > Properties**.  
   - Optionally, adjust the contrast and convert the image to **8-bit** format via **Image > Type > 8-bit**.  

3. **Open TrakEM2**  
   - Go to **File > New > TrakEM2 (blank)** and select the folder with the stack.  

4. **Import the Stack**  
   - Right-click in the workspace and choose **Import > Import Stack**.  

<img width="500" alt="trakem2_import" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/4726a0c9-4778-4273-8cc3-29c0e25a8f00">


5. **Unlink Sections**  
   - To independently transform sections, right-click on the image and select **Link > Unlink All**.

---

### Automatic Alignment in TrakEM2

TrakEM2 also allows automatic alignment, which can be helpful before manual adjustments:  
1. After importing the stack, right-click on the workspace and select **Align > Least Squares > Align Layers**.  
2. Experiment with different transformations (e.g., **Affine** or **Rigid**) and parameters.  
3. Choose a good reference slice for alignment.  

---

### Manual Alignment in TrakEM2

For sections requiring manual adjustments:  

1. **Adjust Individual Sections**  
   - Scroll to the image you want to transform.  
   - In **Patches** mode, unlink the section by unchecking the chain icon or selecting **Link > Unlink All**.  
<img width="300" alt="trakem2_link" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/14f8701a-26b1-429e-afea-ca9cce5cc91f">

2. **Transform the Section**  
   - Right-click the image and press `T` (or select **Transform**).  
   - Drag, rotate, or scale the image using the yellow box handles.  
   - Press `Enter` or **Apply Transform** to save changes.  
<img width="500" alt="trakem2_transform" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/39774017-10b0-4b74-9567-6611941f30c9">

3. **Overlay for Reference**  
   - In the **Layers** mode, set the reference image to the red channel and adjust transparency to check alignment.  

4. **Resize the Canvas**  
   - Use **Display > Rescale Display** to adjust the canvas size before saving.  

5. **Save and Export**  
   - Save the project using **File > Save As**.  
   - Export the aligned stack via **Export > Make Flat**.  
