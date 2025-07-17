Welcome to the VP-CLEM-KIT wiki!

The VP-CLEM-Kit (Visual Proteomics Correlative Light and Electron Microscopy Kit) is a cost effective, accessible workflow for super resolution volume CLEM. The VP-CLEM-Kit combines sample preparation protocols, hardware for light and electron microscopy, and software for hardware control and image analysis, enabling users to image molecules tagged with fluorescent proteins in the context of cell and tissue architecture. 

The VP-CLEM-Kit can thus reveal the location of proteins in cells and tissues, which can give information about their function in health and disease, and also aid in location of rare biological events for ultrastructural analysis. In the accompanying paper, we demonstrate the utility of the VP-CLEM-Kit by imaging subcellular organelles in HeLa cells, the alpha-synuclein protein aggregates that cause Parkinson's Disease in cortical neurons, and the endothelial cells of blood vessels in biopsies from patients affected by kidney transplant rejection.

CLEM workflows are normally conducted by expert electron microscopists due to the complexities of sample preparation and the requirement for special rooms to house sensitive electron microscopes. The VP-CLEM-Kit is designed to increase access to CLEM since it can used in light microscopy facilities and lower resource settings. The VP-CLEM-Kit also adds technical advances in resolution and volume for CLEM, making it a useful addition to electron microscopy facilities, whether new to CLEM or existing experts.

This wiki contains information about the various steps of the workflow, with links provided in the menu to the right of this page.

The wiki provides a step-by-step guide to setting up and performing experiments with the VP-CLEM-KIT. It contains everything you need to get started in the laboratory, from lists of parts, consumables and reagents, to sample preparation protocols, instructions for building and using microscopes, links to software repositories, and instructions for using software for hardware control and for data processing and analysis. 

Whether you’re new to CLEM or an expert in the field, this resource covers everything you need to get you started.

# 1. Sample preparation

This section contains instructions for preserving fluorescent labels during resin embedding using the easy In Resin Fluorescence (easyIRF) protocol, and for cutting the resulting easyIRF blocks into ultrathin serial sections for downstream imaging with light and electron microscopes.

