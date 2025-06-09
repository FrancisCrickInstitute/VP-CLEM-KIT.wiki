The basic requirement for this pipeline is to have Python installed in the computer. One option is to install a package manager that will install python for us. Currently, the best and fastest current package manager are Conda (https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) and Mamba (https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html). Nevertheless other ways to install python can be used if desired.

### Using Mamba

# asldfkjas
## header 2
### header 3
[this is a link](www.crick.ac.uk)
[this is another link](blabla)

To install python from scratch, read the part "how to install Mamba" from the Mamba documentation provided, or follow the instructions in https://github.com/conda-forge/miniforge. Download the installer for Miniforge3 for the specific architecture of the computer. 

Once installed, the command prompt will display the word (base) in front of every prompt, indicating that the environment by default is the base environment, containing the basic libraries to work with Python and is not meant for coding. Python and Mamba allow creating environments, which are isolated "coding" spaces that enable the installation of more advanced libraries. These environments allow you to start afresh without affecting fundamental components if something goes wrong.

### Using Conda

Another popular package manager is Conda. Mamba and conda commands can be used interchangeably for the purposes if this guide. Any command listed in the following manual using `mamba` will work equally well if you use `conda` instead.

### 🎥 Watch this video to get started

[![How to Install Python](https://img.youtube.com/vi/aKGkRPRFIc0/0.jpg)](https://www.youtube.com/watch?v=aKGkRPRFIc0)

*(Click the image to watch the video.)*

## Install the required packages

To localize and reconstruct the blinking fluorophores measured in STORM, you will use the libraries **Picasso** and **Nanopyx**. These need to be installed only once.

**Steps**:

1. **Create a new environment** in the terminal:

```
mamba create --name localize_render python=3.10
```
2. Activate the environment: 
```
mamba activate localize_render
```
3. Install Picasso:
```
pip install picassosr
```
4. Install Nanopyx:
```
pip install nanopyx[jupyter]
```
  * Tip: If you are using `zsh` and this comand does not work, please type 
```
pip install "nanopyx[jupyter]"
```
  * If this did not work again, run 
```
pip install nanopyx
pip install jupyter
```


