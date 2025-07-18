# Introduction

Welcome to the VP-CLEM-KIT wiki!

The VP-CLEM-Kit (Visual Proteomics Correlative Light and Electron Microscopy Kit) is a cost effective, accessible workflow for super resolution volume CLEM. The VP-CLEM-Kit combines sample preparation protocols, hardware for light and electron microscopy, and software for hardware control and image analysis, enabling users to image molecules tagged with fluorescent proteins in the context of cell and tissue architecture. 

The VP-CLEM-Kit can thus reveal the location of proteins in cells and tissues, which can give information about their function in health and disease, and also aid in location of rare biological events for ultrastructural analysis. In the accompanying paper, we demonstrate the utility of the VP-CLEM-Kit by imaging subcellular organelles in HeLa cells, the alpha-synuclein protein aggregates that cause Parkinson's Disease in cortical neurons, and the endothelial cells of blood vessels in biopsies from patients affected by kidney transplant rejection.

CLEM workflows are normally conducted by expert electron microscopists due to the complexities of sample preparation and the requirement for special rooms to house sensitive electron microscopes. The VP-CLEM-Kit is designed to increase access to CLEM since it can used in light microscopy facilities and lower resource settings. The VP-CLEM-Kit also adds technical advances in resolution and volume for CLEM, making it a useful addition to electron microscopy facilities, whether new to CLEM or existing experts.

This wiki contains information about the various steps of the workflow, with links provided in the menu to the right of this page.

The wiki provides a step-by-step guide to setting up and performing experiments with the VP-CLEM-KIT. It contains everything you need to get started in the laboratory, from lists of parts, consumables and reagents, to sample preparation protocols, instructions for building and using microscopes, links to software repositories, and instructions for using software for hardware control and for data processing and analysis. 

Whether you’re new to CLEM or an expert in the field, this resource covers everything you need to get you started.

# Sample preparation

This section contains instructions for preserving fluorescent labels during resin embedding using the easy In Resin Fluorescence (easyIRF) protocol, and for cutting the resulting easyIRF blocks into ultrathin serial sections for downstream imaging with light and electron microscopes.

01. **[List of parts, consumables and reagents required for the easyIRF protocol](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/Table%201%20VP-CLEM-KIT%20list%20of%20parts%20with%20costs.pdf)**  

