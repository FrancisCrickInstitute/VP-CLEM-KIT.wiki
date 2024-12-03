# Installing Python 

The basic requirement for this pipeline is to have Python installed in the computer. One option is to install a package manager that will install python for us. Currently, the best and fastest current package manager are Conda (https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) and Mamba (https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html). Nevertheless other ways to install python can be used if desired.

### Using Mamba

To install pyhton from scratch, read the part "how to install Mamba" from the Mamba documentation provided, or follow the instructions in https://github.com/conda-forge/miniforge. Download the installer for Miniforge3 for the specific architecture of the computer. 

Once installed, the command prompt will display the word (base) in front of every prompt, indicating that the environment by default is the base environment, containing the basic libraries to work with Python and is not meant for coding. Python and Mamba allow creating environments, which are isolated "coding" spaces that enable the installation of more advanced libraries. These environments allow you to start afresh without affecting fundamental components if something goes wrong.

### Using Conda

Another popular package manager is Conda. Mamba and conda commands can be used interchangeably for the purposes if this guide. Any command listed in the following manual using `mamba` will work equally well if you use `conda` instead.

# Super-resolution imaging (SR) reconstruction

Requirements: Picasso, Nanopyx libraries and Python > 3.10

To perform the localization and reconstruction of the blinking fluorophores measured, the libraries Picasso and Nanopyx will be used. First, create a new environment and install the libraries to be used in this section.

1. Open the console/terminal and create a new mamba environment: 

```
mamba create --name localize_render python=3.10
```
2. Activate the environment: `mamba activate localize_render`
3. Install Picasso package using: `pip install picassosr`
4. Install Nanopyx package using: `pip install nanopyx[jupyter]`
    - Tip: If you are using zsh and 4. did not work, please type `pip install "nanopyx[jupyter]"`
    - If this did not work again, run `pip install nanopyx` and then `pip install jupyter`

### Parameter selection and localization

Activate the correct environment with `mamba activate localize_render` and run `picasso localize`. An empty window will open with an option pannel. Open the measurement to analyze by clicking on File --> Open movie. You only need to select one of the "*.ome.tif" files in the folder. If there are several files belonging to the same experiment named '[name]_1.ome.tif', '[name]_2.ome.tif', etc., Picasso will open all of them sequentially and join them into a single file by summing all the frames.

A time stack should open. To navigate in in the image, use left and right arrows. In case the contrast of the image needs to be changed, click on View --> Contrast and select the desired min and max values. Next, to select the localization parameters, click on Analize --> Parameters. To check how the parameters work in the image, enable "Preview". 

<img width="300" alt="picasso_params" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/51c80659-9882-48ec-b7b7-a30a0c956be1">

The important parameters to change are

- **Box side length**: the size of the box used to fit any spot found. A good practice is to have a box size > 3 times the typical size of the  spots. For instance, for a pixel size of 65nm with a PSF of around 200nm of full width at half maximum, a box size of 21 pixels is a safe choice. For a pixel size of 145nm with a PSF of around 200nm of full width at half maximum, boxes between 9 to 13 pixels are a safe option. Note that Picasso only accepts odd numbers for this parameter.
- **Min. Net Gradient**: This is the minimum gradient for a spot to be considered. A good typical value for the samples tried so far oscillates between 900 and 2000. It can be considered as the _sensitivity_ of the algorithm.

In this example, the fitting method is set to "MLE, integrated Gaussian", which has proven efficient in these images. Similarly, to have the correct photon values of the detected spots, input the correct camera parameters in the section "Photon Conversion". The parameters under the category "Photon conversion" are determined by the camera.

#### Optimal parameters

The optimal parameters should maximize the number of valid detections, ensuring that as many single molecules as possible are accurately identified, while minimizing the number of false detections in the background, where no actual molecules are present. In single molecule localization microscopy (SMLM), the goal is to accurately identify the locations of individual molecules within a sample. **Maximizing valid detections** stands for the identification of as many real single molecules as possible. This ensures that all significant data points are captured. **Minimize false detections** in the background stands for reducing the number of incorrect detections in areas where there are no actual molecules. This helps to avoid noise and artifacts in the data, ensuring the results are more accurate and reliable.

![Screenshot 2024-06-17 at 17 42 40](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/86992684-9abb-4414-9c30-457799186316)

Once the correct parameters are set, click on Analize --> Localize. After the analysis is finished, save the results in File --> Save localizations.

#### Photon conversion parameters

These parameters are used to compute the absolute value of photons detected by the camera. Briefly:

- **EM Gain** is a parameter used in EMCCD cameras and is set in the acquisition software. CMOS cameras have EM Gain = 1

- **Baseline** is the average dark camera count.

- To compute the **Sensitivity** parameter, we first need to compute the **Gain** parameter, which is the conversion factor between the electrons and the digital number (DN) output from the camera. It depends on the well capacity of the camera and the bit depth of the camera's Analog-to-digital converter. Both parameters are provided in the camera's datasheet. For instance a camera with a full-well capacity of $7500 e^{-}$, working in 12-bit mode (which represent digital counts from $0$ to $2^{12}=4096$) means that the gain is:

$$ \text{Gain} (e^{-}/DN) = \frac{\text{Full well capacity} (e^{-})}{2^{Bit_{depth}-1}} =\frac{7500}{2^{12}-1}=1.83 $$

