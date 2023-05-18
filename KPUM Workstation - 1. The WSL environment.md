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
The "studydir" is located in `KPUM_NODDI/Data`.  

It contains anonymized data and can be located on any device.

The files and folders of the "studydir" are organized in a [BIDS-inspired](https://bids.neuroimaging.io/) fashion:  
```sh
KPUM_NODDI/Data
    ├── atlases     <= Atlases used in the study (e.g. JHU)
    ├── code        <= Any code or misc files you need
    ├── derivatives <= Processed data (i.e. the dMRI pipeline)
    ├── nifti       <= NIfTI images (i.e. the rawdata folder)
    └── sequences   <= Scanning protocols (PDFs of MR-protocols)
```

and in the file manager:
![image](PICs/Data_Pipeline/Studydir_folder.png)  
NOTE - the `sourcedata` folder can be shown in the "studydir" by creating a  symbolic link to `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata`. 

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
