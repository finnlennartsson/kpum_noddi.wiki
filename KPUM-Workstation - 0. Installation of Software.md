We decided to go for Windows Subsystem for Linux (WSL) for the Data analysis pipeline!

# Windows Subsystem for Linux
Installed [WSLg](https://learn.microsoft.com/en-us/windows/wsl/) with Ubuntu 22.04 LTS on both Finn's Laptop (Windows 11 Pro) and on KPUM Workstation (Windows 10). 

On the KPUM Workstation, the Linux. The username is set to `radio` (i.e. same user name as in Windows) and the password is the same as in Windows.

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/20

## Keep the Ubuntu installation updated
This is done with the Ubuntu installation in WSL.   

```sh
# In an Ubuntu terminal, write
sudo apt update
# make sure the output is OK, then
sudo apt full-upgrade
```
If this does not work (`sudo apt update` gives error messages) try with
```sh
# In an Ubuntu terminal, write
sudo apt clean && sudo apt autoclean
sudo apt update --fix-missing
sudo apt upgrade
```
## Use CUDA within WSL
To make use of CUDA within WSL, follow [instructions from NVIDIA](https://developer.nvidia.com/cuda/wsl). 

Ideally, the appropriate NVIDIA driver should be installed prior to installing the WSL, but seems to with the reverse order.
More information on using CUDA within WSL are given at [Microsoft - gpu-cuda-in-wsl](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-cuda-in-wsl) and [Ubuntu - gpu on ubuntu on wsl2](https://ubuntu.com/tutorials/enabling-gpu-acceleration-on-ubuntu-on-wsl2-with-the-nvidia-cuda-platform#2-install-the-appropriate-windows-vgpu-driver-for-wsl)


## Install conda in WSL
We install [miniconda3](https://docs.conda.io/en/latest/miniconda.html) (a lighter version of conda) to keep track of the analysis environment. 

Have followed the instructions on https://dev.to/sfpear/miniconda-in-wsl-3642 to install miniconda3.

On Finn's Laptop, installed into $HOME/Software/miniconda3  
On KPUM Workstation, installed into $HOME/miniconda3

### The `kpum_wsl` Conda environment = the KPUM_NODDI study's Conda environment
We create a study-specific conda-environment to use for this study
```
# In an WSL terminal, write
conda create --name kpum_wsl python=3.10
conda activate kpum_wsl
```
For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/22

### Updating conda
You can update conda, including environment, with the command
```
# In an Ubuntu terminal, write
conda update -n base -c defaults conda
```
When doing this update, all packages within the conda seem to have been updated as well. 

However, this is not the case for all packages. E.g. if the package itself has been updated by developers and only the new version will work with the updated conda. This pacakge can then be individually updated according to instructions below (i.e. using the command `conda update [package]`).

## Software installed within conda
We install software within the conda environment `kpum_wsl`. Remember to activiate this first (done automatically when running aliases `KPUM_NODDI` and `KPUM_NODDI_JUPYTER`).
```
conda activate kpum_wsl
```

Remember to update the package once it is installed!
```
conda update [package]
```


### dcm2niix
Install [dcm2niix](https://github.com/rordenlab/dcm2niix) using conda  
```
conda install -c conda-forge dcm2niix
```

### FURY (OPTIONAL - for viusalization with DIPY)
Install [fury](https://fury.gl/) using [conda](https://fury.gl/latest/installation.html)
```
conda install -c conda-forge fury
```

### Jupyter
Installed [Jupyter](https://jupyter.org/) following instructions for [Jupyter installation with(anaconda/)miniconda](https://anaconda.org/anaconda/jupyter)  
```
conda install -c anaconda jupyter
```

### Python packages
#### AMICO
[AMICO](https://github.com/daducci/AMICO) is used for NODDI calculations and installed following [installation instructions](https://github.com/daducci/AMICO/wiki/Installation). AMICO requires the Python-packages [DIPY](dipy.org) (see below and install this before AMICO) and the [SPArse Modeling Software (SPAMS)](http://thoth.inrialpes.fr/people/mairal/spams/). We have already installed DIPY (see below) but not [SPAMS](http://thoth.inrialpes.fr/people/mairal/spams/) which is done following [installation instructions for Linux](http://thoth.inrialpes.fr/people/mairal/spams/downloads.html) making sure to install requirements
```
sudo apt-get -y install libblas-dev liblapack-dev gfortran
pip install spams
pip install dmri-amico -U
```
#### DIPY
[dipy](https://dipy.org) following [suggestions for conda](https://dipy.org)  
```
conda install -c conda-forge dipy
```
#### GLOB 
[glob2](https://github.com/miracle2k/python-glob2/) following [suggestions for conda](https://anaconda.org/conda-forge/glob2)  
```
conda install -c conda-forge glob2
```
#### IPYKERNEL 
[ipykernel](https://pypi.org/project/ipykernel/) following [suggestions for pip](https://pypi.org/project/ipykernel/)  
```
pip install ipykernel
```
#### NUMPY
[numpy](https://numpy.org/) following [suggestions for conda](https://anaconda.org/conda-forge/numpy) 
```
conda install -c conda-forge::numpy
```
or use `pip` if `conda` is taking forever
```
pip install numpy
```
#### OPENPYXL
[openpyxl](https://openpyxl.readthedocs.io/en/stable/) following [suggestions for conda](https://anaconda.org/conda-forge/openpyxl) 
```
conda install conda-forge::openpyxl
```
or use `pip` if `conda` is taking forever
```
pip install openpyxl
```
#### PANDAS
[pandas](https://pandas.pydata.org/) following [suggestions for conda](https://anaconda.org/conda-forge/pandas) 
```
conda install -c conda-forge pandas
```
#### PYDICOM
[pydicom](https://pydicom.github.io/pydicom/dev/index.html#) following [suggestions for conda](https://anaconda.org/conda-forge/pydicom)  
```
conda install -c conda-forge pydicom
```

## Software installed outside of conda
External software within the WSL environment on the KPUM WORKSTATION is installed in `$HOME/software`.

### ANTs
Installed [ANTs](https://github.com/ANTsX/ANTs) into `$HOME/software/ANTs` by building from source using [installation instructions from building from source on github](https://github.com/ANTsX/ANTs/wiki/Compiling-ANTs-on-Linux-and-Mac-OS).Installation was done using the [antsInstallExample](https://github.com/cookpa/antsInstallExample)
 
Note, the binaries needs to be put into to `$PATH`. Done by adding this to `~/.bashrc` (see below).

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/24

### Docker
[Docker](https://www.docker.com/) is installed following instructions for [installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/). Make sure that post-installation steps are done so that docker can be [run by non-root users](https://docs.docker.com/engine/install/linux-postinstall/).

On the KPUM WORKSTATION and Finn's Laptop, the docker daemon does not seem start automatically when the computer is starts. This is a known issues in WSL2, and googling tells me that there are potential solutions (for starting it automatically). 

However, one simple solution is to start it manually.
1. Open a Ubuntu terminal
2. Start the daemon by typing 
```
sudo dockerd
```
The terminal will prompt you for the password for user `radio`.  
3. Open a new Ubuntu terminal and work from this.

### FSL
[FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/) is installed locally into `$HOME/software/fsl` using the `fslinstaller.py`. The installer uses its own miniconda (not our kpum_wsl environment).

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/25

To update FSL, run the update procedures in the `$FSLDIR/bin/update_fsl_release`
```sh
# In an ubuntu terminal write
$FSLDIR/bin/update_fsl_release
```
To update a specific FSL package, then write
```sh
# In an ubuntu terminal write for the specific package (here an example with eddy_qc)
$FSLDIR/bin/update_fsl_package -u fsl-eddy_qc
```

### MRTrix3
Installed [MRTrix3](mrtrix.org) into `$HOME/software/mrtrix3` by building from source and following instructions for [building MRtrix3 from source](https://mrtrix.readthedocs.io/en/latest/installation/build_from_source.html)  

### OpenMAP-Di
Installed [OpenMAP-Di](https://github.com/OishiLab/OpenMAP-Di) following [installation instructions](https://github.com/OishiLab/OpenMAP-Di?tab=readme-ov-file#installation-instructions) with the exception that the installation is done within the `kpum_wsl` conda environment.

The specific instructions are:  
1. Activate the kpum_wsl conda environment
```
conda activate kpum_wsl
```
2. Clone repository into ~/software
```
cd $HOME/software
git clone https://github.com/OishiLab/OpenMAP-Di.git
cd OpenMAP-Di
```
3. Install required Python libraries
```
pip install -r requirements.txt
```
4. Download the pre-trained model using this link. [Link of pretraind model!](https://forms.office.com/Pages/ResponsePage.aspx?id=OPSkn-axO0eAP4b4rt8N7Iz6VabmlEBIhG4j3FiMk75UNkxFRk5IRkY3MjJaNU9POUZBNlNQRzUxVy4u)  
The pretrained model should be placed the `OpenMAP-Di` folder
![image](PICs/Installation/openmap-di_pretrained_model.png)

## Setup us Linux terminal environment on the KPUM WORKSTATION
### ~/.bashrc
The local `.bashrc`-file is modified to automatically mount the external HD (to E: when connected) and to add the installed software above to the `$PATH`
```sh
###########################################################
### USER DEFINED - below 

# automatically mount external HD which is mounted on E:
wsl.exe -u root -e mount -t drvfs E: /mnt/e > /dev/null 2>&1

# ANTs - installed by building from source
# See https://github.com/ANTsX/ANTs/wiki/Compiling-ANTs-on-Linux-and-Mac-OS
# and used https://github.com/cookpa/antsInstallExample
export ANTSPATH=$HOME/software/ANTs/bin/
export PATH=${ANTSPATH}:$PATH

# MRtrix3 installed by building from source
# See https://mrtrix.readthedocs.io/en/latest/installation/build_from_source.html
# MRtrix3 PATH automatically generated by set_path script - do NOT modify:
export PATH="$HOME/software/mrtrix3/bin:$PATH"

```
### ~/.bash_aliases
We also set two useful aliases `KPUM_NODDI` and `KPUM_NODDI_JUPYTER` in the `.bash_aliases`-file.
```sh
#!/bin/bash

# File for setting aliases on KPUM Workstation

alias KPUM_NODDI='
studydir=/mnt/e/Finn/KPUM_NODDI/Data;
conda activate kpum_wsl;
FSLOUTPUTTYPE=NIFTI
if [ -d $studydir ]; then
        cd $studydir;
else
        echo "Could not find $studydir, instead go to $HOME";
        cd $HOME;
fi'

alias KPUM_NODDI_JYPUTER='
codedir=$HOME/KPUM_NODDI/code/kpum_noddi;
conda activate kpum_wsl;
FSLOUTPUTTYPE=NIFTI
if [ -d $codedir ]; then
        echo "Going to $codedir"
        cd $codedir;
        echo "Updating $codedir with latest code from the github-repo https://github.com/finnlennartsson/kpum_noddi.git
        cd .. #go one level below $codedir
        rm -rf $codedir
        git clone https://github.com/finnlennartsson/kpum_noddi.git
        cd $codedir

        echo "Start Jupyter Notebook"
        jupyter-notebook
else
        echo "Could not find $codedir, instead go to $HOME";
        cd $HOME;
fi'
```

