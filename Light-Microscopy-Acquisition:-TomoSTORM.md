# Light Microscopy Acquisition: TomoSTORM

## Assembly of an _openFrame_

The TomoSTORM protocol that has been used in this pipeline has been implemented on a low-cost modular and robust microscope called the [_openFrame_](https://www.imperial.ac.uk/photonics/research/biophotonics/instruments--software/fluorescence-microscopy/openframe/). This technique could also be implemented on any automated epi-illuminated microscope. Please see the _openFrame_ publication for more information:

[OpenFrame publication](https://onlinelibrary.wiley.com/doi/full/10.1111/jmi.13219 )

The _openFrame_ is built from modular connecting layers. The most recent CAD files for core _openFrame_ components and other _openFrame_ resources can be downloaded from the from the following link for research groups to make their own _openFrame_ components:

[https://github.com/ImperialCollegeLondon/openFrame](https://github.com/ImperialCollegeLondon/openFrame)

Alternatively the layers can be purchased from Cairn research:

[https://cairn-research.co.uk/](https://cairn-research.co.uk/)

The link below is to a video guide to demonstrate how to clamp the individual _openFrame_ layers together is shown at the following link:

[_openFrame_ Clamp Assembly Guide](https://www.youtube.com/watch?v=pl9_cjaLRoE)

Below is a link to a video demostraing how to assemble an example motorised _openFrame_.

[Assembly of an example motorised _openFrame_ ](https://www.youtube.com/watch?v=SLn4tWKQTuk)

The component part numbers for the layers used in this pipeline to construct a _openFrame_ "Hubscope" are shown in the excel sheet attached below and the figure shows the assembled openframe a schematic diagram:

[Hubscope_part_numbers.xlsx](https://github.com/user-attachments/files/17992964/Hubscope_part_numbers.xlsx)

![image](https://github.com/user-attachments/assets/4c1ad01e-88e9-4405-9832-b02c5260f56b)


## Installing MicroManager

&mu;Manager 2.0 is used to control the microscope hardware during image acquisition. &mu;Manager 2.0 can be downloaded and installed from the following address

[https://micro-manager.org/Download_Micro-Manager_Latest_Release](https://micro-manager.org/Download_Micro-Manager_Latest_Release)

Before beginning to use &mu;Manager to control the hardware, you will have to create a configuration file using the hardware configuration wizard found under the Devices tab in &mu;Manager. If your device is "unavailable", check that you have the correct version of micromanager installed for your hardware, you have all the dependenices for your device adapter installed and that the appropriate device adapter "dll" files are in the micromanager folder. Please see the below links to guides to using configurations in &mu;Manager:

[&mu;Manager Configuration Guide](https://micro-manager.org/Micro-Manager_Configuration_Guide)

The &mu;Manager User guide is also given in the link below:

[&mu;Manager User Guide](https://micro-manager.org/Micro-Manager_User's_Guide)

A tutorial guide is available from the [&mu;Manager Documentation](https://micro-manager.org/Version_2.0) along with explainations for the pre-installed [plugins](https://micro-manager.org/Version_2.0_Plugins):

[uManager tutorial.pdf](https://github.com/user-attachments/files/17994377/uManager.tutorial.pdf)

## Installing OpenAf autofocus plugin

The OpenAF autofocus was used to maintain focus during TomoSTORM acquisitions. The OpenAF autofocus operating principal is explained in the following publication:

[OpenAF and _openFrame_ publication](https://onlinelibrary.wiley.com/doi/full/10.1111/jmi.13219 )

To instructions on how to install and operate the OpenAF software please see the guide in the OpenAF github repository:

[OpenAF Github](https://github.com/ImperialCollegeLondon/openAF)

You will need to setup a python environment with the appropriate dependencies and copy the Open_AF.jar file into &mu;Manager's AF plugin directory. There is a guide to setup a conda environment with all the required modules installed.

## Imaging Procedure

TomoSTORM is an approach combining a single molecule localisation microscopy (SMLM) super-resolution technique called Stochastic Optical Reconstruction Microscopy (STORM) with array tomography. Here resin embedded samples have been thinly sectioned (approx 100-200nm) and arrayed onto a coverslip in ribbons. As you move laterally along the ribbons on the coverslip, you are able to image the next axially section of the sample. A FOV of interest within a section can be chosen and imaged. Then that FOV can be followed axially by acquiring the same region on each section along the ribbon of sections in order. Then a 3D volume can be reconstructed by aligning the acquired axially sectioned images. 

In order to image the sections, they will need to be arrayed on an Indium Tin Oxide (ITO) coated coverslip. You will need to attach the coverslip to a metal microscope slide. You can use a non adhesive leaving tape to attach the coverslip to the surface of the slide. Place the coverlsip onto the XY stage slide holding insert with the coverslip facing downwards towards the objective. Initially you will need to image the coverslip at low magnification to create a tiled map of all the sections.

The diagram below shows the steps involved in sectioning a resin embedded sample, arraying those sections in ribbons on an ITO coverlsip and attaching the coverslip to a microscope slide-like mount using non-residue scotch tape. The coverslip is positioned in the microscope so the coverslip is facing downwards towards the objective and the sections in free space above the coverslip. The metal microscope slide-like holder is a piece of metal with the same heaight, width and length dimensions as a standard microscope slide but has a central rectangle removed. The width of this hole needs to be a few mm smaller than the width of the ITO coverslip. Then the ITO can rest on the metal and tape can be used to attach the slide to the metal surface. The ITO coverslip should be orientated so that the sections, located on one side of the ITO, are positioned inside the central cavity. 

![image](https://github.com/user-attachments/assets/952b87a8-c8c6-4809-8491-190d3bf9c55c)


### Low magnification acquisition

First the sections should be imaged at low magnification (e.g. 10x or 20x) using both reflection and fluorescence imaging modalities. For both imaging modalities, a tiled image should be acquired using [MicroMagellan](https://micro-manager.org/MicroMagellan), which is pre-installed on &mu;Manager. Please watch the following example tutorial showing how to use MicroMagellan and see the documentation for the MicroMagellan plugin on &mu;Manager:

[MicroMagellan Example video](https://www.youtube.com/watch?v=OzcImM6ax2w)

In order to use MicroMagellan you will need to calibrate your pixel size first. This can be done using the [&mu;Manager pixel size calibration plugin](https://micro-manager.org/Pixel_Calibrator_Plugin). Choose a sample to image that has very high contrast and a distinct structure. A USAF 1951 resolution test chart is an ideal calibration sample. You will need to calibrate the setup for every objective and camera combination you use. If you do not have an automated objective turret, you can add "dummy" objectives into your configuration. This is done by adding the dObjective hardware from the demoCamera device adapter from within the Hardware configuration wizard. Here you can rename up to 6 dummy objectives. By creating a configuration group for the objectives you can manually switch between objectives and update the metadata for the camera with the correct pixelsize.


First using the explore button, navigate across the coverslip until you have found all the sections. 

![image](https://github.com/user-attachments/assets/a603aaa5-fd1c-4ebc-926f-49d9dd0c6e65)


