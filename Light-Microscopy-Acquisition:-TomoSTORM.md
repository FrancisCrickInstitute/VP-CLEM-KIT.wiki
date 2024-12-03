# Light Microscopy Acquisition: TomoSTORM

## Assembly of an _openFrame_

The TomoSTORM protocol that has been used in this pipeline has been implemented on a low-cost modular and robust microscope called the [_openFrame_](https://www.imperial.ac.uk/photonics/research/biophotonics/instruments--software/fluorescence-microscopy/openframe/). This technique could also be implemented on any automated epi-illuminated microscope. 

The _openFrame_ is built from modular connecting layers. The most recent CAD files for core _openFrame_ components and other _openFrame_ resources can be downloaded from the from the following link for research groups to make their own _openFrame_ components:

[https://github.com/ImperialCollegeLondon/openFrame](https://github.com/ImperialCollegeLondon/openFrame)

Alternatively the layers can be purchased from Cairn research:

[https://cairn-research.co.uk/](https://cairn-research.co.uk/)

The link below is to a video guide to demonstrate how to clamp the individual _openFrame_ layers together is shown at the following link:

[_openFrame_ Clamp Assembly Guide](https://www.youtube.com/watch?v=pl9_cjaLRoE)

Below is a link to a video demostraing how to assemble an example motorised _openFrame_.

[Assembly of an example motorised _openFrame_ ](https://www.youtube.com/watch?v=SLn4tWKQTuk&t=314s)

The component part numbers for the layers used in this pipeline to construct a _openFrame_ "Hubscope" are shown in the excel sheet attached below:

[Hubscope_part_numbers.xlsx](https://github.com/user-attachments/files/17992964/Hubscope_part_numbers.xlsx)

## Installing MicroManager

&mu;Manager 2.0 is used to control the microscope hardware during image acquisition. &mu;Manager 2.0 can be downloaded and installed from the following address

[https://micro-manager.org/Download_Micro-Manager_Latest_Release](https://micro-manager.org/Download_Micro-Manager_Latest_Release)

Before beginning to use &mu;Manager to control the hardware, you will have to create a configuration file using the hardware configuration wizard found under the Devices tab in &mu;Manager. If your device is "unavailable", check that you have the correct version of micromanager installed for your hardware, you have all the dependenices for your device adapter installed and that the appropriate device adapter "dll" files are in the micromanager folder. Please see the below links to guides to using configurations in &mu;Manager:

[&mu;Manager Configuration Guide](https://micro-manager.org/Micro-Manager_Configuration_Guide)

The &mu;Manager User guide is also given in the link below:

[&mu;Manager User Guide](https://micro-manager.org/Micro-Manager_User's_Guide)

A tutorial guide is available from the [&mu;Manager Documentation](https://micro-manager.org/Version_2.0) along with explainations for the pre-installed [plugins](https://micro-manager.org/Version_2.0_Plugins):

[uManager tutorial.pdf](https://github.com/user-attachments/files/17994377/uManager.tutorial.pdf)







