# napari-mass plugin

The **napari-microscopy array section setup (napari-mass)** plugin, source code and notes can be found on github here:  

* napari-mass github page: https://github.com/FrancisCrickInstitute/napari-mass
* Developer installation notes: https://github.com/FrancisCrickInstitute/napari-mass/blob/main/notes/install_notes.md
* Running napari-mass as a container: https://github.com/FrancisCrickInstitute/napari-mass/blob/main/notes/running_containter_how_to.md  


## napari and napari-mass installation  

To create a conda environment and install napari along with its GUI libraries, follow the latest instructions at [this site](https://napari.org/stable/tutorials/fundamentals/installation.html#napari-installation).

To install the napari-mass plugin
* Open napari
* In napari from the top menu select `Plugins`
* In the Plugin Manager search bar, search for `napari-mass`
* Select the napari-mass plugin and select the `Install` button

After installation, a plugin can be found in the Plugins menu called:
**Microscopy Array Section Setup (napari-mass)**


## Workflow for section selection and regions of interest

### Opening napari
1. **Activate the environment**: 
```
conda activate napari-mass-env
``` 
2. **Run napari** 
```
napari
``` 

3. A napari main window will open.

![Napari main window](https://github.com/user-attachments/assets/7adbd70d-ebbf-4583-8455-ba71fb3ca81c]

![napari plugin 4 rois](https://github.com/user-attachments/assets/e985673d-7e3e-4855-afb3-6ce011836c32)


### Create a napari-mass project

3. Once napari main view opens, click plugins **(A)** and then select Microscopy Array Section Setup (MASS) **(B)**. 

<img width="462" height="97" alt="2  Initiate Plugins" src="https://github.com/user-attachments/assets/c78cda2e-25ac-4997-b3b6-ce467b287b4c" />

A tabbed widget will be displayed in the right-hand side of the napari window, with project tab highlighted.

<img width="1512" height="941" alt="3  Initiated widget" src="https://github.com/user-attachments/assets/904a34c4-45e5-49f5-9e59-113dadbde6cb" />

4. Under Project tab **(C)**, create a project folder by selecting the file browser button to the right of the Filename **(D)**.
    * Name the project folder e.g sample name. This is where the created files will be saved. You could also copy the WF/RF image to be used on this folder so that all the files needed are in one place.

<img width="509" height="460" alt="4 Projects" src="https://github.com/user-attachments/assets/5c459783-bcf1-4797-863e-ae8db5da2ff7" />

5. Click initialise project button **(E)**

Notes: In the Project's tab, the user can either create a new project file (as described above) or open an existing project file. Project files store information about which images to use and associated parameters, so that projects can be reopened at a later date.

6. Under Input tab **(F)**, upload the overlaid RF and WF image by selecting the file browser button to the right of Source **(G)**.

<img width="511" height="298" alt="5 Load low mag images" src="https://github.com/user-attachments/assets/51a2d7c7-3787-4b74-84e3-ff9d50f20912" />

7. Click initialise layers button **(H)**. This will load the image(s) and any associated annotations, display the layers in the main view, and enable the relevant layer tabs.

<img width="3023" height="1887" alt="6 Loaded image and associated annotations" src="https://github.com/user-attachments/assets/d066f6f7-ac88-4e6a-a2be-54c6c8528e4e" />

Notes: In the Input tab, the desired layers can be selected by removing any undesired layers. The source images can then be selected using the controls, or alternatively the images can be dragged & dropped into the napari main view window. When using a single-layered image, only Source needs to be set. 

<img width="3021" height="1950" alt="7  Annotations" src="https://github.com/user-attachments/assets/41accd54-6454-4f05-87e7-3b90eec69d66" />

### Annotate section positions using napari-mass

Notes: For napari layer operations such as adding, removing and modifying shapes, please see the general napari user manual [here](https://napari.org/stable/tutorials/fundamentals/viewer.html).

8. Zoom in on the image **(I)** using a mouse wheel, select shape **(J)** and then **(K)** in the napari layer controls window and draw around the edges of section one **(L)**. **Double click to close the shape.**

<img width="1512" height="982" alt="Zoom in and draw" src="https://github.com/user-attachments/assets/760b2a43-2b39-4d8d-a654-83c49bc6dee1" />

9. Copy the first section annotation by selecting one of the shapes in **(M)**, then click on the annotation of the first section **(N)**, then select the copy button in the napari-mass window **(O)**.

<img width="1512" height="982" alt="8 Copy annotation" src="https://github.com/user-attachments/assets/3fc7a01a-981c-44a7-8510-9d2d0a816ebb" />

10. Paste the first section annotation onto other sections in the series by clicking on the main view at the central position of each section to paste the shape.

<img width="1512" height="982" alt="9 Paste annotation" src="https://github.com/user-attachments/assets/03aef558-f928-4cc7-962f-8b39d8c8be1a" />

11. Repeat step 9 and 10 for each of the sections in the series. 

12. When all the sections have been annotated, ensure that the sample layer is still selected on the napari layers window, and then click populate **(P)** button in the template controls in napari-mass. 

<img width="2995" height="1860" alt="11 Populate" src="https://github.com/user-attachments/assets/d6243bca-ecf6-4f44-a079-eb5f486eca09" />

This will populate the template view with the image data extracted from the annotated section outlines.

<img width="1512" height="982" alt="12  Stacked images" src="https://github.com/user-attachments/assets/da0ae1bf-c59f-4d5d-9851-a9d2516e44ae" />

### Modifying sections order

Notes: If the sections annotation were not drawn in order, from section 1 to the end, it is possible to modify the sections order using the instructions in step 13, otherwise proceed to step 14 to define the regions of interest. 
After the sections have been annotated, the section order can be modified using the order mode checkbox in the `Sample` tab in the napari-mass plugin controls window. The current position of a section in the overall order will be shown by a numeric label in the centre of each section. Once re-ordering is started, new numeric labels will be shown in the centre of sections that have been re-ordered. Note that once the re-ordering process has been started, all sections need to be selected to complete the process.**

13. To re-order sections, 
    * Select one of the shape modification modes:
![napari selection modes](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/27bd5a98-40fb-47f8-bb75-d9079b23b9f3)
    * In the napari-mass plugin controls window, select the `Sample` tab and then check the `Order mode` checkbox to activate it
    * Perform a mouse click inside each of the sections in the desired order
    * When all sections have been clicked, select the Order mode checkbox again to deactivate it. This will perform the re-ordering and      redraw the screen when completed.


### Define fluorescent Regions of Interest (ROIs)

Once all sections have been stacked in order in the template view, individual fluorescent ROIs can be selected. The positions of these ROIs will be used to define target regions for subsequent imaging in array tomography mode in SBEMimage software on the Phenom Pharos desktop SEM.  

14. Ensure that the ROI layer is selected on the napari layers window **(Q)**, then select one of the shapes **(R)** and then **(S)**, zoom in on the template view so that the region of interest is clear, then draw around the ROI(s) **(L)**. Making sure you have enough space around it.

15. When selection of fluorescent ROIs is complete, ensure that the ROI layer is still selected in the napari `Layers` window, and click the ‘Propagate’ button in the napari-mass `Template controls` window to propagate the selections to all the sections in the stack.

![napari plugin 4 rois](https://github.com/user-attachments/assets/e985673d-7e3e-4855-afb3-6ce011836c32)

The output data (positions of sections and ROIs) is automatically stored in the folder/file that was selected in the ‘Project’ tab of the napari-mass plugin controls window as a json file (e.g. /mass/data.mass.json). This file can be imported into SBEMimage software to control array tomography image acquisition on the desktop Phenom Pharos SEM.

![napari MASS layout](https://github.com/user-attachments/assets/3dc19484-5e3d-4484-807f-600ae249321f)



