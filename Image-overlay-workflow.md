To overlay 3D stacks (e.g., WF, SR, or EM), the **BigWarp** plugin in FIJI is used. Below is an example workflow for overlaying super-resolution and electron microscopy images. The same steps can be applied to other image types.

Make sure you have the following software and plugins installed:  
- [FIJI](https://imagej.net/software/fiji/)
- [BigWarp plugin](https://imagej.net/plugins/bigwarp) 

In this case we will apply the method to the overlay between super-resolution and electron microscopy images, but the same steps can be applied to any other pair of images.

# Prepare SMLM images for transformation

1. **Adjust Contrast and Bit Depth**:

To have enough contrast in the overlaid images, we need comparable contrast in the images to overlay. For that reason, we first set the bit depth and contrast of the SR image.

  - Open the folder as a virtual stack (see Z-alignment guide).
  - Navigate to Image > Adjust > Brightness/Contrast and adjust the contrast (e.g., set the maximum to 0.5). Ensure the brightest pixel of interest is not saturated (i.e. is below the maximum value).

<img width="400" alt="fiji_maxvalue" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/c6a98624-7821-4590-b5a1-a31ac09c60b8">

2.	Convert the image to 8-bit via **Image > Type > 8-bit**. If higher bit depth is needed, select 16-bit. We usually keep the WF image at 16 bits to refine the contrast better and because it has a smaller number of pixels and is therefore lighter.
3.	Duplicate and create new stack, from now on work with this stack

4. **Optional: Filter Background**:
At this point, we can we can improve the SR image with a simple background subtraction. 

* Measure the mean intensity of background features (e.g., dust artifacts).
* Select ROI and navigate to **Analyze > Measure** to store the mean value.

<img width="400" alt="mean_background" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/2d93ee28-1b3a-45f0-a6ea-139a90a440a8">

* You can then subtract the background via **Process > Math > Subtract** and input the measured value. Be cautious to avoid signal loss.

<img width="400" alt="fiji_background_substracted" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/6aaa7650-6da5-4837-843c-2901cdf2e92d">

# Transform Images with BigWarp

Once the contrast is set in both images, we can transform them. 

1. Open the SR and EM images.
2. Navigate to **Plugins > Big Data Viewer > BigWarp**.
3. Set the SR image as the moving image and the EM image as the target.

## BigWarp Process

BigWarp needs all the functionalities of a mouse, therefore it is convenient to use a mouse instead of a trackpad for this process. You can find the controls and shortcuts [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#bigwarp-controls).

1. Identify a feature recognizable in both images.
2. Press **Space** to enter landmark mode.
3. Click the feature in the SR image to create a landmark and find the same feature in the EM image.
4. Repeat until 4 or more landmarks are set. If you are working with 3D data, add 4 landmarks on each section throughout the 3D stack.
5. Press **T** and **F** to transform and overlay the images. 
6. Under **settings > BigWarp options**, choose **affine transformation**. This has been tested and works better for arrays of sections.

<img width="1506" alt="Screenshot 2024-06-17 at 17 36 18" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/e036b1d2-441e-44c1-8dd9-b5393bf69dda">

7. Save landmarks via **File > Export landmarks**.
8. Export the aligned image via **File > Export Moving Image**.

<img width="300" alt="bigwarp_export" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/02594ea6-de72-43c7-9860-d7b6a1563421">

### Notes:

- Landmarks can be adjusted by dragging in landmark mode or deleted via right-click on the mouse.
- Typically, 4–5 landmarks suffice; excessive landmarks may introduce artifacts.

### Apply landmarks to several images

When overlaying two stacks that are already aligned, the landmarks for the transformation of two images can be stored and applied sequentially to all sections of the stack.

1. Save landmarks after aligning one section via **File > Export Landmarks**.
2. For other sections, import landmarks via **File > Import Landmarks** after the images are opened with BigWarp.
3. Transform and export the new image, you can press **T** and **F** to check that they are correct.

# Overlay LM images onto EM images

Once the images are transformed, we are ready to overlay/merge them. There are two ways to do this, using Overlay Image or Merge channels.

1. **Using "Overlay Image":**
   - Open the two images.
   - Navigate to **Image > Overlay > Add Image**.
   - Set opacity (e.g., 50%) and choose "zero transparent".
   - Save the overlay as tif.

2. **Using Merge Channels (Recommended):**
   - Open both images.
   - Navigate to **Image > Color > Merge Channels**.
   - Assign channels to different colors.
   - Save the overlay as tif.

# FAQ


## BigWarp Controls

- **Right click**: rotate
- **Left click**: move
- **Command + Scroll**: zoom
- **Space**: toggle landmark mode
- **T**: transform
- **F**: fuse mode (shows overlay in real-time)

## Overlay order 

Normally we want to align the highest resolution measurement in the first step (for instance, if we want to align EM and WF, the highest resolution is EM). Then we use BigWarp to transform the lower resolution sections (in this case, the WF) to overlap with the higher resolution (EM).

Then, when they are overlaid, as the EM is aligned, and the WF is overlaid to the EM, it will be overlaid too.

## Scaling Lower Resolution Images

Before overlaying images of different resolutions, it is crucial to ensure that the lower resolution image is scaled to match the higher resolution image. In FIJI, this can be done as follows:

1. Open both the high-resolution and low-resolution images in FIJI.
1. Check the pixel size of each image by navigating to **Image > Properties**.
1. Calculate the scaling factor required to match the pixel size of the higher resolution image.
1. Resize the lower-resolution image by selecting **Image > Scale**, entering the scaling factor, and ensuring the option 'None' is selected to avoid interpolation and display the true pixelation of the image.
1. Save the scaled image and proceed with the overlay steps as described above.

## Overlaying difficult images

When overlaying unknown structures from super-resolution microscopy onto electron microscopy images, the process can be challenging if the structure of interest is ambiguous. To achieve an accurate overlay, a stepwise approach can be used:

1. First, overlay the widefield image of the cell onto the EM image. This step is generally easier because the cell membrane structure, which is more recognizable, provides a clear reference point.
1. Next, overlay the super-resolution image onto the previously aligned widefield image.
1. Before closing BigWarp, save the landmarks from this intermediate alignment.
1. Then, open the EM and SRM images directly, and import the saved landmarks. These landmarks should roughly align the structures to their correct positions.
1. Finally, refine the landmarks further to ensure a seamless overlay of the images.