# Assembly of an _openFrame_

The TomoSTORM protocol used in this pipeline has been implemented on a low-cost, modular, and robust microscope called the [_openFrame_](https://www.imperial.ac.uk/photonics/research/biophotonics/instruments--software/fluorescence-microscopy/openframe/). This technique can also be implemented on any automated epi-illuminated microscope. More details can be found in the [_openFrame_ publication](https://onlinelibrary.wiley.com/doi/full/10.1111/jmi.13219).

## Building an _openFrame_

The _openFrame_ is constructed using modular connecting layers. Research groups can build their own _openFrame_ using the latest CAD files and resources available [here](https://github.com/ImperialCollegeLondon/openFrame). Alternatively, pre-manufactured layers can be purchased from [Cairn Research](https://cairn-research.co.uk/).

For guidance on assembling an _openFrame_, refer to the following resources:

- [_openFrame_ Clamp Assembly Guide (video)](https://www.youtube.com/watch?v=pl9_cjaLRoE) – Demonstrates how to clamp the layers together.
- [Assembly of an example motorized _openFrame_ (video)](https://www.youtube.com/watch?v=SLn4tWKQTuk) – Walkthrough of assembling a motorized version.

The specific part numbers for the components used in this pipeline to construct a _Hubscope_ can be found in the attached file:  
[Hubscope_part_numbers.xlsx](https://github.com/user-attachments/files/17992964/Hubscope_part_numbers.xlsx)

![image](https://github.com/user-attachments/assets/4c1ad01e-88e9-4405-9832-b02c5260f56b)

---

# Installing &mu;Manager

&mu;Manager 2.0 is used for microscope hardware control during image acquisition. It can be downloaded from:  
[&mu;Manager Latest Release](https://micro-manager.org/Download_Micro-Manager_Latest_Release)

### Setting Up &mu;Manager  
Before using &mu;Manager, a hardware configuration file must be created via the Hardware Configuration Wizard under the "Devices" tab. If a device is "unavailable," check the following:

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

The OpenAF autofocus system is used to maintain focus during TomoSTORM acquisitions. The operating principle is explained in the [OpenAF and _openFrame_ publication](https://onlinelibrary.wiley.com/doi/full/10.1111/jmi.13219).

### Installation and Setup  
To install and operate OpenAF, follow the instructions in the [OpenAF GitHub repository](https://github.com/ImperialCollegeLondon/openAF).  

**Requirements:**
- A properly configured Python environment with required dependencies.
- The `Open_AF.jar` file must be copied into &mu;Manager's autofocus plugin directory.

---

# Imaging Procedure

TomoSTORM is an approach combining a single molecule localisation microscopy (SMLM) super-resolution technique called Stochastic Optical Reconstruction Microscopy (STORM) with array tomography. Here resin embedded samples have been thinly sectioned (approx 100-200nm) and arrayed onto a coverslip in ribbons. As you move laterally along the ribbons on the coverslip, you are able to image the next axially section of the sample. A FOV of interest within a section can be chosen and imaged. Then that FOV can be followed axially by acquiring the same region on each section along the ribbon of sections in order. Then a 3D volume can be reconstructed by aligning the acquired axially sectioned images.

In order to image the sections, they will need to be arrayed on an Indium Tin Oxide (ITO) coated coverslip. You will need to attach the coverslip to a metal microscope slide. You can use a non adhesive leaving tape to attach the coverslip to the surface of the slide. Place the coverlsip onto the XY stage slide holding insert with the coverslip facing downwards towards the objective. Initially you will need to image the coverslip at low magnification to create a tiled map of all the sections.

The diagram below shows the steps involved in sectioning a resin embedded sample, arraying those sections in ribbons on an ITO coverlsip and attaching the coverslip to a microscope slide-like mount using non-residue scotch tape. The coverslip is positioned in the microscope so the coverslip is facing downwards towards the objective and the sections in free space above the coverslip. The metal microscope slide-like holder is a piece of metal with the same heaight, width and length dimensions as a standard microscope slide but has a central rectangle removed. The width of this hole needs to be a few mm smaller than the width of the ITO coverslip. Then the ITO can rest on the metal and tape can be used to attach the slide to the metal surface. The ITO coverslip should be orientated so that the sections, located on one side of the ITO, are positioned inside the central cavity.

In short, the process involve:

1. **Resin-embedded sample sectioning** – Thin sections (~100-200 nm) are prepared and arrayed into ribbons on an Indium Tin Oxide (ITO)-coated coverslip.
2. **Lateral imaging of ribbon sections** – Sequential imaging of each section to capture axial slices of the sample. 
3. **3D volume reconstruction** – Aligning axially sectioned images to create a 3D dataset.

### Preparing the Sample for Imaging

- **Mounting the coverslip**:  
  - Sections must be arrayed on an ITO-coated coverslip.
  - Attach the coverslip to a metal microscope slide using non-adhesive tape.
  - Ensure the coverslip faces down towards the objective in the microscope stage.

The diagram below illustrates the sectioning, arraying, and mounting process:

![image](https://github.com/user-attachments/assets/952b87a8-c8c6-4809-8491-190d3bf9c55c)

---

# Low Magnification Acquisition

To begin, image the sections at **low magnification** (e.g., 10× or 20×) using both reflection and fluorescence imaging modalities.

### Acquiring a Tiled Image
A tiled image should be captured using [MicroMagellan](https://micro-manager.org/MicroMagellan), which is pre-installed with &mu;Manager.

#### Helpful Resources:
- [MicroMagellan Example Video](https://www.youtube.com/watch?v=OzcImM6ax2w)
- [MicroMagellan Documentation](https://micro-manager.org/MicroMagellan)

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
Using the "Explore" button in MicroMagellan, navigate across the coverslip to identify and map the sections.

![image](https://github.com/user-attachments/assets/a603aaa5-fd1c-4ebc-926f-49d9dd0c6e65)
