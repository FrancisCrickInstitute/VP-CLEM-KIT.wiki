## Requirements  

To follow this guide, ensure you have:  

- **FIJI** software with the **TrakEM2** plugin. You can download it from [ImageJ Plugins](https://imagej.net/plugins/trakem2/).  

For this guide, we will use the **EM04788_02_substrate_02_section7** dataset, imaged with the **Phenom Pharos** at a pixel size of **20 nm**. This guide offers a general reference with a limited example. For more complex cases, refer to the full documentation.  

## Stitching the Tiles  

### 1. Preparing the Images  

1. **Organize Files**:  
   - Create a separate folder for each section to be stitched.  
   - Copy the corresponding tiles into the folder.  

2. **Open TrakEM2 in FIJI**:  
   - Navigate to **File > New > TrakEM2 (blank)**.  
   - In the dialog box that appears, select the folder containing the tiles.  

### 2. Importing Images into TrakEM2  

1. **Load and Adjust Images**:  
   - Open all images and adjust their contrast if necessary.  
   - If all images were captured with the same parameters, they should have uniform contrast and display levels.  

2. **Import Images**:  
   - Right-click on the black workspace and select **Import > Image**.  
   - Repeat this step for all required tiles.  
   - Alternatively, drag and drop the files into the TrakEM2 canvas.  

3. **Adjust Canvas Size (If Needed)**:  
   - Right-click on the black area and select **Display > Autoresize canvas/LayerSet**.  

4. **Arrange the Tiles**:  
   - Drag the images into position.  
   - If two images overlap, clicking on an area will prompt a dialog to select which image to move.  

💡 **Tip**: After resizing the canvas, use the **-** and **+** keys to zoom out and in. The full image is represented as a **red rectangle** in the navigator panel (bottom left).  

   <img width="800" alt="TrakEM2 to stitch tiles" src="https://github.com/user-attachments/assets/69aeff4e-53a5-4a89-98fc-ae71c615b780" />


### 3. Finalizing the Stitching  

1. **Fine-Tune Tile Positions**  
   - Adjust the tile positions for a seamless stitch.  
   - If two images overlap, click on one and press **Space** to decrease its opacity—this helps with precise alignment.  

   <img width="800" alt="TrakEM2 to stitch tiles aligned" src="https://github.com/user-attachments/assets/f8036d25-28eb-4463-a9db-200977ff1606" />

2. **Resize the Canvas (Optional)**  
   - Resize the canvas again if necessary to ensure a clean, well-fitted final image.  

3. **Export the Stitched Image**  
   - Right-click on the canvas and select **Export > Make Flat** to generate the final stitched image.  

## FAQ  

### Adjusting Contrast for All Open Images  

Use the following **FIJI macro** to modify contrast, convert images to **8-bit**, and invert them automatically:  

```javascript
// Macro to set contrast, convert to 8-bit, and invert all open images

// Define manual intensity range
minLevel = 33700; // Replace with desired min intensity
maxLevel = 34200; // Replace with desired max intensity

// Get list of all open images
imageIDs = getList("image.titles");

// Check if any images are open
if (imageIDs.length == 0) {
    print("No images are currently open.");
    exit();
}

// Loop through each image and apply changes
for (i = 0; i < imageIDs.length; i++) {
    imageName = imageIDs[i];
    selectWindow(imageName);
    
    // Apply contrast adjustment
    setMinAndMax(minLevel, maxLevel);
    run("8-bit");
    run("Invert");
}