02. **[The easyIRF protocol for cell monolayers](https://dx.doi.org/10.17504/protocols.io.3byl498x8go5/v1)**  

03. **[The easyIRF protocol for tissue]()**  

04. **[Protocol for serial sectioning easyIRF blocks](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Serial-sectioning-of-easyIRF-blocks)**  


# TomoSTORM

TomoSTORM is an open-source microscope based on the _openFrame_ modular microscope system, customised for imaging serial easyIRF sections in reflected light (RL), widefield fluorescence (WF) and single molecule localisation microscopy (SMLM) modalities in array tomography format.

05. **[Parts list for tomoSTORM](https://github.com/user-attachments/files/20867116/TomoSTORM_part_list.xlsx)**

06. **Design and build of tomoSTORM light microscope** 

    1. **Assemble the _openFrame_ components**  
   Follow a step-by-step guide to assembling the components of the _openFrame_ modular microscope system, used for TomoSTORM imaging:  
   [Assembly of an _openFrame_](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#assembly-of-an-openframe)

    2. **Build the _openFrame_ system**  
   Once the individual components are assembled, configure the system for imaging by following this guide:  
   [Building an _openFrame_](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#building-an-openframe)

07. **Software to control image acquisition** 

    1. **Install &mu;Manager**  
   &mu;Manager 2.0 is the primary software used to control the microscope's hardware components. Learn how to install and configure it here:  
   [Installing &mu;Manager](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#installing-%CE%BCmanager)

    2. **Install the OpenAF autofocus plugin**  
   The OpenAF autofocus plugin helps maintain focus during imaging, ensuring high-quality and stable image acquisition. Follow this guide to install it:  
   [Installing OpenAF Autofocus Plugin](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#installing-openaf-autofocus-plugin)

08. **Imaging serial easyIRF sections at low magnification in Reflected Light (RL) and Widefield Fluorescence (WF) modes**  
Tiled low-magnification (10x) images provide an overview of the serial section positions and enable the user to select regions of interest (ROIs) containing fluorescent labels. Learn how to use &mu;Manager’s MicroMagellan plugin for tiling and image acquisition:  
   [Low Magnification Image Acquisition](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#low-magnification-acquisition)

09. **Lateral stitching and overlay of RL and WF images**  
Stitching of individual low-magnification (10x) tiles generates RL and WF overview images, which are then overlaid to assist with location of ROIs and navigation of the sample in light and electron microscopes.  
   [Lateral stitching and image overlay](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#Lateral-stitching-of-RL-and-WF-images-and-overlay)

10. **Power titration for imaging in single molecule localisation microscopy (SMLM) mode**  
Fluorescent proteins and Alexa dyes blink when embedded in resin, so super resolution can be achieved using SMLM. In order to determine the optimal power density for SMLM acquisitions, a power titration should be conducted for each sample type:  
   [Power Titration](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#Power-Titration)

11. **Imaging an ROI at high magnification in WF mode**  
Each ROI is imaged using WF at high magnification (100x) before acquiring SMLM data. The 100x WF images can be aligned to EM images for 'standard resolution' volume CLEM and also used as a guide for the overlay of SMLM images onto EM images for super resolution volume CLEM:  
   [Acquisition of a 100x WF image from an ROI](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#100x-Widefield-fluorescence-(WF)-acquisition-on-a-section)

12. **Imaging the same ROI using SMLM acquisition**  
After imaging an ROI on a section, the ROI can be imaged using SMLM to achieve super resolution:   
   [SMLM acquisition on the same ROI](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#SMLM-acquisition-on-the-same-section) 
  
13. **Repeat steps 11 and 12 for each section containing the ROI**  
The process of imaging the ROI at 100x in WF mode and then in SMLM mode is repeated for each section that contains the ROI to build up a series of images through the ROI volume.

14. **SMLM reconstruction**  
After SMLM acquisition, the data must be reconstructed to generate localisations.
    1. **Install Python**  
   Follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Installing-Python) to install Python and set up the required environment.  

    2. **Localise and fit single molecules**  
   Follow this guide to [Localise and fit single molecules](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#1-spot-localization)  
    3. **Filter localisations and render the image**  
    Use this [Jupyter notebook](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/LM/filter_render.ipynb) to filter localisations, perform analysis, and save rendered images at different magnifications.
    For an explanation of these steps, refer to the [filtering and rendering guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#2-filter-localizations-and-render-images)
    4. **Optional: Batch analysis**  
   If analysing multiple datasets, follow the [batch analysis instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#optional-batch-analysis)  
   Note: For more information on parameter selection, see the guide on [photon conversion parameters](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#photon-conversion-parameters)  
   Note: For more information on magnification in SMLM, read [this explanation](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#about-magnification-in-smlm)

15. **Axial alignment of WF and SMLM images**  
This step aligns serial images into an image stack that represents the volume of the sample. There are several approaches that can be used.  

    1. **Automatic alignment using FIJI plugins**  
       Use FIJI's built-in plugins for automatic alignment. Follow the detailed instructions [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Z-alignment-of-3D-stacks#automatic-alignment-with-stackreg-or-linear-stack-alignment-with-sift)

    2. **Manual alignment using TrakEM2**  
       For more control, perform a manual alignment with TrakEM2. Step-by-step instructions can be found [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Z-alignment-of-3D-stacks#manual-alignment-with-trakem2) 


# Array tomography 
Array tomography is a technique for slicing a sample into serial ultrathin sections, imaging those sections, and reassembling the serial images into a 3D volume _in silico_. The VP-CLEM-Kit uses a new plugin in napari (napari-mass) to enable the user to select sections and fluorescent ROIs in the RL and WF images from the tomoSTORM microscope. Those selections then guide array tomography image acquisition using SBEMimage open source software on the Phenom Pharos desktop scanning electron microscope (SEM).  

16. **Installing napari and the napari-mass plugin**  
The user should first download and install napari, and then install the napari-mass plugin.

    1. To install napari, please follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#napari-mass-plugin)  
    1. The napari-mass plugin can be installed using [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#napari-mass-plugin)

17. **Annotating section positions and selecting fluorescent ROIs using napari-mass**  
The RL and WF images from the tomoSTORM microscope are loaded into napari-mass, allowing the user to outline the sections and select fluorescent ROIs. This results in positional information that can be loaded into the EM software to target ROIs for array tomography.  
 
    1. **Create a napari-mass project**  
  Create a napari-mass project to store image settings following [this explanation](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#napari-mass-interface). Using a project allows the settings to be saved so that the project can be reopened for further work at a later date. The RL and WF images acquired on the tomoSTORM microscope can then be imported [as explained here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#input-tab).  

    2. **Annotate sections and select fluorescent ROIs in napari-mass**  
  Annotate the edges of the sections to define their positions, and select fluorescent ROIs within each section for downstream imaging in the electron microscope following [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#defining-sample-sections). The section and ROI positions are stored in the napari-mass project settings.  

18. **Post-stain the sections**  
To add electron contrast to the cells and/ or tissues in the easyIRF sections for array tomography, follow [this protocol](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Post%E2%80%90staining-sections-to-add-electron-contrast)

19. **Install SBEMimage on the Phenom Pharos desktop SEM**  
The open source software SBEMimage is connected to the Phenom Pharos through the application programming interface (API). To install SBEMImage, please follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Installing-SBEMimage)

20. **Array tomography on the Phenom Pharos**  
To image serial sections and ROIs in array tomography mode on the Phenom Pharos using SBEMimage, follow [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Array-Tomography)

21. **EM image processing: Manual lateral tile stitching**  
To image large ROIs with sufficient resolution to see intracullular structures, it is likely that multiple image tiles will have been acquired on the benchtop SEM. These tiles can be stitched together to form a single image following [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Manual-stitching-with-TrakEM2)

22. **EM Image processing: Manual axial image registration**  
To create an aligned stack from the serial EM images, use the TrakEM2 plugin in FIJI. Step-by-step instructions can be found [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Z-alignment-of-3D-stacks#manual-alignment-with-trakem2)

# Correlative image processing: Overlay of LM and EM images  

The previous steps will have generated aligned image stacks from WF, SMLM and EM imaging modes. The final step in the workflow is to align the WF images to the EM images to create a volume CLEM dataset, and the SMLM images to the EM images to create a super resolution volume CLEM dataset.

23. **Prepare SMLM images for transformation**  
   Follow the [instructions here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#bigwarp-controls). *Note: This step is optional but recommended to ensure better alignment.*

24. **Transform images using the BigWarp plugin in FIJI**  
   Learn how to transform the images with BigWarp [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#2-transform-images-with-bigwarp)  

25. **Overlay LM images onto EM images**  
   To merge the datasets, follow [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#3-overlay-images-in-fiji)  

   Refer to the [FAQ](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#faq) for detailed explanations, tips, and troubleshooting guidance.  



