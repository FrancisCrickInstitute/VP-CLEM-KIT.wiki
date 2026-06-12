This guide explains how to detect and filter single molecule localisations from a tomoSTORM experiment to create a super-resolution image.

## Requirements 

You need the following software and tools: 
 
- **Picasso** and **Nanopyx** libraries  
- **Python** (version 3.10 or higher)  

Follow [these instructions](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Installing-Python) to set up Python and the required libraries.


# 1. Spot localisation

### 🎥 Spot Localisation Video Tutorial

Watch this video to get started on the different steps of the process explained below. 

[![How to do spot localisation](https://img.youtube.com/vi/uoVVcyfaDkU/0.jpg)](https://www.youtube.com/watch?v=uoVVcyfaDkU)

*(Click the image to watch the video)*

## Process the blinking image

1. **Activate the environment**: 
```
mamba activate localize_render
``` 
2. **Run Picasso** 
```
picasso localize
``` 
This will open a window.

3. **Open your STORM data**: Go to `File > Open movie`, then select one of the `*.ome.tif` files. Picasso will automatically combine all related files (e.g., `[name]_1.ome.tif`, `[name]_2.ome.tif`) into a single time stack.

4. **Adjust image contrast (if needed)**: Navigate to `View > Contrast` and set the minimum and maximum values.

5. **Set Localization Parameters**: Go to `Analyze > Parameters`. Use the "Preview" feature to see how the parameters affect the image.

<img width="300" alt="picasso_parameters" src="https://github.com/user-attachments/assets/d0ca3ea9-7d9f-44de-a169-684a6dc13723" />

6. Once the correct parameters are set, click on `Analize > Localize`. After the analysis is finished, save the results in `File > Save localizations`.


### Parameter selection and localisation

Key parameters to adjust:

* **Box side length**: Size of the box used to fit detected spots.
    * Ensure the box size is at least 3× the spot size.
    * Example: For a pixel size of 65 nm and a spot size (PSF) of 200 nm, use a box size of 21 pixels. For a pixel size of 145 nm, use 9–13 pixels.
    * _Important_: The box size must be an odd number.
* **Min. Net Gradient**: The minimum gradient required to recognize a spot.
    * Suggested range: 900–2000. Higher values reduce noise but might miss faint spots.
* **Fitting Method**: Use "MLE, integrated Gaussian" for efficient fitting.
* **Photon Conversion Parameters**: Enter your camera-specific values to get accurate photon counts. Details on these parameters are explained in the [FAQ](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Localise-and-fit-single-molecules#photon-conversion-parameters) section.

You can [use this](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Localise-and-fit-single-molecules#optimal-parameters) as a guide to look for your optimal parameters.

### Undrift the localisations

During long imaging sessions, slight movements (drift) can distort results. Correct this by:

1. Closing `Picasso: Localize`.
2. Opening `Picasso: Render` via:
```
picasso render
```
Load the localisation file (`.hdf5`).
Go to `Postprocess > Undrift by RCC`. For more information, see the [Picasso documentation](https://picassosr.readthedocs.io/en/latest/render.html#drift-correction).

### 🎥 Undrift Video Tutorial

Watch this video to learn how to correct the drift. 

[![How to Undrift](https://img.youtube.com/vi/jNttDbdg7vM/0.jpg)](https://www.youtube.com/watch?v=jNttDbdg7vM)

*(Click the image to watch the video)*

# 2. Filter localisations and render images

0. Download the notebook and the required side functions [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/archive/refs/tags/v0.0.1.zip)
    - For testing, download the example dataset [here](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/LM/example_data_hubscope)
1. Open the notebook manager:
```
jupyter lab
```
2. Navigate to the `filter_render.ipynb` notebook and open it. Ensure that the `function_scripts` folder is located in the same directory as the notebook.
3. Run each cell by clicking "Play" or pressing `Shift + Enter`.
4. Interact with the GUI as described in the notebook.

Filtered images will be saved in the same folder as your localisation file.

Alternatively, use Picasso's built-in filter and render tools: [Picasso Documentation](https://picassosr.readthedocs.io/en/latest/).

### 🎥 Filter and Render Video Tutorial

Watch this video to get started with the various steps of the process explained below. 

[![How to Filter and Render](https://img.youtube.com/vi/rtNpmQzQY1Y/0.jpg)](https://www.youtube.com/watch?v=rtNpmQzQY1Y)

*(Click the image to watch the video)*

# Optional: Batch analysis

The examples provided here are based on the documentation provided in https://picassosr.readthedocs.io/en/latest/cmd.html, which should be consulted in case of doubt or to do a different approach.

To batch process a folder simply type the folder name (or drag and drop into the console), e.g. `python -m picasso localize foldername parameters`. Parameters should be written in the form `-parameter_name parameter_value`.  Picasso will analyse the folder and process all `*.ome.tif` files in the folder. If the files have consecutive names (e.g., `File.ome.tif`, `File_1.ome.tif`, `File_2.ome.tif`), they will be treated as one. For instance, the following command will analyse all the Files within the folder `/path-to-folder/storm_1/` with the following selected example parameters (the unmentioned parameters are set to default values): 

- Method "integrated gaussian" (mle)
- Gradient 2000
- Baseline 32
- Sensitivity 0.546
- Quantum Efficiency 0.85
- Box length 11 pixels
- Pixel Size 145nm 

Example command:

```
python -m picasso localize /path-to-folder/storm_1/ -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle
```

This command will analyse the files in the folder and save the localisation files with and without drift correction.

For a step by step workflow for batch processing a folder, please follow the steps below.

1. Get the path of the folder with the images (called path-to-folder in this guide). Alternatively, drag and drop the folder with the images to be analysed in the console, you'll get the path.
2. Perform step 1 - 5 under [Process the blinking image](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Localise-and-fit-single-molecules#process-the-blinking-image) above.
3. Open a TextEdit document and copy the command below.

```
python -m picasso localize /path-to-folder/storm_1/ -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle
```
4. Replace the "path-to-folder" with the pathname in step 1, the `gradient` and `box length` with the parameters determined in step 2. For example the line below will be a complete script to analyse section 4.

```
python -m picasso localize /Users/lumkwad/Desktop/EM04788_03_Substrate_05/EM04788_02_Substrate_05/Analysis/section4/roi2/storm_1 -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle
```
5. Determine the parameters for all the sections and add them to the TextEdit document, see example below.

```
python -m picasso localize /Users/lumkwad/Desktop/EM04788_03_Substrate_05/EM04788_02_Substrate_05/Analysis/section4/roi2/storm_1/ -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle
python -m picasso localize /Users/lumkwad/Desktop/EM04788_03_Substrate_05/EM04788_02_Substrate_05/Analysis/section5/roi2/storm_1 -a mle -g 2500 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle
python -m picasso localize /Users/lumkwad/Desktop/EM04788_03_Substrate_05/EM04788_02_Substrate_05/Analysis/section6/roi2/storm_1 -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle

```
6. Save the TextEdit document with any filename you like and **end it with `.sh`** extension.

7. Drag and drop the `filename.sh` to the terminal and press enter. This command will analyse the files in the folder and save the localisation files with and without drift correction.

### Automating with scripts

#### Bash scripts (macOS)

To run several folders in a row, one option is to create a bash script.

1. Create a bash file `bash.sh` (the name is not important, but the extension has to be `*.sh`)

2. Fill the file with the commands to access all the folders/files and with the different parameters. For instance, to analyse two different folders with the same parameters, the file should contain

```
conda activate localize_render

python -m picasso localize /path-to-folder1/storm_1/ -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle

python -m picasso localize /path-to-folder2/storm_1/ -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle
```

3. In the folder of the file, set the file as executable by running
```
chmod u+x bash.sh
```

4. Running the following command, the terminal will run one by one the commands on the file:
```
./bash.sh
```

#### Bash scripts (Windows)

To run several folders in a row, one option is to create a bash script.

1. Create a bash file `bash.ps1` (the name is not important, but the extension has to be `*.ps1`)

2. Fill the file with the commands to access all the folders/files and with the different parameters. For instance, to analyse two different folders with the same parameters, the file should contain

```
conda activate localize_render

python -m picasso localize /path-to-folder1/storm_1/ -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle

python -m picasso localize /path-to-folder2/storm_1/ -a mle -g 2000 -bl 32 -s 0.546 -qe 0.85 -b 11 --pixelsize 145 --suffix _mle
```

3. Open Windows PowerShell (https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows)

4. In the folder of the file, run the following command. The terminal will run one by one the commands on the file:
```
.\bash.ps1
```

# FAQ

## Optimal parameters

The optimal parameters should maximise the number of valid detections, ensuring that as many single molecules as possible are accurately identified, while minimising the number of false detections in the background, where no actual molecules are present. In single molecule localisation microscopy (SMLM), the goal is to accurately identify the locations of individual molecules within a sample. **Maximising valid detections** stands for the identification of as many real single molecules as possible. This ensures that all significant data points are captured. **Minimise false detections** in the background stands for reducing the number of incorrect detections in areas where there are no actual molecules. This helps to avoid noise and artifacts in the data, ensuring the results are more accurate and reliable.

![Screenshot 2024-06-17 at 17 42 40](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/86992684-9abb-4414-9c30-457799186316)

## Photon conversion parameters

These parameters are used to compute the absolute value of photons detected by the camera. Briefly:

- **EM Gain** is a parameter used in EMCCD cameras and is set in the acquisition software. CMOS cameras have EM Gain = 1

- **Baseline** is the average dark camera count.

- To compute the **Sensitivity** parameter, we first need to compute the **Gain** parameter, which is the conversion factor between the electrons and the digital number (DN) output from the camera. It depends on the well capacity of the camera and the bit depth of the camera's Analog-to-digital converter. Both parameters are provided in the camera's datasheet. For instance a camera with a full-well capacity of $7500 e^{-}$, working in 12-bit mode (which represent digital counts from $0$ to $2^{12}=4096$) means that the gain is:

$$ \text{Gain} (e^{-}/DN) = \frac{\text{Full well capacity} (e^{-})}{2^{Bit_{depth}-1}} =\frac{7500}{2^{12}-1}=1.83 $$

Then, **sensitivity** is the inverse of the Gain: 

$$ \text{Sensitivity} = \frac{1}{\text{Gain}} $$

- **Quantum efficiency** is the measure of the effectiveness of the camera converting incident photons into electrons, its value should be provided in the camera's datasheet.

The parameters for the tomoSTORM microscope used in this study are:

- EM Gain = 1
- Baseline = 32
- $\text{Gain} (e^{-}/DN)=\frac{7500}{2^{12}-1}=1.83$
- $\text{Sensitivity} (e^{-}/DN) = 1/\text{Gain} = 0.546$
- Quantum efficiency = 0.85
- Pixel size = 145 nm


## About magnification in SMLM

For clarity, it should be noted that when describing "magnification" in this context, we are referring to an up-sampling in the number of pixels in the super-resolved reconstruction vs the the number of pixels in the original camera image of the same ROI, as opposed to an actual optical magnification.

When adjusting the magnification of the rendered image in SMLM, it is crucial to consider that this magnification determines the new pixel size. For instance, a magnification factor of 2 will result in pixels that are half the size in each dimension. Consequently, the Gaussian functions representing each fitted localisation will be binned four times more densely. The magnification parameter should be chosen based on an estimate of the smallest feature size expected in the sample. According to the Nyquist criterion, this results in a pixel size that is half the size of the smallest feature. Given the resolution capabilities of SMLM and the need to optimise computation time, the pixel size should not be smaller than 10 nm in principle.

<img width="1071" alt="Screenshot 2024-06-17 at 15 09 04" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/e40cbc3a-8c8f-4d95-9574-b2024f5e6b60">


