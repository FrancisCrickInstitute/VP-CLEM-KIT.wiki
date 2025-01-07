## Overlay Images Using BigWarp

To overlay 3D stacks (e.g., WF, SR, or EM), the **BigWarp** plugin in FIJI is used. Below is an example workflow for overlaying super-resolution and electron microscopy images. The same steps can be applied to other image types.

### Prepare SR Images

1. **Adjust Contrast and Bit Depth**:
   - Open the folder as a virtual stack (see Z-alignment guide).
   - Navigate to **Image > Adjust > Brightness/Contrast** and adjust the contrast (e.g., set the maximum to 0.5).
   - Ensure the brightest pixel of interest is not saturated.
   - Convert the image to 8-bit via **Image > Type > 8-bit**. If higher bit depth is needed, select 16-bit.

2. **Optional: Filter Background**:
   - Measure the mean intensity of background features (e.g., dust artifacts).
     - Select ROI and navigate to **Analyze > Measure** to store the mean value.
   - Subtract the background via **Process > Math > Subtract** and input the measured value. Be cautious to avoid signal loss.

3. Work with the processed stack for alignment.

### Transform Images with BigWarp

1. Open the SR and EM images.
2. Navigate to **Plugins > Big Data Viewer > BigWarp**.
3. Set the SR image as the moving image and the EM image as the target.

#### BigWarp Controls

- **Right click**: rotate
- **Left click**: move
- **Command + Scroll**: zoom
- **Space**: toggle landmark mode
- **T**: transform
- **F**: fuse mode (shows overlay in real-time)

### BigWarp Process

1. Identify a feature recognizable in both images.
2. Press **Space** to enter landmark mode.
3. Click the feature in the SR image to create a landmark.
4. Exit landmark mode and find the same feature in the EM image.
5. Repeat until 4 or more landmarks are set.
6. Press **T** and **F** to transform and overlay the images.
7. Export the aligned image via **File > Export Moving Image**.

### Notes:

- Landmarks can be adjusted by dragging in landmark mode or deleted via right-click.
- Typically, 4–5 landmarks suffice; excessive landmarks may introduce artifacts.

### Apply Landmarks to Multiple Images

1. Save landmarks after aligning one section via **File > Export Landmarks**.
2. For other sections, import landmarks via **File > Import Landmarks**.
3. Transform and export the new image.

---

## Overlay Images in FIJI

1. **Using "Overlay Image":**
   - Open the two images.
   - Navigate to **Image > Overlay > Add Image**.
   - Set opacity (e.g., 50%) and choose "zero transparent".

2. **Using Merge Channels (Recommended):**
   - Open both images.
   - Navigate to **Image > Color > Merge Channels**.
   - Assign channels to different colors.

---

## Overlay Order

Start by aligning the highest resolution image first (e.g., EM). Transform lower-resolution images (e.g., WF) to match the higher resolution. Overlay these to ensure alignment consistency.

# Overlay images

Requirements: FIJI and plugin BigWarp 

To perform the overlay of 3D stacks two by two between widefield (WF), super-resolution (SR) or electron microscopy (EM) images, the FIJI plugin BigWarp will be used. First, download FIJI and the plugin from their:

- https://imagej.net/plugins/bigwarp/

This manual is orientative and shows a limited example. For further information or for different cases, we recommend looking the previuous documentation.

In this case we will apply the method to the overlay between super-resolution and electron microscopy images, but the same steps can be applied to any other pair of images.

## Prepare SR images

To have enough contrast in the overlayed images, we need comparable contrast in the images to overlay. For that reason, we first set the bit depth and contrast of the SR image.

1.	Open the folder as virtual stack as explained in the Z-alignement
2.	Click on Image --> Adjust --> Brightness/Contrast and set the right contrast (typically bringing max to 0.5, but may change for different measurements)
    - Make sure the brightest pixel of interest is not salurated (i.e. is bellow the maximum value)

<img width="400" alt="fiji_maxvalue" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/c6a98624-7821-4590-b5a1-a31ac09c60b8">

