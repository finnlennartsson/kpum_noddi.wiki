Decision to go for a Windows Subsystem for Linux-based for the analysis pipeline!

## Windows Subsystem for Linux
Installing [WSLg](https://learn.microsoft.com/en-us/windows/wsl/) with Ubuntu 22.04 LTS

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/20

## FSL
[FSL]() is installed locally (not in conda kpum_wsl)

For more documentation, see issue https://github.com/finnlennartsson/kpum_noddi/issues/25

## Conda
We install conda/miniconda3 to keep track of the analysis environment, for which we create a study-specific conda environment to install things within
$ conda create --name kpum_wsl python=3.10
$ conda activate kpum_wsl

Under conda kpum_wsl we install 
MRTrix3
ANTs
…


## Within conda

### Python packages
Install [pydicom](https://pydicom.github.io/pydicom/dev/index.html#) following [suggestions for conda](https://anaconda.org/conda-forge/pydicom)
```
$ conda install -c conda-forge pydicom
```
Install [glob2](https://github.com/miracle2k/python-glob2/) following [suggestions for conda](https://anaconda.org/conda-forge/glob2)

```
$ conda install -c conda-forge glob2
```








