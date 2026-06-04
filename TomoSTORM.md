# Build the tomoSTORM light microscope

## General introduction to the _openFrame_ system

The tomoSTORM protocol used in this pipeline has been implemented on a low-cost, modular, and robust microscope system called the [_openFrame_](https://www.imperial.ac.uk/photonics/research/biophotonics/instruments--software/fluorescence-microscopy/openframe/).  

More details can be found in the [_openFrame_ publication](https://onlinelibrary.wiley.com/doi/full/10.1111/jmi.13219).

The _openFrame_ is constructed using modular stackable connecting layers. These layers have dove-tail connections and screwable locking clamps to attach the stacked layers together in position. Research groups can build their own _openFrame_ using the latest CAD files and resources available [here](https://github.com/ImperialCollegeLondon/openFrame).  

Guidance on the assembly of a generic _openFrame_ is provided in the following video: [Assembly of an example motorized _openFrame_ (video)](https://www.youtube.com/watch?v=SLn4tWKQTuk).  

Guidance on the connection of layers can be found in the following video: [_openFrame_ clamp assembly guide (video)](https://www.youtube.com/watch?v=pl9_cjaLRoE).

Alternatively, pre-manufactured layers can be purchased from [Cairn Research](https://cairn-research.co.uk/).  

The _openFrame_ can also be customised for different imaging modalities and requirements. 


## tomoSTORM build

The tomoSTORM light microscope, based on the modular cost-effective open-source _openFrame_ microscope stand, is designed to image serial ultrathin easyIRF sections in array tomography format using reflected light (RL), widefield fluorescence (WF) and single molecule localisation microscopy (SMLM) modalities.  

The part numbers for the components used to construct the tomoSTORM light microscope can be found here: [Hubscope_part_numbers.xlsx](https://github.com/user-attachments/files/20867116/TomoSTORM_part_list.xlsx)

The diagram below shows the assembled layers used in the tomoSTORM _openFrame_.  

![image](https://github.com/user-attachments/assets/4c1ad01e-88e9-4405-9832-b02c5260f56b)  

This video describes the role of the layers and components that make up the TomoSTORM _openFrame_: [tomoSTORM openFrame layer and components explanation (video) need to add youtube!!!!]()

The tomoSTORM microscope is built on an _openFrame_ base layer (OF-LL-BP) with M6 screw mounting holes to attach the frame to an optical bench or breadboard. 

Above the base layer is the detection layer (OF-LL-65) which contains a 100% reflective 45 degree mirror. This mirror reflects the reflected or fluorescence signal to the imaging camera. 

The camera used is the TE-cooled CellCam Kikker 100MT CMOS camera, combined with a 0.35X demagnifier adapter (Motic, #1101001904111) positioned in front of the camera. These are connected onto the side of the detection layer using a Cairn c-mount to 46 mm adapter (Cairn, P1500/046/CMT). 

The tube lens (Olympus 180 mm tube lens, SWTLU-C) is mounted vertically on the side of the _openFrame_ detection layer inside the adapter before the Motic demagnifier. 

The _openFrame_ epi-illumination layer (Cairn Research Ltd, DCG/UNI/EMA) is directly above the detection layer. The imaging modality can be manually switched by sliding the cubes into position using the external slider handle (see photo below). 

Inside the epi-illumination layer are 2 dichroic cubes, a reflection imaging cube and a fluorescence cube. The cubes can be added by removing the magnetic covers on the side of the epi-illumination layer and placing the Cairn dichroic cubes inside their respective mounts on either side of the layer.

The reflection cube is assembled using a 10:90 Reflection:Transmission beamsplitter (Thorlabs BSN10R) and a neutral density ND4 filter (Thorlabs ND40B) positioned in the excitation filter port of the cube.

The fluorescence cube can be changed depending on the fluorescent label being used. The cube used in the tomoSTORM paper is a multiband fluorescent cube composed of a dichroic beamsplitter for excitation laser lines at 405 nm, 465 nm and 635 nm (Chroma ZT405/465/625/825rpc-UF2) and complementary multiband excitation (Chroma ZET405/465/625/825x) and emission filters (Chroma ZET405/465/625/825m). The tip and tilt of both cube mounts, for the reflection and fluorescent cubes, can be adjusted independently using an allen key and the external silver adjustments outside the layer.

The critical illuminator is mounted to the side port of the epi-illuminator layer and locked in place using the screw clamp. The critical illuminator has a square core fibre which is imaged to a square mask inside the critical illuminator body. The size of the square core fibre image can be adjusted by using the zoom lens controls inside the illuminator. Ensure the fluorescent signal is below the ELV when adjusting the zoom lens. The square mask size and position in both xy axes can be adjusted using external screw adjusters. The square core should be adjusted in size to be within the viewable region within the sensor of the camera and the image of the fibre core should be slightly larger than the aperture of the mask. The tip controls on the mirror allow position of the illumination in the centre of the FOV.

The focus layer (Cairn Research Ltd, P1500/OBJ/NEC) is the next layer which incorporates a stepper motor-based z-stage (Cairn Z-Act) that can support a manually adjustable objective lens turret for 4 RMS thread objectives (Thorlabs OT1). The objective lenses used are a 10x/ 0.3 NA objective lens (Amscope PF10X-INF) and a 100x/ 1.3 NA objective lens (Amscope PF100X-INF). 

The focus layer also contains a 775 nm short pass dichroic beamsplitter (Chroma ZT775sp-2p) in a Cairn dichroic cube to introduce infrared radiation from a superluminescent diode (SLD) autofocus source. The autofocus unit (Cairn) is attached to the side port of the focus layer. The SLD is fibre coupled and the fibre should be connected into the fibre adapter plate (Thorlabs SM1FCA) in the autofocus unit. The cylindrical lens positions are adjusted using the non-rotating translating mount on the autofocus unit and the screws inside the slots located on the bottom of the unit, respectively. This allows independent positioning of the two cylindrical lenses. See the OpenAF publication [(Lightley et al., 2023)](https://doi.org/10.1111/jmi.13219) for more information on the required alignment for the autofocus. However the beam should be an almost collimated ellipse. The unit has two tip and tilt controls to control the beam propagation to the back of the objective. Ensure the beam is collimated and in the centre of the axis at the back of the objective. The reflected signal from the sample is imaged onto the autofocus camera (FLIR Chameleon). The position of the image on the camera is adjusted using the third set of tip and tilt mirror controls on the back of the autofocus unit.

The stage adapter layer sits above the focus layer, and supports an encoded motorised microscope xy stage (Märzhäuser Wetzlar GmbH, SCAN IM 130 x 85) used for image tiling and moving between selected ROIs in sequential serial sections. A Märzhäuser TANGO 2 DT controller was used to control the xy stage and interface to the 2-axis joystick. A transillumination pillar is mounted using screws above the sample supporting a white LED source (Cairn MonoLED).


## Install &mu;Manager

&mu;Manager 2.0 is used for microscope hardware control during image acquisition. It can be downloaded from: [&mu;Manager Latest Release](https://micro-manager.org/Download_Micro-Manager_Latest_Release)

Before using &mu;Manager, a hardware configuration file must be created via the Hardware Configuration Wizard under the "Devices" tab. If a device is 'unavailable', then check the following:

- Ensure you have the correct &mu;Manager version for your hardware.
- Confirm that all necessary dependencies for your device adapter are installed.
- Verify that the appropriate device adapter (.dll) files are in the &mu;Manager folder.

For detailed setup instructions, refer to:

- [&mu;Manager Configuration Guide](https://micro-manager.org/Micro-Manager_Configuration_Guide)
- [&mu;Manager User Guide](https://micro-manager.org/Micro-Manager_User's_Guide)
- [&mu;Manager Documentation](https://micro-manager.org/Version_2.0) – Includes a tutorial and information on pre-installed [plugins](https://micro-manager.org/Version_2.0_Plugins).

A dedicated tutorial guide can also be downloaded here:  
[uManager tutorial.pdf](https://github.com/user-attachments/files/17994377/uManager.tutorial.pdf)


## Install the OpenAF autofocus plugin

The OpenAF autofocus system is used to maintain focus during tomoSTORM acquisitions. The operating principle is explained in the [OpenAF and _openFrame_ publication](https://onlinelibrary.wiley.com/doi/full/10.1111/jmi.13219) and shown in this example video: [openAF example video](https://www.youtube.com/watch?v=7eGxwots9gM&t=5s).

To install and operate OpenAF, follow the instructions in the [OpenAF GitHub repository](https://github.com/ImperialCollegeLondon/openAF).  

**Requirements:**
- A properly configured Python environment with required dependencies.
- The `Open_AF.jar` file must be copied into &mu;Manager's autofocus plugin directory.

---

# Imaging with the tomoSTORM microscope  

## General introduction to tomoSTORM imaging

TomoSTORM is a microscopy approach that combines a single molecule localisation microscopy (SMLM) technique called Stochastic Optical Reconstruction Microscopy (STORM) with array tomography. TomoSTORM is possible because fluorescent proteins and dyes blink in resin when samples are embedded using the easyIRF sample preparation protocol. 

In the 'Sample Preparation' section of this wiki, we described how easyIRF blocks are cut into serial section ribbons, with each section having a thickness of ~50-200 nm. These sections are collected onto a conductive indium tin oxide (ITO)-coated coverslip. 

For imaging on the tomoSTORM microscope, the ITO-coated coverslip is attached to a custom metal microscope slide holder using no-residue tape. The custom metal microscope slide holder is a piece of metal with the same height, width and length dimensions as a standard microscope slide, but with a central rectangle removed. The width of this hole needs to be a few mm smaller than the width of the coverslip. The ITO coverslip should be orientated so that the sections, located on one side of the ITO, are positioned inside the central cavity (shown below). The slide holder is then placed onto the xy stage slide-holder insert, with the sections facing downwards towards the objective. 

![image](https://github.com/user-attachments/assets/952b87a8-c8c6-4809-8491-190d3bf9c55c)

The coverslip is then imaged...  
1. At 10x magnification in reflected light (RL) mode to create a tiled map of all sections on the coverslip.
2. At 10x magnification in widefield fluorescence (WF) mode to create a tiled map of the fluorescent ROIs in every section.
3. At 100x in WF mode in selected regions of interest (ROIs) that contain an interesting fluorescent cell structure.
4. Using single molecule localisation microscopy (SMLM) to achieve super resolution light microscopy, to more closely match the resolution of EM images acquired from the same sections in later steps. 

The series of 2D images from each imaging mode must then be stitched laterally and aligned axially to create a digital representation of the original image volume.

## Imaging serial easyIRF sections at low magnification in Reflected Light (RL) and Widefield Fluorescence (WF) modes

### Pixel Size Calibration
Before using MicroMagellan, calibrate the pixel size for each objective and camera combination. This can be done using the [&mu;Manager Pixel Size Calibration Plugin](https://micro-manager.org/Pixel_Calibrator_Plugin).  

1. Use a high-contrast sample (e.g., USAF 1951 resolution test chart).
2. Run the pixel calibrator plugin in &mu;Manager.
3. Repeat calibration for each objective-camera combination.
4. If using a manual objective turret, add "dummy" objectives in &mu;Manager's configuration:
   - Use the `dObjective` hardware from the `demoCamera` device adapter.
   - Rename up to six dummy objectives.
   - Create a configuration group to manually switch between objectives and update metadata.

### Acquiring a tiled image using MicroMagellan software  

Tiled images are captured using [MicroMagellan software](https://micro-manager.org/MicroMagellan), which is pre-installed with &mu;Manager.  

Helpful resources can be found here:  

[MicroMagellan Example Video](https://www.youtube.com/watch?v=OzcImM6ax2w)  
[MicroMagellan Documentation](https://micro-manager.org/MicroMagellan)

Use the following procedure to acquire image tiles across all sections in RL and then WF imaging modes.  

1. Using the 'Explore' button in MicroMagellan, navigate across the coverslip to locate and image all of the sections. A 0% overlap between the image tiles can be used initially for speed. To generate image tiles that can be stitched accurately (using software such as the BigStitcher plugin in FIJI), increase the percentage overlap between the tiles. 
2. Once all sections have been located, use the 'Grid and Surfaces' tab to create a new grid. Set the number of rows and columns to cover the whole area to be imaged. Name the grid and export the grid positions to the MicroManager Position List. 
3. Using 'Multi-dimensional Acquisition', select to image the multiple positions and to save the images. 
4. Acquire image tiles.

## Lateral stitching and overlay of RL and WF images

To reconstruct the stitched image, use the following ImageJ macro inside the FIJI macro editing script panel: [transform_tiles.zip](https://github.com/user-attachments/files/20872879/transform_tiles.zip). You will need to adjust the number of rows and columns to match your tiled grid area. This macro works for tiles with 0% overlap. Depending on the orientation of the camera and xy stage, it may be necessary to adjust the applied transformations. If the image tiles contain regions that have no sections, or the sections are not in perfect ribbons, this process will be more challenging.

### Procedure

1. Open FIJI.
2. Drag and drop the folder containing 10x magnification fluorescent tile images (labelled as tile_1) and click OK.
3. Drag and drop the folder containing 10x magnification reflection tile images(labelled as tile_1) and click OK.
3. Drag and drop the transform_tiles macro into FIJI to open it.
4. Adjust the number of rows and columns to match your tiled grid area.
5. Click run, this will give a montage of the reflection tiles.
6. Repeat step 5 for the fluorescence tiles.
7. Under Image, then Colour, select Merge Channels. 
   Under C2 (green), select the montaged image for fluorescence.
   Under C4 (grey), select the montaged image for reflection.
   Check create composite and keep source images.
   Click OK, this will generate a composite (merge) image.
8. Save all three images (the fluorescence, reflection and composite).
   Click File, then Save as, select OME-TIFF...
   Create or select a folder to save the images to.
   Under file name, label with sample name and end with .ome.tif (e.g. EM04788_02_merge.ome.tif.
   On the pop-up window, choose write each Z section to a separate file.
   Click OK
   On the pop-up window, choose uncompressed for the compression type.
   Click OK. 
9. The image will be saved as .ome.tif, which will be used for downstream analysis in napari and SBEMimage.

![image](https://github.com/user-attachments/assets/a603aaa5-fd1c-4ebc-926f-49d9dd0c6e65)

## Power titration for imaging in single molecule localisation microscopy (SMLM) mode

To determine the optimal power density for SMLM of easyIRF sections, a power titration experiment should be performed for each new sample (probe and cell combination). This process aims to maximise fluorophore blinking for optimal localisation, minimise photobleaching and background signal, and drive sufficient fluorophores into the dark state for accurate SMLM.

Procedure:  

1. Choose a fluorescent region that is present across multiple sequential serial sections, with a fluorescence expression level representative of the ROIs to be imaged in the experiment. To prevent photobleaching artefacts in this step, avoid repeated imaging of individual ROIs.
2. Image sequential ROIs in adjacent serial sections prepared with similar characteristics.
3. Measure the area illuminated at the sample. This can be done using the camera, which has been pixel calibrated.
4. Keep the number of frames and exposure time constant across all sections. (Typical exposure time: ~30 ms; may vary with fluorophore.)
5. Vary the Excitation Power by adjusting the laser power incrementally across sections, covering the full dynamic range. Slower increments may be used at higher power levels. Approximately 10 levels could be chosen. Calculate power density as laser power divided by the illuminated area (e.g., W/cm²).
6. Process each acquisition using the standard localisation pipeline (see [Section 8: SMLM reconstruction](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki#Section8SMLM)). The quantities to assess are: 
    - Average signal intensity.
    - Frame-by-frame blinking behaviour.
    - Background fluorescence.
    - Presence of photobleaching.
7. To determine the optimal power density: find the compromise between strong blinking, low background, and controlled photobleaching. This will vary depending on fluorophore and sample type.

Reference Values:
- For GFP, the optimal power density was found to be approximately 330 W/cm².
- For AF488, the optimal was 1231 W/cm².

## Imaging an ROI at high magnification in WF mode

A 100x WF image should be acquired for each ROI in each section prior to SMLM acquisition. The 100x WF image is useful because:  

- it can be correlated to an EM image of the same ROI to generate a CLEM overlay. The resolution accuracy of this CLEM overlay will be higher than a pre-embedding CLEM overlay because the signals come from the same section, the axial resolution of the WF image is already in the super resolution regime if the section is cut at 200 nm thickness or less, and out-of-plane fluorescence is removed during sectioning. 
- it can be compared to the SMLM result from the same ROI to determine if there are any artefacts arising during reconstruction
- it can act as an intermediate image to assist in overlay of the SMLM localisations to the EM image  

The 100x WF image should always be acquired before the SMLM acquisition. The 100x WF image should be acquired at a low power density so that photobleaching is limited and the fluorophores are not pushed into the dark state. The exact WF parameters (e.g. exposure, power density) will depend on the sample, but in our experiments we found that a power density of around 0.375 W/cm^2 and an exposure of 200 ms was adequate for GFP. In general, we recommend to maximise the dynamic range without saturation of the camera.  

The 100x WF image is acquired using the multi-dimensional acquisition tool (MDA) inside &mu;Manager. A single timepoint image is acquired and saved to a folder with a filename stating that it is a WF acquisition. The 100x WF image should be acquired from the exact same field of view that will be imaged in SMLM mode. Ensure that the pixel calibration has been undertaken and saved to ensure the metadata is correct.  

## Imaging the same ROI using SMLM acquisition

After optimising the power density for SMLM acquisition and acquiring a 100x WF image from an ROI, an SMLM acquisition of the same ROI can be acquired:

1. The optimal exposure should be set such that a single fluorophore is only present in 1 or 2 frames. This maximises the signal-to-noise ratio while reducing the risk of multiple fluorophores overlapping, which can degrade the reconstruction.
2. The SMLM acquisition is undertaken using the multi-dimensional acquisition tool (MDA) inside &mu;Manager. The number of frames to be acquired should be set with no interval between frames. The file should be saved as a TIFF file to an appropriate folder, indicating the section number and ROI being imaged in the filename.
3. The power density should be set and exposure on the camera. Ensure the autofocus is on and continuously correcting for drift during the acquisition.
4. With the power density set and laser on, wait until enough of the fluorophores have entered into the dark state, such that the structure being imaged is disappearing and fluorophores do not overlap. This can take from tens of seconds to a few minutes, depending on the sample and the power settings used.
5. Once the required blinking level has been reached, the acquisition can be started.
6. In general, at least 10,000 frames are needed to achieve a reasonable SMLM reconstruction. A larger number of frames can increase the amount of photons reaching the sensor and potentially increase the resolution, but this comes at the cost of increasing data size, so a compromise needs to be chosen. Also, the fluorescence can photobleach over time, so there may be less information in later frames.
7. Once the acquisition is complete, the laser can be turned off.  

The process of acquiring a 100x WF image and an SMLM acquisition can be repeated across all sequential serial sections that contain the ROI, to generate a full fluorescence image volume for the structure at high resolution and super resolution. 
