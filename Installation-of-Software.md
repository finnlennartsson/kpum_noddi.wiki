Decision to go for a Windows Subsystem for Linux-based for the analysis pipeline!

# Windows Subsystem for Linux
Installed [WSLg](https://learn.microsoft.com/en-us/windows/wsl/) with Ubuntu 22.04 LTS on both Finn's Laptop (Windows 11 Pro) and on KPUM Workstation (Windows 10). 

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/20

## Install conda in WSL
We install [miniconda3](https://docs.conda.io/en/latest/miniconda.html) (a lighter version of conda) to keep track of the analysis environment. 

Have followed the instructions on https://dev.to/sfpear/miniconda-in-wsl-3642 to install miniconda3.

On Finn's Laptop, installed into $HOME/Software/miniconda3  
On KPUM Workstation, installed into $HOME/miniconda3

We create a study-specific conda-environment to use for this study
```
# In an WSL terminal, write
conda create --name kpum_wsl python=3.10
conda activate kpum_wsl
```
For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/22

## Software installed within conda
Within the conda environment `kpum_wsl` we install this software

### ANTs
Install [ANTs](https://github.com/ANTsX/ANTs) using conda
```
conda activate kpum_wsl
conda install -c aramislab ants
```
### dcm2niix
Install [dcm2niix](https://github.com/rordenlab/dcm2niix) using conda  
```
conda install -c conda-forge dcm2niix
```

### Jupyter
Installed [Jupyter](https://jupyter.org/) following instructions for [Jupyter installation with(anaconda/)miniconda](https://anaconda.org/anaconda/jupyter)  
```
conda activate kpum_wsl
conda install -c anaconda jupyter
```

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/19

### MRTrix3
Installed [MRTrix3](mrtrix.org) following instructions for [MRtrix3 installation with (anaconda/)miniconda](https://www.mrtrix.org/download/linux-anaconda/)  
```
conda activate kpum_wsl
conda install -c mrtrix3 mrtrix3 
conda update -c mrtrix3 mrtrix3
```

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/19


### Python packages installed within conda
[pydicom](https://pydicom.github.io/pydicom/dev/index.html#) following [suggestions for conda](https://anaconda.org/conda-forge/pydicom)  
```
conda install -c conda-forge pydicom
```
[glob2](https://github.com/miracle2k/python-glob2/) following [suggestions for conda](https://anaconda.org/conda-forge/glob2)  
```
conda install -c conda-forge glob2
```
[pandas](https://pandas.pydata.org/) following [suggestions for conda](https://anaconda.org/conda-forge/pandas) 
```
conda install -c conda-forge pandas
```
## Software installed outside of conda

### FSL
[FSL]() is installed locally (not in conda kpum_wsl)

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/25

## Setup us Linux terminal environment
### ~/.bashrc
### ~/.bash_aliases
```sh
#!/bin/bash

# File for setting aliases

alias KPUM_NODDI='
studydir=/mnt/s/Research/Projects/KPUM_NODDI/Data;
conda activate kpum_wsl;
FSLOUTPUTTYPE=NIFTI
if [ -d $studydir ]; then
        cd $studydir;
else
        echo "Could not find $studydir, instead go to $HOME";
        cd $HOME;
fi'
```