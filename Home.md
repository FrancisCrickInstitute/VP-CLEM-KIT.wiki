# Introduction

Welcome to the VP-CLEM-KIT wiki!

The VP-CLEM-Kit (Visual Proteomics Correlative Light and Electron Microscopy Kit) is a cost effective, accessible workflow for super resolution volume CLEM. The VP-CLEM-Kit combines sample preparation protocols, hardware for light and electron microscopy, and software for hardware control and image analysis, enabling users to image molecules tagged with fluorescent proteins in the context of cell and tissue architecture. 

The VP-CLEM-Kit can thus reveal the location of proteins in cells and tissues, which can give information about their function in health and disease, and also aid in location of rare biological events for ultrastructural analysis. In the accompanying paper, we demonstrate the utility of the VP-CLEM-Kit by imaging subcellular organelles in HeLa cells, the alpha-synuclein protein aggregates that cause Parkinson's Disease in cortical neurons, and the endothelial cells of blood vessels in biopsies from patients affected by kidney transplant rejection.

Preprint: https://www.biorxiv.org/content/10.1101/2025.04.08.647770v1

CLEM workflows are normally conducted by expert electron microscopists due to the complexities of sample preparation and the requirement for special rooms to house sensitive electron microscopes. The VP-CLEM-Kit is designed to increase access to CLEM since it can used in light microscopy facilities and lower resource settings. The VP-CLEM-Kit also adds technical advances in resolution and volume for CLEM, making it a useful addition to electron microscopy facilities, whether new to CLEM or existing experts.

This wiki contains information about the various steps of the workflow, with links provided in the menu to the right of this page.

The wiki provides a step-by-step guide to setting up and performing experiments with the VP-CLEM-KIT. It contains everything you need to get started in the laboratory, from lists of parts, consumables and reagents, to sample preparation protocols, instructions for building and using microscopes, links to software repositories, and instructions for using software for hardware control and for data processing and analysis. 

Whether you’re new to CLEM or an expert in the field, this resource covers everything you need to get you started.

# A. Sample preparation

This section contains instructions for preserving fluorescent labels during resin embedding using the easy In Resin Fluorescence (easyIRF) protocol, and for cutting the resulting easyIRF blocks into ultrathin serial sections for downstream imaging with light and electron microscopes.

01. **[List of parts, consumables and reagents required for the easyIRF protocol](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/Table%201%20VP-CLEM-KIT%20list%20of%20parts%20with%20costs.pdf)**  

02. **[Progressive Lowering of Temperature (PLT) Box](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Progressive-Lowering-of-Temperature-%28PLT%29-Box)**

