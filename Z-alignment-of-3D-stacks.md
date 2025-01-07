# Z Alignment of 3D Stacks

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
   ![import_vstack](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/668a0ca1-c878-4af8-a013-debdecdf172d)

3. **Crop the ROI (if needed)**  
   - Use the rectangle selection tool to select the region of interest (ROI).  
   - Press `Command + Shift + X` (or equivalent on your OS) to crop.  
   ![ex_fullROI_WF](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/3d3560ea-95ac-489d-8da4-0f89f23578bb)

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
   ![trakem2_import](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/4726a0c9-4778-4273-8cc3-29c0e25a8f00)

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
   ![trakem2_link](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/14f8701a-26b1-429e-afea-ca9cce5cc91f)

2. **Transform the Section**  
   - Right-click the image and press `T` (or select **Transform**).  
   - Drag, rotate, or scale the image using the yellow box handles.  
   - Press `Enter` or **Apply Transform** to save changes.  
   ![trakem2_transform](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/39774017-10b0-4b74-9567-6611941f30c9)

3. **Overlay for Reference**  
   - In the **Layers** mode, set the reference image to the red channel and adjust transparency to check alignment.  

4. **Resize the Canvas**  
   - Use **Display > Rescale Display** to adjust the canvas size before saving.  

5. **Save and Export**  
   - Save the project using **File > Save As**.  
   - Export the aligned stack via **Export > Make Flat**.  

---

# Z alignment of 3D stack

Requirements: FIJI with plugins StackReg, "Linear Stack Alignment with SIFT" and TrakEM2 

To perform the alignment in 3D stacks of widefield (WF), super-resolution (SR) or electron microscopy (EM) images, the FIJI plugins StackReg, "Linear Stack Alignment with SIFT" and TrakEM2 will be used. First, download FIJI and the plugins from their respective repositories:

- https://bigwww.epfl.ch/thevenaz/stackreg/
- https://imagej.net/plugins/linear-stack-alignment-with-sift
- https://imagej.net/plugins/trakem2/

This manual is orientative and shows a limited example. For further information or for different cases, we recommend reading the previuous documentation.

In this case we will apply the method to widefield images, but the same steps can be applied to super-resolution or electron microscopy images.

## Automatic alignment with "Stackreg" or "Linear Stack Alignment with SIFT"

Before, performing the alignment manually, the first attempt should be to feed the stack into FIJI and use one of the plugins that automatically do the work for us.

1- Prepare the images to be aligned in one folder. The image names should contain numbers related to the order of the sections

2- Open or drag the folder in FIJI and open it selecting "use virtual stack"

<img width="400" alt="import_vstack" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/668a0ca1-c878-4af8-a013-debdecdf172d">

3- If needed, crop the ROI, by selecting a square in FIJI and pressing command+shift+X

<img width="400" alt="ex_fullROI_WF" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/3d3560ea-95ac-489d-8da4-0f89f23578bb">

### Stackreg

4- Go to a slice that has a clear shape (normally in the middle of the stack) to act as a reference section for the algorithm. It will align the rest of sections with respect to that one

5- Go to **Plugins > Registration > StackReg**

6- Select "Rigid body" (it allows rotations between sections, which is the most common case). If there is no rotation between sections, then select "Translation"

7- Check if the processing was successful

### Linear Stack Alignment with SIFT

4- Go to Plugins --> Registration --> **Linear Stack Alignment with SIFT**

5- Click OK with the default parameters and selecting "Rigid" as expected transformation

6- Check if the processing was successful. If not, try several times again by adjusting the parameters, depending on the size of the image features

## Use of TrakEM2 plugin to align images manually

In some cases, when the automatic algorithms do not perform satisfactorily, some of the sections, or all of them have to be transformed manually with the plugin TrakEM2. Read the documentation for further information.

### Preparation of images

To work with TrakEM2 the image stack has to be in a separate folder.

1. Open the image by dragging the folder in FIJI and choosing virtual stack

2. Make sure the image stack has the correct pixel size in the metadata and has the correct bit depth

    - Click on Properties and insert the correct values
    - [Optional] Set contrast
    - [Optional] Select Image --> Type --> 8-bit format

3. Create a new working folder with the tiff stack

5. Open TrackEM (in FIJI) by clicking File --> New --> TrackEM (--> then choose the folder with the images)

5. Import the stack: right click on the black area, select Import --> Import stack

<img width="400" alt="trakem2_import" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/4726a0c9-4778-4273-8cc3-29c0e25a8f00">

6. To better work with individual sections without affecting others, right click on the image and select "Unlink all"

7. To start aligning them with respect to the first image, on the Option "Layers", select the first image as the red channel and the second as the green channel.

### Automatic alignment with TrakEM2

There si a possibility to do an automatic alignment in TrakEM2, which can be convenient to do prior to the manual alignment. Once the stack is imported, right click on the images and click on Align --> Least squares --> Align layers. The processing is very similat to the "Linear Stack Alignment with SIFT" plugin. Some things that are important to have in mind: 

- Choose a good slice as reference
- Try several transformations and parameters
- Affine normally works well

### Manual alignment with TrakEM2

If after this proces, some slices are not well aligned, we have to transform them one by one.

1. Scroll to the image (we can play with the transparency and see which section we are on by clicking "Layers" to enter the layers mode)

2. On "Patches" mode, untick the chain incon to unlink this image from the other in the stack (always do this for the sections being transformed)

<img width="400" alt="trakem2_link" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/14f8701a-26b1-429e-afea-ca9cce5cc91f">

- Alternatively, you can right-click on the image --> Link --> Unlink all

3. Right click on image 

4. Press T (or select "transform")
    - Use the central line to rotate and simply drag the image by clicking in the outside to move it. You can scale it by clicking on the external yellow box and transforming it
    - Once the transformation is completed, press enter or "Apply transform".

<img width="400" alt="trakem2_transform" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/39774017-10b0-4b74-9567-6611941f30c9">

5. In the layer mode, on the left bar, where the sections are, right click on the section and select the reference image as the red channel and play with the transparencies (you can choose any image to have as reference)
    - Note that the moving image is the green, and the red is the reference, you can use any as a reference

6. When the image do not fit the screen properly or before saving the project, click on "Display" --> reescale display to reescale display (to enlarge the canvas and to shrink the canvas before saving)

7. You can save different versions of the project in "save as"

8. Once all the sections are correcly transformed and aligned, export the stack in Export --> Make flat