3.	Set image to 8 bit by clicking Image --> Type --> 8-bit.
    - If there is need of more bit depth, then, it can be set to 16-bit. We usually keep the WF image at 16 bits to refine the contrast better and because it has a smaller number of pixels and is therefore lighter.
4.	Duplicate and create new stack
5.	Work with this stack

#### (Optional) Filtering:
At this point, we can we can improve the SR image with a simple background substraction. 

1. Measure the mean intensity of background features that want to be elliminated. In this case the ring artifacts created by dust in camera
    - Select ROI
    - Click on Analize --> Measure 
    - Store the Mean value (in this case 17.3)

<img width="400" alt="mean_background" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/2d93ee28-1b3a-45f0-a6ea-139a90a440a8">

2. Subtract the maximum value of the ring around the dust in the camera using processing subtract
    - Click on Process --> Math --> Subtract
    - Subtract 17.3 (in the example)
    - Note that subtraction of higher values may result in loss of relevant signal

<img width="400" alt="fiji_background_substracted" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/6aaa7650-6da5-4837-843c-2901cdf2e92d">

## Transform images with landmarks in BigWarp

Once the contrast is set in both images, we can transform them. 

1. Open the two slices to transform (both SR and EM)
2. Open BigWarp plugin (Plugins --> Big Data Viewer --> BigWarp)
3. Select the SR image as the moving image and EM as target

The basic controls of the plugin that are necesary for this task are:

- Right click: rotate
- Left click: move
- command+scroll: zoom
- Space: landmark mode
- T: transform
- F: fuse mode (to show the overlay on the fly)

Is normally better to transform the SR into the EM because there is more transparent area that allow proper visualization.

### BigWarp process

BigWarp need all the functionalities of the mouse, therefore it is convenient to use a mouse instead of a trackpad for this process.

1. On the SR image, look for a region/feature which is also recognisable on the EM image
2. Press space to go to landmark mode
3. Click on the feature on the SR image, a landmark will appear
4. (If needed) Exit lanmark mode (press space again) and look for the same feature in the EM image
5. Click on the feature on the EM image
6. Repeat the process until 4 or more landmarks are set
7. Having selected the EM image, press **T** and **F** keys to transform and overlay the image

<img width="1506" alt="Screenshot 2024-06-17 at 17 36 18" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/e036b1d2-441e-44c1-8dd9-b5393bf69dda">

8. If the overlay is satisfactory, export the image in File --> "Export moving image" and select Target resolution. This will generate a new image ready to be ovelap with the EM 

<img width="300" alt="bigwarp_export" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/02594ea6-de72-43c7-9860-d7b6a1563421">

9. Save the image
10. If the overlay is not satisfactory, repeat the process, add or subtract landmarks until a proper overlay is found

Notes: 
- Any landmark can be moved by cliking and dragging it in landmark mode
- If a landmark is not valid can be deleted in the landmark table by right click --> delete
- Normally 4 or 5 landmarks are enough to generate a proper transformation, a high number of landmarks may induce artifacts

### Apply landmarks for several images

When overlaying two stacks that are already aligned, the landmarks for the transformation of two images can be stored and applied sequentially to all the sections of the stack.

1. Do the process with the desired section
2. Before saving the image, save landmarks in File --> Export landmarks
3. After completing one section, open another one (SR and EM images) and select File --> Import landmarks
4. The landmarks will appear, press **T** and **F** to check that they are correct, and export the moving image 

## Overlay images in FIJI

Once the images are transformed, we are ready to overlay them.

1. The first option is to use the function "Overlay image" in Fiji. 

    - Open the two images to overlay. Select the base image and click on Image --> Overlay --> Add image.
    - Select opacity 50% (or other value) and select "zero transparent"

2. The second option (recommended) is to include the two images in two image layers.

    - Open the two images to overlay. Click on Image --> Color --> Merge channels
    - Add the desired channels in the different colors

## Overlay order

Normally we want to align the highest resolution measurement in first place (for instance, if we want to align EM and WF, the highest resolution is EM). Then we use BigWarp to transform the lower resolution sections (in this case, the WF) to overlap with the higher resolution (EM).

Then, when they are overlayed, as the EM is aligned, and the WF is overlayed to the EM, it will be overlayed too.