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


## Workflow for section selection and ROIs

### Open napari
1. **Activate the environment**: 
```
conda activate napari-mass-env
``` 
2. **Run napari** 
```
napari
``` 
3. A napari main window will open.

<img width="1512" height="982" alt="1 Napari main window" src="https://github.com/user-attachments/assets/7adbd70d-ebbf-4583-8455-ba71fb3ca81c" />

### Create napari mass project

4. Once napari main view opens, click plugins **(A)** and then select Microscopy Array Section Setup (MASS) **(B)**. 

<img width="462" height="97" alt="2  Initiate Plugins" src="https://github.com/user-attachments/assets/c78cda2e-25ac-4997-b3b6-ce467b287b4c" />

5. A tabbed widget will be displayed in the right-hand side of the napari window, with project tab highlighted.

<img width="1512" height="941" alt="3  Initiated widget" src="https://github.com/user-attachments/assets/904a34c4-45e5-49f5-9e59-113dadbde6cb" />

6. Under Project tab **(C)**, create a project folder by selecting the `[…]` button to the right of `Filename` **(D)**.
    * Name the project folder e.g sample name. This is where the created files will be saved.

<img width="509" height="460" alt="4 Projects" src="https://github.com/user-attachments/assets/5c459783-bcf1-4797-863e-ae8db5da2ff7" />

7. Click `Initialise project` button **(E)**

Note: In the Project's tab, the user can either create a new project file (as described above) or open an existing project file. Project files store information about which images to use and associated parameters, so that projects can be reopened at a later date.

8. Under Input tab **(F)**, upload the overlaid RF and WF image by select the `[…]` button to the right of `Source`**(G)**.

<img width="511" height="298" alt="5 Load low mag images" src="https://github.com/user-attachments/assets/51a2d7c7-3787-4b74-84e3-ff9d50f20912" />


9. Click `Initialise layers` button **(H)**. This will load the image(s) and any associated annotations, display the layers in the main view, and enable the relevant layer tabs.

<img width="1510" height="945" alt="6 Loaded image" src="https://github.com/user-attachments/assets/2bdc04ec-048c-447c-8ca8-03cf645bb463" />

Note: In the `Input` tab, the desired layers can be selected by removing any undesired layers. The source images can then be selected using the controls, or alternatively the images can be 'dragged & dropped' into the napari 'main view' window. When using a single-layered image, only `Source` needs to be set. 

### Annotate section positions and select fluorescent ROIs using napari-mass

