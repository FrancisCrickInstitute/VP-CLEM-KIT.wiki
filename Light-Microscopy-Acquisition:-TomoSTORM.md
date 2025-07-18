# Assembly of an _openFrame_ microscope

The tomoSTORM protocol used in this pipeline has been implemented on a low-cost, modular, and robust microscope called the [_openFrame_](https://www.imperial.ac.uk/photonics/research/biophotonics/instruments--software/fluorescence-microscopy/openframe/). This technique can also be implemented on any automated epi-illuminated microscope. More details can be found in the [_openFrame_ publication](https://onlinelibrary.wiley.com/doi/full/10.1111/jmi.13219).

This page contains some general assembly guidance for completed _openFrame_ layers and transillumination parts and shows how to connect the individual layers. The _openFrame_ is composed of stackable layers. These layers have dove-tail connections and screwable locking clamps to attach the stacked layers together in position. 

Please see the following link for more info on how the layers connect and general _openFrame_ assembly guidance. There is also a video to demonstrate the general assembly and connection of layers:

- [General _openFrame_ assembly instructions](https://github.com/ImperialCollegeLondon/openFrame/wiki/General-openFrame-assembly-instructions)
- [_openFrame_ clamp assembly guide (video)](https://www.youtube.com/watch?v=pl9_cjaLRoE) – Demonstrates how to clamp the layers together.

---

## Building an _openFrame_ microscope

The _openFrame_ is constructed using modular connecting layers. Research groups can build their own _openFrame_ using the latest CAD files and resources available [here](https://github.com/ImperialCollegeLondon/openFrame). Alternatively, pre-manufactured layers can be purchased from [Cairn Research](https://cairn-research.co.uk/).

The _openFrame_ can be built for different imaging modalities and requirements. Guidance on assembly of a generic _openFrame_ is provided in the following video: [Assembly of an example motorized _openFrame_ (video)](https://www.youtube.com/watch?v=SLn4tWKQTuk)  

The specific part numbers for the components used in this pipeline to construct a _Hubscope_ can be found in the attached file: [Hubscope_part_numbers.xlsx](https://github.com/user-attachments/files/20867116/TomoSTORM_part_list.xlsx)

The diagram below shows the assembled layers used in the openFrame used for TomoSTORM imaging in this pipeline.  


![image](https://github.com/user-attachments/assets/4c1ad01e-88e9-4405-9832-b02c5260f56b)  

---

## Customising the _openFrame_ to make a tomoSTORM microscope

The video below describes the role of all the layers and components in the TomoSTORM _openFrame_.

- [tomoSTORM openFrame layer and components explanation (video) need to add youtube!!!!]()

The tomoSTORM light microscope, based on the modular cost-effective open-source _openFrame_ microscope stand, is designed to image serial ultrathin easyIRF sections in reflected light (RL), widefield fluorescence (WF) and single molecule localisation microscopy (SMLM) modalities.  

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

---

# Installing &mu;Manager

&mu;Manager 2.0 is used for microscope hardware control during image acquisition. It can be downloaded from: [&mu;Manager Latest Release](https://micro-manager.org/Download_Micro-Manager_Latest_Release)

### Setting Up &mu;Manager  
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

---

# Installing OpenAF Autofocus Plugin

The OpenAF autofocus system is used to maintain focus during TomoSTORM acquisitions. The operating principle is explained in the [OpenAF and _openFrame_ publication](https://onlinelibrary.wiley.com/doi/full/10.1111/jmi.13219) and shown in this example video: [openAF example video](https://www.youtube.com/watch?v=7eGxwots9gM&t=5s).

### Installation and Setup  
To install and operate OpenAF, follow the instructions in the [OpenAF GitHub repository](https://github.com/ImperialCollegeLondon/openAF).  

**Requirements:**
- A properly configured Python environment with required dependencies.
- The `Open_AF.jar` file must be copied into &mu;Manager's autofocus plugin directory.

---

# Imaging Procedure

TomoSTORM is an approach combining a single molecule localisation microscopy (SMLM) super-resolution technique called Stochastic Optical Reconstruction Microscopy (STORM) with array tomography. Here resin embedded samples have been thinly sectioned (approx 100-200 nm) and placed onto a coverslip in an array of section ribbons. Moving from section to section along the ribbons in the order they were collected allows the user to image through the volume of the sliced sample. A fluorescent region of interest (ROI) within a section, indicating the presence of a fluorescently-tagged molecule of interest in the cell or tissue, can thus be chosen and imaged in sequential sections to provide a 3D image volume.

The ITO-coated coverslip with serial section ribbons generated during the sample preparation phase of the VP-CLEM-Kit workflow is attached to a metal microscope slide holder using no-residue tape for imaging on the tomoSTORM microscope. The slide holder is then place onto the xy stage slide-holder insert, with the sections facing downwards towards the objective. The coverslip is then imaged at low magnification to create a tiled map of all sections.

In summary, the process involves:

1. **Resin-embedded sample sectioning** – Thin sections (~100-200 nm) are prepared and arrayed into ribbons on an ITO-coated coverslip.
2. **Lateral imaging of ribbon sections** – Sequential imaging of each section to capture axial slices of the sample. 
3. **3D volume reconstruction** – Aligning axially sectioned images to create a 3D dataset.

### Preparing the Sample for Imaging

- **Mounting the coverslip**:  
  - Sections must be arrayed on an ITO-coated coverslip.
  - Attach the coverslip to a metal microscope slide using no-residue tape.
  - Ensure the coverslip faces down towards the objective in the microscope stage.

The diagram below shows the steps involved in sectioning a resin embedded sample, arraying those sections in ribbons on an ITO-coated coverlsip and attaching the coverslip to a microscope slide-like mount using no-residue scotch tape. The coverslip is positioned in the microscope so the coverslip is facing downwards towards the objective and the sections in free space above the coverslip. The metal microscope slide-like holder is a piece of metal with the same heaight, width and length dimensions as a standard microscope slide but has a central rectangle removed. The width of this hole needs to be a few mm smaller than the width of the ITO coverslip. Then the ITO can rest on the metal and tape can be used to attach the slide to the metal surface. The ITO coverslip should be orientated so that the sections, located on one side of the ITO, are positioned inside the central cavity:

![image](https://github.com/user-attachments/assets/952b87a8-c8c6-4809-8491-190d3bf9c55c)

---

# Low Magnification Acquisition

To begin, image the sections at **low magnification** (e.g., 10× or 20×) using both reflection and fluorescence imaging modalities.

### Acquiring a Tiled Image
A tiled image should be captured using [MicroMagellan](https://micro-manager.org/MicroMagellan), which is pre-installed with &mu;Manager.

#### Helpful Resources:
- [MicroMagellan Example Video](https://www.youtube.com/watch?v=OzcImM6ax2w)
- [MicroMagellan Documentation](https://micro-manager.org/MicroMagellan)

You need to have done a pixel size calibration prior to using MicroMagellan for both the 10x and 100x objectives respectively.

### Pixel Size Calibration
Before using MicroMagellan, **calibrate the pixel size** for each objective and camera combination.  
This can be done using the [&mu;Manager Pixel Size Calibration Plugin](https://micro-manager.org/Pixel_Calibrator_Plugin).

**Calibration Steps:**
1. Use a high-contrast sample (e.g., USAF 1951 resolution test chart).
2. Run the pixel calibrator plugin in &mu;Manager.
3. Repeat calibration for each objective-camera combination.
4. If using a manual objective turret, add "dummy" objectives in &mu;Manager's configuration:
   - Use the `dObjective` hardware from the `demoCamera` device adapter.
   - Rename up to six dummy objectives.
   - Create a configuration group to manually switch between objectives and update metadata.

### Locating Sample Sections
Using the "Explore" button in MicroMagellan, navigate across the coverslip to identify and map the sections. You can use a 0 percent overlap and use the accuracy of the encoded XY stage to make a naive stitch of the image. If you want to have an overlap percentage between tiles, you will need to use a stitching software like BigSTitcher in FIJI. This can be challenging as the sections ay not always be in perfect ribbons and there can be whole FOVs between section without structure or sections needed in order to fully stitch the whole FOV.

Once the area you want to image has all been explored, you can use the grid and surfaces tab to create a new grid. You can increase the number of rows and columns to cover the whole area to be imaged. You can then name the grid and on the main microMagella tab export the positions to the MicroManager Position List.

Then using the multi-dimensional acquisition software, you can select to image the multiple positions and to save the images. You can then aquire the tiles.

This whole process can be repeated for the fluorescent and reflection images respectively.

# Lateral stitching of RL and WF images and overlay

To reconstruct the stitched image, you can use the following ImageJ macro inside FIJI's macro editing script panel. You will need to adjust the number of rows and columns to match your tiled grid area. This macro works for 0% overlapped tiles. Depending on the orientation of the camera and XY stage, you will need to adjust the applied transformations.

[transform_tiles.zip](https://github.com/user-attachments/files/20872879/transform_tiles.zip)


![image](https://github.com/user-attachments/assets/a603aaa5-fd1c-4ebc-926f-49d9dd0c6e65)

# Power Titration for SMLM

To determine the optimal power density for single-molecule localisation microscopy (SMLM) acquisitions in easyIRF sections, a power titration experiment should be performed. This process aims to balance fluorophore blinking efficiency with the need to minimise photobleaching, ensuring high signal-to-noise ratio (SNR) and effective localisation.

Identifying the optimal excitation power density enables:
- Maximising fluorophore blinking suitable for localisation,
- Minimising photobleaching and background signal,
- Driving sufficient fluorophores into the dark state for accurate SMLM.

Procedure: 

1. Choose a cell or ROI visible across multiple serial sections with adequate and consistent fluorescence expression. Avoid imaging the same ROI repeatedly on the same section to prevent photobleaching artefacts.
2. Image equivalent ROIs in adjacent serial sections prepared with similar characteristics.
3. Measure the area illuminated at the sample. This can be done using the camera, which has been pixel calibrated.
4. Keep the number of frames and exposure time constant across all sections. (Typical exposure time: ~30 ms; may vary with fluorophore.)
5. Vary the Excitation Power by adjusting the laser power incrementally across sections, covering the full dynamic range. Slower increments may be used at higher power levels. Approximately 10 levels could be chosen. Calculate power density as laser power divided by the illuminated area (e.g., W/cm²).
6. Process each acquisition using the standard localisation pipeline (see relevant wiki section or VP-CLEM-Kit publication). The quantities to assess are: 
    - Average signal intensity.
    - Frame-by-frame blinking behaviour.
    - Background fluorescence.
    - Presence of photobleaching.

7. To determine the optimal power density: find the compromise between strong blinking, low background, and controlled photobleaching. This will vary depending on fluorophore and sample type.

Reference Values:
- For GFP, the optimal power density was found to be approximately 330 W/cm².
- For AF488, the optimal was 1231 W/cm².

# 100x Widefield fluorescence (WF) acquisition on a section

A WF acquisition should be acquired for every FOV in addition to the SMLM acquisition. This allows the comparison of structure between the modalities and can aide with axial alignment and co-registration to the EM acquistions.

The WF acquisition should be acquired at low enough power density, as to limit photobleaching and not sufficient to induce the fluorophore to go into the dark state. The WF acquisition should always be acquired before the SMLM acquisition.

The WF acquisition can be carried out using the multi-dimensional acquisition tool (MDA) inside uManager. Here a single time point image is acquired and saved to the folder of interest with a filename stating it is a WF acquisition. Iyt should be the exact same FOV that will be acquired for the SMLM acquisition. Ensure the pixel calibration has been undertaken and saved to ensure the metadat is correct.

The widefield paramteres (e.g. exposure, power density) can be adjusted depending on the sample but for GFP a power density of around 0.375W/cm^2 and an exposure of 200ms was adequate. Try to maximise the dynamic range without saturation of the camera.

# SMLM acquisition on the same section

After having acquired a WF acuisition of a ROI within a section and an optimal power denisty and exposure has been chosen, a SMLM acquisition of that FOV can be undertaken:

1. The optimal exposure should be such that a single fluorophore is only present in 1 or 2 frames as to maximise SNR while reducing the risk of multiple fluorophores overlapping which can degrade reconstruction
2. The acquisition is undertaken using the MDA. The number of frames to be acquired should be set with no interval between frames. The file should be saved as a TIFF file and saved to an appropriate folder, indicating the section number and ROI being imaged.
3. The power density should be set and exposure on the camera. Ensure the autofocus is on and continuously correcting for drift during the acquisition.
4. With the power density set and laser on, wait until enough of the fluorophores have entered into the dark state, such that the structure being imaged is disappearing and that there aren't overlapping fluorophores. This can take 10s of seconds to a few minutes depending on the sample and power settings being used.
5. Once the required blinking has been reached, the acquisition can be started.
6. In general, at least 10000 frames is needed to achieve a reasonable reconstruction. The more frames acquired can increase the amount of photons reachuing the sensor and potentially the resolution, but this comes at the cost of data size. So a compromise needs to be chosen. Also the fluorescence can photobleach so there may be less information in later frames.
7. Once the acquisition is complete, the laser can be turned off.
8. The process can be repeated for the following section, to image the same FOV across the serial sections.
