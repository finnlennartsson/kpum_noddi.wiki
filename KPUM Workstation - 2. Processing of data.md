


# File and Folder structure
## KPUM NODDI 
The overall parent directory for this study is the `KPUM_NODDI` folder. This contains the study's folder for raw DICOMs are exported from the scanner and the 

## KPUM_NODDI/DICOM_KPUM_NODDI = Raw DICOM directory 
Raw DICOM images are exported from the scanner and saved in this folder with folder names as `sID_ssID_number_DateMRI`, where 
- `sID = study ID (e.g. 032)`
- `ssID = session ID (MR1 or MR2)`
- `number = exportation number (decided by scanner)`
- `DateMRI = date of MR-scan (format YYYYMMDD)`  

An overview of the procedure is given this image ![image](PICs/Data_Pipeline/DICOM_from_scanner_to_external_HD.png)


## KPUM_NODDI/Data = the study's "studydir"
The study's "studydir" is `KPUM_NODDI/Data`. The files and folders of the "studydir" are organized in a [BIDS-inspired](https://bids.neuroimaging.io/) fashion:
```sh
KPUM_NODDI/Data
    ├── code        <= Any code or misc files you need
    ├── derivatives <= Processed data
    ├── sourcedata  <= DICOM images 
    ├── nifti       <= NIfTI images
    └── sequences   <= Scanning protocols
```
All the processing of the data will been done in this "studydir" and is located on the `external HD`.

# Jupyter Notebooks on the KPUM Workstation
Data is processed using [Jupyter Notebooks](https://jupyter.org/). The notebooks are located in `/code/kpum_noddi/notebooks` 
## Preparation 
1. Connect the External HD
Open a File Explorer and visit the folders you want to work with, e.g. the "studydir" `/KPUM_NODDI/Data` and its subfolders.

2. Open an Ubuntu terminal  
Either by typing "Ubuntu" in and starting Ubuntu terminal App ![image](PICs/Preparation_and_Running_a_Notebook/Ubuntu_Launch1.png)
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

# dMRI pipeline

## 1. Re-organization and anonymization of DICOM data 
Done by notebook `dicomdir2sourcedata.ipynb`

## 2. Conversion of DICOM into NIfTI 
Done by notebook `sourcedata2nifti.ipynb`

## 3. QC of NIfTI data
Done by notebook `visualQC_nifti.ipynb`
While doing QC of files, edit tsv-file in Excel

## 4. Running the dMRI pipeline
Done by notebook `dmri_pipeline.ipynb`