For napari layer operations such as adding, removing and modifying shapes, please see the general napari user manual [here](https://napari.org/stable/tutorials/fundamentals/viewer.html)

10. Zoom in on the image **(I)** using a mouse wheel, then select shape **(J)** and then **(H)** using the shape tools in the napari `Layer controls` window to draw around the edges of one of the sections. **Double click to close the shape.**

11. Copy the first section annotation by selecting shape **(I)** of the shape modification modes, then select the layer that contains the annotation of the first section in the `Layers` window, then selecting the `Copy` button in the napari-mass window. 

12. Paste the first section annotation onto other sections in the series by clicking on the main view at the central position of each section to paste the shape.

13. Repeat for each of the sections in the series

![MASS sample controls](https://github.com/user-attachments/assets/6353cff1-6b1a-4bd6-877c-478987eb0bd6)  


4. Populate the `Template view` with the stack of selected sections  
* Select the layer that contains the section annotations in the napari `Layer` window
* Select the ‘Populate’ button in the `Template controls` in napari-mass. This will populate the template view with the image data extracted from the annotated section outlines  

### Modifying section order

After the sections have been annotated, the section order can be modified using the `Order mode` checkbox in the `Sample` tab in the napari-mass plugin controls window. The current position of a section in the overall order will be shown by a numeric label in the centre of each section. Once re-ordering is started, new numeric labels will be shown in the centre of sections that have been re-ordered. Note that once the re-ordering process has been started, all sections need to be selected to complete the process.

To re-order sections, follow this procedure:  

* Select one of the shape modification modes:
![napari selection modes](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/27bd5a98-40fb-47f8-bb75-d9079b23b9f3)
* In the napari-mass plugin controls window, select the `Sample` tab and then check the `Order mode` checkbox to activate it
* Perform a mouse click inside each of the sections in the desired order
* When all sections have been clicked, select the Order mode checkbox again to deactivate it. This will perform the re-ordering and redraw the screen when completed.


### Define fluorescent Regions of Interest (ROIs)

Once all sections have been stacked in order in the `Template view`, individual fluorescent ROIs can be selected. The positions of these ROIs will be used to define target regions for subsequent imaging in array tomography mode in SBEMimage software on the Phenom Pharos desktop SEM.  

* Select a new Roi layer in the napari `Layers` window.
* Select a shape in the napari `Layers tools` window e.g. a polygon:
![napari create shape mode](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/4b6a1b56-4aa6-400d-8757-80d8ef0e5949)
* Click around the fluorescent ROI in the `Template view` to add polygon edges, finally pressing `Escape` on your keyboard to exit polygon creation.
* Repeat this process to select multiple ROIs.
![napari plugin 4 roi](https://github.com/user-attachments/assets/1151cde9-d052-452b-ae0c-1d01f7056674)  
* When selection of fluorescent ROIs is complete, ensure that the Roi layer is still selected in the napari `Layers` window, and click the ‘Propagate’ button in the napari-mass `Template controls` window to propagate the selections to all the sections in the stack.

![napari plugin 4 rois](https://github.com/user-attachments/assets/e985673d-7e3e-4855-afb3-6ce011836c32)

The output data (positions of sections and ROIs) is automatically stored in the folder/file that was selected in the ‘Project’ tab of the napari-mass plugin controls window as a json file (e.g. /mass/data.mass.json). This file can be imported into SBEMimage software to control array tomography image acquisition on the desktop Phenom Pharos SEM.




![napari MASS layout](https://github.com/user-attachments/assets/3dc19484-5e3d-4484-807f-600ae249321f)
Put an image of just the napari interface wilth labels similar to what Joost has but without the loaded image


### Annotate section positions and select fluorescent ROIs using napari-mass

For napari layer operations such as adding, removing and modifying shapes, please see the general napari user manual [here](https://napari.org/stable/tutorials/fundamentals/viewer.html)

10. Zoom in on the image **(I)** using a mouse wheel, then select shape **(J)** and then **(H)** using the shape tools in the napari `Layer controls` window to draw around the edges of one of the sections. **Double click to close the shape.**

![napari plugin 4 sections](https://github.com/user-attachments/assets/5a45ee35-8c87-42b9-aa9f-1368457ac567)

2. Copy the first section annotation by: 
* Selecting one of the shape modification modes:
![napari selection modes](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/27bd5a98-40fb-47f8-bb75-d9079b23b9f3)   
* Selecting the layer that contains the annotation of the first section in the `Layers` window
* Selecting the `Copy` button in the napari-mass window  


3. Paste the first section annotation onto other sections in the series by: 
* Clicking on the main view at the central position of each section to paste the shape
* Repeat for each of the sections in the series

![MASS sample controls](https://github.com/user-attachments/assets/6353cff1-6b1a-4bd6-877c-478987eb0bd6)  


4. Populate the `Template view` with the stack of selected sections  
* Select the layer that contains the section annotations in the napari `Layer` window
* Select the ‘Populate’ button in the `Template controls` in napari-mass. This will populate the template view with the image data extracted from the annotated section outlines  

### Modifying section order

After the sections have been annotated, the section order can be modified using the `Order mode` checkbox in the `Sample` tab in the napari-mass plugin controls window. The current position of a section in the overall order will be shown by a numeric label in the centre of each section. Once re-ordering is started, new numeric labels will be shown in the centre of sections that have been re-ordered. Note that once the re-ordering process has been started, all sections need to be selected to complete the process.

To re-order sections, follow this procedure:  

* Select one of the shape modification modes:
![napari selection modes](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/27bd5a98-40fb-47f8-bb75-d9079b23b9f3)
* In the napari-mass plugin controls window, select the `Sample` tab and then check the `Order mode` checkbox to activate it
* Perform a mouse click inside each of the sections in the desired order
* When all sections have been clicked, select the Order mode checkbox again to deactivate it. This will perform the re-ordering and redraw the screen when completed.


### Define fluorescent Regions of Interest (ROIs)

Once all sections have been stacked in order in the `Template view`, individual fluorescent ROIs can be selected. The positions of these ROIs will be used to define target regions for subsequent imaging in array tomography mode in SBEMimage software on the Phenom Pharos desktop SEM.  

* Select a new Roi layer in the napari `Layers` window.
* Select a shape in the napari `Layers tools` window e.g. a polygon:
![napari create shape mode](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/4b6a1b56-4aa6-400d-8757-80d8ef0e5949)
* Click around the fluorescent ROI in the `Template view` to add polygon edges, finally pressing `Escape` on your keyboard to exit polygon creation.
* Repeat this process to select multiple ROIs.
![napari plugin 4 roi](https://github.com/user-attachments/assets/1151cde9-d052-452b-ae0c-1d01f7056674)  
* When selection of fluorescent ROIs is complete, ensure that the Roi layer is still selected in the napari `Layers` window, and click the ‘Propagate’ button in the napari-mass `Template controls` window to propagate the selections to all the sections in the stack.

![napari plugin 4 rois](https://github.com/user-attachments/assets/e985673d-7e3e-4855-afb3-6ce011836c32)

The output data (positions of sections and ROIs) is automatically stored in the folder/file that was selected in the ‘Project’ tab of the napari-mass plugin controls window as a json file (e.g. /mass/data.mass.json). This file can be imported into SBEMimage software to control array tomography image acquisition on the desktop Phenom Pharos SEM.




![napari MASS layout](https://github.com/user-attachments/assets/3dc19484-5e3d-4484-807f-600ae249321f)
Put an image of just the napari interface wilth labels similar to what Joost has but without the loaded image