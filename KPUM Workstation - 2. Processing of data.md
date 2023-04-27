


# File and Folder structure

## DICOM directory 

## The study directory (`/studydir`)
### Organized and anonymized dicom sourcedata (`/sourcedata`)
### /nifti
### /derivatives

## Code directory (`/code`)
 
Problems
See issue 

# Processing of data using WSL on the KPUM Workstation

## Preparation 
1. Connect the external HD
Open a File Explorer and visit the folders you want to work with

2. Open an Ubuntu terminal  
Either by typing "Ubuntu" in and starting Ubuntu terminal App ![image](PICs/Ubuntu_Launch1.png)
or, launch it from the Toolbar 
![image](PICs/Ubuntu_Launch2.png)  

3. Start Jupyter-notebook by typing `KPUM_NODDI_JUPYTER` in the terminal
![image](PICs/Terminal_Launch.png)  
This launches the Jupyter Notebook in a browser
![image](PICs/Notebook_Launch.png)
Navigate to the "notebook" to find all the notesbooks
![image](PICs/Notebook_navigate_to_notebook_folder.png)

## Running a notebook
In Jupyter Notebook, navigate to notebook folders

## 1. Re-organization and anonymization of DICOM data 
Done by notebook `dicomdir2sourcedata.ipynb`

## 2. Conversion of DICOM into NIfTI 
Done by notebook `sourcedata2nifti.ipynb`

## 3. QC of NIfTI data
Done by notebook `visualQC_nifti.ipynb`
While doing QC of files, edit tsv-file in Excel

## 4. Running the dMRI pipeline
Done by notebook `dmri_pipeline.ipynb`