1. [List of parts, consumables and reagents required for the easyIRF protocol](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/Table%201%20VP-CLEM-KIT%20list%20of%20parts%20with%20costs.pdf)
2. [The easyIRF protocol for cell monolayers](https://dx.doi.org/10.17504/protocols.io.3byl498x8go5/v1)
3. [The easyIRF protocol for tissue]()
4. To serial section the easyIRF blocks, follow [this link](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Serial-sectioning-of-easyIRF-blocks)

# 2. TomoSTORM

1. [Parts list for tomoSTORM](https://github.com/user-attachments/files/20867116/TomoSTORM_part_list.xlsx)

2. Design and build of tomoSTORM light microscope 

    1. **Assemble the _openFrame_**  
   Follow a step-by-step guide to assembling the components of the _openFrame_ modular microscope system, used for TomoSTORM imaging:  
   [Assembly of an _openFrame_](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#assembly-of-an-openframe).

    2. **Build the _openFrame_ System**  
   Once the individual components are assembled, configure the system for imaging by following this guide:  
   [Building an _openFrame_](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#building-an-openframe).

3. Software to control imaging instruction 

   1. **Install &mu;Manager**  
   &mu;Manager 2.0 is the primary software used to control the microscope's hardware components. Learn how to install and configure it here:  
   [Installing &mu;Manager](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#installing-%CE%BCmanager).

    2. **Install the OpenAF Autofocus Plugin**  
   The OpenAF autofocus plugin helps maintain focus during imaging, ensuring high-quality and stable image acquisition. Follow this guide to install it:  
   [Installing OpenAF Autofocus Plugin](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#installing-openaf-autofocus-plugin).

4. **10x tiled imaging in Reflected Light (RL) and Widefield Fluorescence (WF) modes** 
   Low-magnification images provide a broad view of sample sections and help locate regions of interest. Learn how to use &mu;Manager’s MicroMagellan plugin for tiling and image acquisition:  
   [Low Magnification Acquisition](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#low-magnification-acquisition).

1. **Lateral stitching of RL and WF images and overlay** 
   Stitching of low-magnification images produces a single image of all the sections and helps to locate region of interests and to navigate the sample.

   [Lateral stitching](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#Lateral-stitching-of-RL-and-WF-images-and-overlay).

7. **Power titration for imaging in SMLM mode on the tomoSTORM - microscope**
   Determining the optimal power density for SMLM acquisitions:
   [Power Titration](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#Power-Titration).

8. **100x WF acquisition on a section**
   
   How to acquire a WF 100x acquisition on a section:
   [100x Widefield fluorescence (WF) acquisition on a section](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#100x-Widefield-fluorescence-(WF)-acquisition-on-a-section).

9. **SMLM acquisition on the same section**

Learn how to capture images using TomoSTORM, which integrates STORM with array tomography for optimal results:  
   [SMLM acquisition on the same section](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-Acquisition:-TomoSTORM#SMLM-acquisition-on-the-same-section).   

10. SMLM reconstruction 

    1. **Install Python**  
   Follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Installing-Python) to install Python and set up the required environment.

    2. **Localize and Fit Single Molecules**  
   Follow this guide: [Localize and fit single molecules](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#1-spot-localization).

    3. **Filter Localizations and Render the Image**  
       - Use the [Jupyter notebook](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/LM/filter_render.ipynb) to filter localizations, perform analysis, and save rendered images at different magnifications.
       - For an explanation of these steps, refer to the [filtering and rendering guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#2-filter-localizations-and-render-images).

    4. **Optional: Batch Analysis**  
   If analyzing multiple datasets, follow the [batch analysis instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#optional-batch-analysis).

    FAQ
      - For parameter selection, see the guide on [photon conversion parameters](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#photon-conversion-parameters).  
      - For details on magnification in SMLM, read [this explanation](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Light-Microscopy-super-resolution-analysis:-localization-and-filtering#about-magnification-in-smlm).

10. Axial alignment of WF and SMLM images 
    Available Approaches

    1. **Automatic Alignment Using FIJI Plugins**  
       - Use FIJI's built-in plugins for automatic alignment. Follow the detailed instructions [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Z-alignment-of-3D-stacks#automatic-alignment-with-stackreg-or-linear-stack-alignment-with-sift).

    2. **Manual Alignment Using TrakEM2**  
       - For more control, perform a manual alignment with TrakEM2. Step-by-step instructions can be found [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Z-alignment-of-3D-stacks#manual-alignment-with-trakem2).

11. Propagate steps 8 and 10 for all the sections within the same ROI

# 3. Array tomography 

1. Napari install

    1. To install napari, please follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#napari-mass-plugin).  
    1. The napari-mass plugin can be installed using [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#napari-mass-plugin).

2. Tracking sections and fluorescent ROIs from LM to EM - needs more screengrabs to illustrate the process
    1. **Create MASS project**  
  First create a MASS project to store image settings etc, so you can continue at a later time with the same setup. Follow [this explanation](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#napari-mass-interface).  
  The LM image(s) can then be defined and imported [as explained here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#input-tab).  

    1. **Define Regions Of Interest (ROIs) in MASS**  
  Next, sample sections and ROIs can be defined in the napari plugin following [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Napari-MASS-plugin#defining-sample-sections).  
  The ROI data is stored as defined in the MASS project settings.  

3. **Post-staining the sections** to add electron contrast follow [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Post%E2%80%90staining-sections-to-add-electron-contrast).

4. **SBEMimage install on Phenom Pharos**. To install SBEMimage, please follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Installing-SBEMimage).

5. **Array tomography on the Phenom Pharos**
    - To image serial sections in a array tomography format on the Phenon Pharos, follow [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Array-Tomography)

6. **EM image processing: Manual lateral tile stitching**
    - To manually stitch EM image tiles, follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Manual-stitching-with-TrakEM2).

7. **EM Image processing: Manual axial image registration**
    - Perform a manual axial alignment with TrakEM2. Step-by-step instructions can be found [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Z-alignment-of-3D-stacks#manual-alignment-with-trakem2).

# 4. Correlative image processing: Overlay of LM and EM images

  1. **Prepare Super-Resolution (SR) Images for Transformation**  
       - Follow the [instructions here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#bigwarp-controls).  
       - *Note: This step is optional but recommended to ensure better alignment.*

  2. **Transform Images Using BigWarp**  
       - Learn how to transform the images with BigWarp by following [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#2-transform-images-with-bigwarp).  

  3. **Overlay light microscopy (LM) images onto the electron microscopy (EM) images** using [this guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#3-overlay-images-in-fiji).

Refer to the [FAQ](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Image-overlay-workflow#faq) for detailed explanations, tips, and troubleshooting guidance.

