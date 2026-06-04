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

![Napari main window](https://github.com/user-attachments/assets/7adbd70d-ebbf-4583-8455-ba71fb3ca81c)

### Create a napari-mass project

4. Once napari main view opens, click plugins **(A)** and then select Microscopy Array Section Setup (MASS) **(B)**. 

![Initiate Plugins](https://github.com/user-attachments/assets/c78cda2e-25ac-4997-b3b6-ce467b287b4c)

5. A tabbed widget will be displayed in the right-hand side of the napari window, with **project tab** highlighted.

![Initiated widget](https://github.com/user-attachments/assets/904a34c4-45e5-49f5-9e59-113dadbde6cb)

6. Under Project tab **(C)**, create a project folder by selecting the file browser button to the right of the Filename **(D)**.
    * Name the project folder e.g sample name. This is where the created files will be saved. 

7. Click initialise project button **(E)**

![Projects](https://github.com/user-attachments/assets/5c459783-bcf1-4797-863e-ae8db5da2ff7)

Note: In the Project's tab, the user can either create a new project file (as described above) or open an existing project file. Project files store information about which images to use and associated parameters, so that projects can be reopened at a later date.

8. Copy the overlaid RF/WF image to the project folder created in **step 6** so that all the files needed are in one place.

9. Under Input tab **(F)**, upload the overlaid RF/WF image by selecting the file browser button to the right of Source **(G)**.

10. Click initialise layers button **(H)**. 

![Load low mag images](https://github.com/user-attachments/assets/51a2d7c7-3787-4b74-84e3-ff9d50f20912)

11. This will load the image(s) and any associated annotations in the main view, display the layers, and enable the relevant layer controls/tabs.

![Annotations](https://github.com/user-attachments/assets/41accd54-6454-4f05-87e7-3b90eec69d66)

Note: In the Inputs tab, the desired layers can be selected by removing any undesired layers. The source images can be selected using the controls, or alternatively the images can be dragged & dropped into the napari main view window. When using a single-layered image, only Source needs to be set. 

### Annotate section positions using napari-mass

Note: For napari layer operations such as adding, removing and modifying shapes, please see the general napari user manual [here](https://napari.org/stable/tutorials/fundamentals/viewer.html).

12. Zoom-in on the image **(I)** using a mouse wheel, select shape **(J)** and then **(K)** in the napari layer controls window and draw around the edges of the first section **(L)**. Double click to close the shape.

![Zoom in and draw](https://github.com/user-attachments/assets/760b2a43-2b39-4d8d-a654-83c49bc6dee1)

Note: We advise to draw sections annotation from the first section to the last or if you have partial sections draw the annotation from the first full section and then drag the annotation to the first partial section. It is possible to draw sections annotations randomly and re-order them. For this see step 19.

13. Copy the first section's annotation by selecting one of the shapes in **(M)**, then click on the section annotation drawn on the first section **(N)**, select the copy button in the napari-mass window **(O)**.

![Copy annotation](https://github.com/user-attachments/assets/3fc7a01a-981c-44a7-8510-9d2d0a816ebb)

14. Paste the first section annotation onto other sections in the series in sequence by clicking on the main view at the central position of each section to paste the shape.

![Paste annotation](https://github.com/user-attachments/assets/03aef558-f928-4cc7-962f-8b39d8c8be1a)

15. Making sure that the previous annotation is selected, click the copy button and paste the annotation by clicking in the centre of the next section in the series.

16. Repeat step 15 for all of the sections in the series. 

17. When all the sections have been annotated, ensure that the sample layer is still selected on the napari layers window, then click populate **(P)** button in the template controls. 

![Populate](https://github.com/user-attachments/assets/9b566480-e068-4f73-aa5d-f6ddc5986271)

18. This will populate the template view with the image data extracted from the annotated section outlines **(Q)**.

![Staked images](https://github.com/user-attachments/assets/6dfbc754-b415-486c-992b-2529486bcccc)

Note: If the sections annotation were not drawn in order, from section 1 to the end, it is possible to modify the sections order using the instructions in step 19, otherwise proceed to step 24 to define the regions of interest. 

19. To re-order sections, select one of the shape modification modes **(R)**.
20. In the napari-mass plugin controls layer window, select the sample tab **(S)** then check the order mode checkbox **(T)** to activate    it.
21. The current position of a section in the overall order will be shown by a numeric label in the centre of each section **(U)**.

![Reorder sections](https://github.com/user-attachments/assets/fc5ca141-8ae0-45bc-9362-40bf5e6cdad8)

22. Click inside each of the sections in the series in the desired order, in order to re-order them.  Note that once the re-ordering process has been started, all sections need to be selected to complete the process.
23. When all sections have been clicked, select the order mode checkbox again to deactivate it **(V)**. This will perform the re-ordering and redraw the screen when completed. 
24. Click on Populate **(W)**.

![Uncheck and populate](https://github.com/user-attachments/assets/3fe4a007-e701-41ef-af7d-274d72f38dcb)

### Define fluorescent Regions of Interest (ROIs)

Note: Once all sections have been stacked in order in the template view, individual fluorescent ROIs can be selected. The positions of these ROIs will be used to define target regions for subsequent imaging in array tomography mode in SBEMimage software on the Phenom Pharos desktop SEM.  

25. Ensure that the ROI layer is selected on the napari layers window **(X)**, then select one of the shapes **(Y)** and then **(Z)**, zoom-in on the template view so that the region(s) of interest are clear, then draw around the ROI(s) **($)**, making sure that the ROI(s) is in the centre of the box with generous amount of space around it to make sure that the ROI is contained in all the sections.This will help also in subsequent steps in SBEMimage.

23. When selection of fluorescent ROIs is complete, ensure that the ROI layer is still selected in the napari layers window, and click the propagate button in the napari-mass template controls window **(&)**.

![Draw ROIs](https://github.com/user-attachments/assets/0a5f540b-bc35-4322-86fb-af9652bd04ce)

24. This will propagate the ROI selections to all the sections in the stack.

![Propagated ROIs](https://github.com/user-attachments/assets/6cc2c093-5a2e-4fe5-a374-f454aac3b156)

25. The output data (positions of sections and ROIs) is automatically stored in the folder/file that was selected in the project tab of the napari-mass plugin controls window as a json file (e.g. /mass/data.mass.json). This file can be imported into SBEMimage software to control array tomography image acquisition on the desktop Phenom Pharos SEM.