03. **[The easyIRF protocol for cell monolayers](https://dx.doi.org/10.17504/protocols.io.3byl498x8go5/v1)**  

04. **[Protocol for serial sectioning easyIRF blocks](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Serial-sectioning-of-easyIRF-blocks)**  


# B. TomoSTORM

TomoSTORM is an open-source microscope based on the _openFrame_ modular microscope system, customised for imaging serial easyIRF sections in reflected light (RL), widefield fluorescence (WF) and single molecule localisation microscopy (SMLM) modalities in array tomography format.

05. **[Parts list for tomoSTORM](https://github.com/user-attachments/files/20867116/TomoSTORM_part_list.xlsx)**

06. **Build the tomoSTORM light microscope** 

    1. [**General introduction to the _openFrame_ system**](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#general-introduction-to-the-openframe-system)

    2. **tomoSTORM build**  
Once the individual components are assembled, configure the system for imaging by following this guide: [tomoSTORM build](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#tomostorm-build)

    3. **Install &mu;Manager**  
   &mu;Manager 2.0 is the primary software used to control the microscope's hardware components. Learn how to install and configure it here: [Install &mu;Manager](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#install-%CE%BCmanager)

    4. **Install the OpenAF autofocus plugin**  
   The OpenAF autofocus plugin helps maintain focus during imaging, ensuring high-quality and stable image acquisition. Follow this guide to install it: [Install the OpenAF autofocus plugin](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#install-the-openaf-autofocus-plugin)

<a name="Latstitch"></a>

07. **Imaging with the tomoSTORM microscope**

    1. [**General introduction to tomoSTORM imaging**](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#general-introduction-to-tomostorm-imaging)

    2. **Imaging serial easyIRF sections at low magnification in Reflected Light (RL) and Widefield Fluorescence (WF) modes**  
Tiled low-magnification (10x) images provide an overview of the serial section positions and enable the user to select regions of interest (ROIs) containing fluorescent labels. Learn how to use &mu;Manager’s MicroMagellan plugin for tiling and image acquisition: [Imaging serial easyIRF sections at low magnification in RL and WF modes](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#imaging-serial-easyirf-sections-at-low-magnification-in-reflected-light-rl-and-widefield-fluorescence-wf-modes)

    3. **Lateral stitching and overlay of RL and WF images**  
Stitching of individual low-magnification (10x) tiles generates RL and WF overview images, which are then overlaid to assist with location of ROIs and navigation of the sample in light and electron microscopes. [Lateral stitching and overlay of RL and WF images](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#lateral-stitching-and-overlay-of-rl-and-wf-images)

    4. **Power titration for imaging in single molecule localisation microscopy (SMLM) mode**  
Fluorescent proteins and Alexa dyes blink when embedded in resin, so super resolution can be achieved using SMLM. In order to determine the optimal power density for SMLM acquisitions, a power titration should be conducted for each sample type: [Power titration for imaging in SMLM mode](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#power-titration-for-imaging-in-single-molecule-localisation-microscopy-smlm-mode)

    5. **Imaging an ROI at high magnification in WF mode**  
Each ROI is imaged using WF at high magnification (100x) before acquiring SMLM data. The 100x WF images can be aligned to EM images for 'standard resolution' volume CLEM and also used as a guide for the overlay of SMLM images onto EM images for super resolution volume CLEM: [Imaging an ROI at high magnification in WF mode](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#imaging-an-roi-at-high-magnification-in-wf-mode)

    6. **Imaging the same ROI using SMLM acquisition**  
After imaging an ROI on a section, the ROI can be imaged using SMLM to achieve super resolution: [Imaging the same ROI using SMLM acquisition](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/TomoSTORM#imaging-the-same-roi-using-smlm-acquisition) 
  
    7. **Repeat steps v and vi for each section containing the ROI**  
The process of imaging the ROI at 100x in WF mode and then in SMLM mode is repeated for each section that contains the ROI to build up a series of images through the ROI volume.

<a name="Section8SMLM"></a>

08. **SMLM reconstruction**  
After SMLM acquisition, the data must be reconstructed to generate localisations.
    
    1. **Install Python**  
   Follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Installing-Python) to install Python and set up the required environment.  
    2. **Localise and fit single molecules**  
   Follow this guide to [Localise and fit single molecules](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Localise-and-fit-single-molecules)  
    3. **Filter localisations and render the image**  
    Use this [Jupyter notebook](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/LM/filter_render.ipynb) to filter localisations, perform analysis, and save rendered images at different magnifications.
    For an explanation of these steps, refer to the [filtering and rendering guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Localise-and-fit-single-molecules#2-filter-localisations-and-render-images)
    4. **Optional: Batch analysis**  
   If analysing multiple datasets, follow the [batch analysis instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Localise-and-fit-single-molecules#optional-batch-analysis)  
   Note: For more information on parameter selection, see the guide on [photon conversion parameters](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Localise-and-fit-single-molecules#photon-conversion-parameters)  
   Note: For more information on magnification in SMLM, read [this explanation](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Localise-and-fit-single-molecules#about-magnification-in-smlm)

09. **Axial alignment of WF and SMLM image stacks** 

This step aligns serial images from WF and SMLM into image stacks that represents the volume of the sample. This can be done automatically, manually or a combination of both. Step-by-step instructions can be found [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Axial-alignment-of-WF-and-SMLM-image-stacks)




09. Axial alignment of WF, SMLM and EM image stacks

This step [aligns serial images](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Axial-alignment-of-WF,-SMLM-and-EM-image-stacks) into an image stack that represents the volume of the sample. There are several approaches that can be used. Ensure you have downloaded the [required plugins](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Axial-alignment-of-WF,-SMLM-and-EM-image-stacks#requirements).  
 
    1. **Automatic alignment using FIJI plugins**  
       Use FIJI's built-in plugins for automatic alignment. Follow the detailed instructions [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Axial-alignment-of-WF,-SMLM-and-EM-image-stacks#automatic-alignment-with-StackReg-Linear-Stack-Alignment-with-SIFT-and-TrakEM2)

    2. **Manual alignment using TrakEM2**  
       For more control, perform a manual alignment with TrakEM2. Step-by-step instructions can be found [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Axial-alignment-of-WF,-SMLM-and-EM-image-stacks#manual-alignment-with-trakem2) 


# C. Array tomography 
Array tomography is a technique for slicing a sample into serial ultrathin sections, imaging those sections, and reassembling the serial images into a 3D volume _in silico_. The VP-CLEM-Kit uses a new plugin in napari, the [**napari-microscopy array section setup (napari-mass)** plugin](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/napari%E2%80%90microscopy-array-section-setup-(napari%E2%80%90mass)#napari-mass-plugin), to enable the user to select sections and fluorescent ROIs in the reflected light (RL) and widefield fluorescence (WF) images from the tomoSTORM microscope. Those selections then guide array tomography image acquisition using SBEMimage open source software on the Phenom Pharos desktop scanning electron microscope (SEM).  

10. **Installing napari and the napari-mass plugin**  
The user should first download and install napari, and then install the napari-mass plugin following [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/napari%E2%80%90microscopy-array-section-setup-(napari%E2%80%90mass)#napari-and-napari-mass-installation)  

<a name="Annotate"></a>

11. **Annotating section positions and selecting fluorescent ROIs using napari-mass**  
The RL and WF images from the tomoSTORM microscope are loaded into napari-mass, allowing the user to outline the sections and select fluorescent ROIs. This results in positional information that can be loaded into the EM software to target ROIs for array tomography. Follow [this protocol](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/napari%E2%80%90microscopy-array-section-setup-(napari%E2%80%90mass)#create-a-napari-mass-project) to create a napari-mass project, annotate sections and select fluorescent ROI in napari-mass for array tomography. 

12. **Post-stain the easyIRF sections to add electron contrast**  
To add electron contrast to the cells and/ or tissues in the easyIRF sections for array tomography, follow [this protocol](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Post%E2%80%90staining-easyIRF-sections-to-add-electron-contrast#protocol-for-post-staining-easyirf-sections-to-add-electron-contrast)

13. **Install SBEMimage on the Phenom Pharos desktop SEM**  
The open source software SBEMimage is connected to the Phenom Pharos through the application programming interface (API). To install SBEMImage, please follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Installing-SBEMimage)

14. **Array tomography on the Phenom Pharos**  
To image serial sections and ROIs in array tomography mode on the Phenom Pharos using SBEMimage, follow [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Array-Tomography)

15. **EM image processing: Manual lateral tile stitching**  
To image large ROIs with sufficient resolution to see intracellular structures, it is likely that multiple image tiles will have been acquired on the benchtop SEM. These tiles can be stitched together to form a single image following [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Manual-stitching-with-TrakEM2)

16. **EM Image processing: Manual axial alignment of EM image stacks**  
To create an aligned stack from the serial EM images, use the TrakEM2 plugin in FIJI. Step-by-step instructions can be found [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Axial-alignment-of-WF,-SMLM-and-EM-image-stacks#manual-alignment-with-trakem2)

# D. Correlative image processing: Overlay of LM and EM images  

The previous steps will have generated aligned image stacks from WF, SMLM and EM imaging modes. The final step in the workflow is to register the WF images to the EM images to create a volume CLEM dataset, and the SMLM images to the EM images to create a super resolution volume CLEM dataset.

17. **Prepare SMLM images for transformation**  
   Follow the [instructions here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow). *Note: This step is optional but recommended to ensure better alignment.*

18. **Transform images using the BigWarp plugin in FIJI**  
   Learn how to transform the images with BigWarp [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#transform-images-with-bigwarp)  

19. **Overlay LM images onto EM images**  
   To merge the datasets, follow [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#overlay-images-in-fiji)  

   Refer to the [FAQ](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#faq) for detailed explanations, tips, and troubleshooting guidance.  



