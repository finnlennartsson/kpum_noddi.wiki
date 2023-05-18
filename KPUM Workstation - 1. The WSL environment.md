# File and folder organization
Central to this study is the organization of the data. 

The overall parent directory for this study is the `KPUM_NODDI` folder containing: 
1. DICOM directory `KPUM_NODDI/DICOM_KPUM_NODDI`
2. Study directory `KPUM_NODDI/Data`

## The DICOM directory 
It is located in `KPUM_NODDI/DICOM_KPUM_NODDI` and contains:  
    - the rawdata DICOM data located in subfolders  
    HERE PIC OF FOLDER  
    - the pseudo-anonymized DICOM data located in the subfolder `sourcedata`    
    HERE PIC OF FOLDER  
    
The `DICOM_KPUM_NODDI` folder harboring all the study's DICOM images, both raw DICOM data and re-organized, pseudo-anonymized DICOM data, is located on the `external HD`.

## The Study Directory ("studydir") 
The study's `"studydir"` is `KPUM_NODDI/Data`.  

It contains anonymized data and can be located on any device.

The files and folders of the `"studydir"` are organized in a [BIDS-inspired](https://bids.neuroimaging.io/) fashion:  
```
KPUM_NODDI/Data
    ├── atlases     <= Atlases used in the study (e.g. JHU)
    ├── code        <= Any code or misc files you need 
    ├── derivatives <= Processed data (i.e. the dMRI pipeline)
    ├── nifti       <= NIfTI images (i.e. the "rawdata" folder)
    └── sequences   <= Scanning protocols (PDFs of MR-protocols)
```

and in the file manager:
![image](PICs/Data_Pipeline/Studydir_folder.png)  
The `sourcedata`-folder can be shown in the `"studydir"` by creating a  symbolic link to `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata`, as in picture above.

## The Code Directory ("codedir")
The code for this project is gathered in the github repository [kpum_noddi](https://github.com/finnlennartsson/kpum_noddi). 

This can be cloned locally with the following command:
```
git clone https://github.com/finnlennartsson/kpum_noddi.git
```

The natural place for the cloned `kpum_noddi` repository is, as described above, in the `"studydir"/code`. 

However, on the KPUM WORKSTATION, there is an unresolved problem in using the github within WSL and a mounted external HD. The current workaround is to put the `"codedir"` on the local hard drive in `$HOME/KPUM_NODDI/code/kpum_noddi` (i.e. in `/home/radio/KPUM_NODDI/code/kpum_noddi`).

# Jupyter Notebooks on the KPUM Workstation
Data is processed using [Jupyter Notebooks](https://jupyter.org/). The notebooks are located in `KPUM_NODDI/Data/code/kpum_noddi/notebooks` 
## Preparation for running the Jupyter Notebooks
1. Connect the External HD
Open a File Explorer and visit the folders you want to work with in a file manager. The folder you should visit (click/open) are e.g. the "studydir" `/KPUM_NODDI/Data` and its subfolders.

2. Open an Ubuntu terminal  
Either by typing "Ubuntu" in the Search window and then starting the Ubuntu terminal App ![image](PICs/Preparation_and_Running_a_Notebook/Ubuntu_Launch1.png)
or, launch it from the Toolbar 
![image](PICs/Preparation_and_Running_a_Notebook/Ubuntu_Launch2.png)  

3. Start Jupyter-notebook by typing `KPUM_NODDI_JUPYTER` in the terminal
![image](PICs/Preparation_and_Running_a_Notebook/Terminal_Launch.png)  
This launches the Jupyter Notebook in a browser
![image](PICs/Preparation_and_Running_a_Notebook/Notebook_Launch.png)
Navigate to the "notebook" to find all the notesbooks
![image](PICs/Preparation_and_Running_a_Notebook/Notebook_navigate_to_notebook_folder.png)

## Running a Jupyter Notebook
Click on the notebook file (file extension .ipynb) you want to use. This launch the notebook in a new tab and starts running it. 

You can see you active/running notebook in the original Jupyter Notebooks tab. In the "Files" they are marked as "Running" in green.
![image](PICs/Preparation_and_Running_a_Notebook/Notebook_Running_notebooks.png)
and they are listed in the "Running" tab
![image](PICs/Preparation_and_Running_a_Notebook/Notebook_Running_notebooks2.png)

When you are finished running/working the notebook, then press  "Close and Halt" in File tab.
 ![image](PICs/Preparation_and_Running_a_Notebook/Notebook_Close_and_Halt_notebook.png)
It can also by shutdown from "Running" tab by using the "Shutdown" bottom 
 ![image](PICs/Preparation_and_Running_a_Notebook/Notebook_Running_notebooks2.png)

When you are finished working all the notebooks (i.e. you should have "Closed and halted" all the notebooks). You have to shutdown the Jupyter Notebook. This is done by pressing "Quit" in the jupyter tab.
 ![image](PICs/Preparation_and_Running_a_Notebook/Notebook_Quit_Jupyter.png)

# MRview on the KPUM Workstation
[MRview](https://mrtrix.readthedocs.io/en/dev/reference/commands/mrview.html) is MRtrix's image viewer. This is a very versitale and easy-to-use image viewer. 
It can be used for advanced image viewing, like in this example
![image](PICs/Preparation_and_Running_a_Notebook/mrview.png)
but also for viewing e.g. DICOMs.

### Launching MRview
Open a Ubuntu terminal and activate the conda environment KPUM_NODDI and then launching MRview by typing `mrview`.
![image](PICs/Preparation_and_Running_a_Notebook/mrview2.png)
MRview is launched in a separate window.
![image](PICs/Preparation_and_Running_a_Notebook/mrview3.png)

### Loading images in MRview 
To load images, use the "File" tab. 
![image](PICs/Preparation_and_Running_a_Notebook/mrview4.png) and press "Open" to view NIfTI-files (.nii/.nii.gz) or MRtrix's own fileformat (.mif/.mif.gz), or "DICOM import" to select a DICOM folder to import (and view).  

### Viewing images in MRview 
Images are automatically loaded for viewing.
![image](PICs/Preparation_and_Running_a_Notebook/mrview6.png) 

Several goods features (along with their keyboard shortcuts)are found under the tab "View".
![image](PICs/Preparation_and_Running_a_Notebook/mrview7.png) 

I strongly recommend viewing images in "Ortho view" (change to this via the "View" tab or with keyboard shortcut F2). E.g. to spot motion artifacts in axial scans (e.g. DKI) for which artifacts are more easily detected in sagittal and coronal views. 
![image](PICs/Preparation_and_Running_a_Notebook/mrview8.png) 

Sometimes the colourmap is not correct (e.g. `DKI dir-PA` which loads with a RGB colourmap). To change the colormap (to Gray) use the "Colourmap" tab. 
![image](PICs/Preparation_and_Running_a_Notebook/mrview9.png) 

4-dimensional images (e.g. dMRI data) are launched as 3D images with the image volumes along the 4th dimension. To change between the image volumes use "Arrow >" which changes the in the volume index.

Here the 1st volume (with volume index 0) is viewed ![image](PICs/Preparation_and_Running_a_Notebook/mrview10.png) 
and here is the 2nd volume (with volume index 1)  
![image](PICs/Preparation_and_Running_a_Notebook/mrview11.png) 



