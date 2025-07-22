# napari-mass plugin

The **napari-microscopy array section setup (napari-mass)** plugin, source code and notes can be found on github here:  

* napari-mass github page: https://github.com/FrancisCrickInstitute/napari-mass
* Developer installation notes: https://github.com/FrancisCrickInstitute/napari-mass/blob/main/notes/install_notes.md
* Running napari-mass as a container: https://github.com/FrancisCrickInstitute/napari-mass/blob/main/notes/running_containter_how_to.md  


## napari and napari-mass installation  

To install napari along with its GUI libraries use pip:

`python -m pip install napari[all]`

To install the napari-mass plugin
* Open napari
* In napari from the top menu select `Plugins`
* In the Plugin Manager search bar, search for `napari-mass`
* Select the napari-mass plugin and select the `Install` button

After installation, a plugin can be found in the Plugins menu called:
**Microscopy Array Section Setup (napari-mass)**


## Create a napari-mass project

When activating the plugin, a tabbed widget will be displayed in the right-hand side of the napari window.

![napari MASS layout](https://github.com/user-attachments/assets/3dc19484-5e3d-4484-807f-600ae249321f)


### Project tab

On opening napari-mass, the user should either create a new project file or open an existing project file. Project files store information about which images to use and associated parameters, so that projects can be reopened at a later date. To open a project file, select the `[…]` button to the right of `Filename`. After selecting a project file, parameters can be set, and then the `Initialise project` button selected to move to the next tab.

![MASS plugin project](https://github.com/user-attachments/assets/facdc980-323d-4d4e-adcc-000e437a8cd6)


### Input tab

In the `Input` tab, the desired layers can be selected by removing any undesired layers. The source images can then be selected using the controls, or alternatively the images can be 'dragged & dropped' into the napari 'main view' window. When using a single-layered image, only `Source` needs to be set. The layers can then be initialised by selecting the `Initialise layers` button. This will load the image(s) and any associated annotations, display the layers in the main view, and enable the relevant layer tabs.

![MASS plugin input](https://github.com/user-attachments/assets/a537e8c7-a10c-4127-973b-f7adb53f3d01)


### Layers

Each napari-mass layer tab has controls relevant to the corresponding layer.

![MASS plugin sample](https://github.com/user-attachments/assets/bfee4fad-7ef2-4eec-b157-2b1195e36f6c)

Matching layers in napari layer controls.

![napari layer controls](https://github.com/user-attachments/assets/ca44b7c9-2367-46d4-8a74-26abd8129e37)

For napari layer operations such as adding, removing and modifying shapes, please see the general napari user manual [here](https://napari.org/stable/tutorials/fundamentals/viewer.html)

## Annotating section positions and selecting fluorescent ROIs using napari-mass

### Annotating section positions  

1. Use the shape tools in the napari `Layer controls` window to draw around the edge of one of the sections. 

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


### Defining fluorescent Regions of Interest (ROIs)

Now the desired layer for template annotation needs to be selected (e.g. Rois), and shapes can be drawn in the template view in the same way as in the main view. To add a polygon shape, select the create polygon mode:
![napari create shape mode](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/4b6a1b56-4aa6-400d-8757-80d8ef0e5949)

Then click to add polygon edges, finally pressing Escape to exit polygon creation.

![napari plugin 4 roi](https://github.com/user-attachments/assets/1151cde9-d052-452b-ae0c-1d01f7056674)

When done annotating template shapes, while the same layer is selected (e.g. Rois), the bottom ‘Propagate’ button can be selected to propagate the template annotation(s) to all the sections.

![napari plugin 4 rois](https://github.com/user-attachments/assets/e985673d-7e3e-4855-afb3-6ce011836c32)

The output data is automatically stored in the folder/file that was selected on the ‘Project’ tab. (e.g. /mass/data.mass.json). This is the file that can be imported into e.g. SBEMimage.


## Modifying section order

The section order can be modified using the Order mode checkbox in the Sample tab (see the Layer tab screenshot above). This will show the current order by a numeric label in the centre of each section. Once started ordering, new labels are shown in the sections that have been selected so far. Note that once started, all of the sections need to be selected.

* Select one of the shape modification modes:
![napari selection modes](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/7360564/27bd5a98-40fb-47f8-bb75-d9079b23b9f3)
* In the Sample tab select the Order mode checkbox to activate it
* Perform a mouse click inside each of the sections in the desired order
* When all sections have been clicked, select the Order mode checkbox again to deactivate it. This will perform the re-ordering and redraw the screen when completed.


## Define ROIs

* Select Sample layer/tab
* Select Populate button in bottom template view
* Select ROIs layer/tab
* Define ROIs by drawing shapes in template view
* When done, select Propagate button in bottom template view