Then, **sensitivity** is the inverse of the Gain: 

$$ \text{Sensitivity} = \frac{1}{\text{Gain}} $$

- **Quantum efficiency** is the measure of the effectiveness of the camera converting incident photons into electrons, its value should be provided in the camera's datasheet.

The parameters for the HubScope used in the study are

- EM Gain = 1
- Baseline = 32
- $\text{Gain} (e^{-}/DN)=\frac{7500}{2^{12}-1}=1.83$
- $\text{Sensitivity} (e^{-}/DN) = 1/\text{Gain} = 0.546$
- Quantum efficiency = 0.85
- Pixel size = 145nm

#### Undrift the localizations

During the long imaging sessions required for SMLM, the sample or the microscope may move slightly. This unintentional movement, or "drift," can distort the final image by misplacing the detected positions of the molecules. Drift correction will thus improve the accuracy and reliability of the measurements.

For this, close Picasso localize and open Picasso: Render by typing `picasso render`. Open the localization file (it is a **.hdf5** file) and select Postprocess > Undrift by RCC. For more details on this process, read https://picassosr.readthedocs.io/en/latest/render.html#drift-correction 

### Batch process measurements

The examples provided here are based on the documentation provided in https://picassosr.readthedocs.io/en/latest/cmd.html, which should be consulted in case of doubt or to do a different approach.

To batch process a folder simply type the folder name (or drag in drop into the console), e.g. `python -m picasso localize foldername parameters`. Parameters sould be written in the form `-parameter_name parameter_value`.  Picasso will analyze the folder and process all *.ome.tif files in the folder. If the files have consecutive names (e.g., File.ome.tif, File_1.ome.tif, File_2.ome.tif), they will be treated as one. For instance, the following command will analyze all the Files within the folder /path-to-folder/storm_1/ with the following selected example parameters (the unmentioned parameters are set to default values): 

- method "integrated gaussian" (mle)
- gradient 1000
- Baseline 100
- Sensitivity 0.458
- Quantum Efficiency 0.82
- Box length 27 pixels
- Pixel Size 65nm

```
python -m picasso localize /path-to-folder/storm_1/ -a mle -g 1000 -bl 100 -s 0.458 -qe 0.82 -b 27 --pixelsize 65 --suffix _mle
```

This command will analyse the files in the folder and save the localization files with and without drift correction.

#### Bash scripts (macOS)

To run several folders in a row, one option is to create a bash script.

1- Create a bash file **bash.sh** (the name is not important, but the extension has to be ***.sh**)

2- Fill the file with the commands to access all the folders/files and with the different parameters. For instance, to analyze two different folders with the same parameters, the file should contain

```
conda activate localize_render

python -m picasso localize /path-to-folder1/storm_1/ -a mle -g 1000 -bl 100 -s 0.458 -qe 0.82 -b 27 --pixelsize 65 --suffix _mle

python -m picasso localize /path-to-folder2/storm_1/ -a mle -g 1000 -bl 100 -s 0.458 -qe 0.82 -b 27 --pixelsize 65 --suffix _mle
```

3- In the folder of the file, run `chmod u+x bash.sh` to set it as executable 

4- Run `./bash.sh`, and the terminal will run one by one the commands on the file

#### Bash scripts (Windows)

To run several folders in a row, one option is to create a bash script.

1- Create a bash file **bash.ps1** (the name is not important, but the extension has to be ***.ps1**)

2- Fill the file with the commands to access all the folders/files and with the different parameters. For instance, to analyze two different folders with the same parameters, the file should contain

```
conda activate localize_render

python -m picasso localize /path-to-folder1/storm_1/ -a mle -g 1000 -bl 100 -s 0.458 -qe 0.82 -b 27 --pixelsize 65 --suffix _mle

python -m picasso localize /path-to-folder2/storm_1/ -a mle -g 1000 -bl 100 -s 0.458 -qe 0.82 -b 27 --pixelsize 65 --suffix _mle
```

3- Open Windows PowerShell (https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows)

4- In the folder of the file, run `.\bash.ps1`, and the terminal will run one by one the commands on the file

## Filter localizations and render images

Open the notebook manager by typing `jupyter lab` on the terminal/console. Navigate to the notebook filter_render.ipynb and open it. 

To run the notebook, run the cells one by one by cliking on the buttom play, or "shift+enter" keys. When a small gui appears, interact with it as explained in the notebook. Keep in mind that the images are saved in the folder where is the localizations file.

Alternatively, the functionalities provided by Picasso can also be used, as explained in https://picassosr.readthedocs.io/ in the sections "filter" and "render".

### About magnification in SMLM

When adjusting the magnification of the rendered image in SMLM, it is crucial to consider that this magnification determines the new pixel size. For instance, a magnification factor of 2 will result in pixels that are half the size in each dimension. Consequently, the Gaussian functions representing each fitted localization will be binned four times more densely. The magnification parameter should be chosen based on an estimate of the smallest feature size expected in the sample. According to the Nyquist criterion, this results in a pixel size that is half the size of the smallest feature. Given the resolution capabilities of SMLM and the need to optimize computation time, the pixel size should not be smaller than 10 nm in principle.

<img width="1071" alt="Screenshot 2024-06-17 at 15 09 04" src="https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/assets/72971822/e40cbc3a-8c8f-4d95-9574-b2024f5e6b60">


