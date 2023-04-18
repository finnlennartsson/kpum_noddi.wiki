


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

2. Open Ubuntu terminal

3. Activate KPUM_NODDI_JUPYTER
(KPUM_NODDI)


## Running a notebook
In Jupyter Notebook, navigate to notebook folders

## Re-organization and anonymization of DICOM data 
Done by notebook `dicomdir2sourcedata.ipynb`

## Conversion of DICOM into NIfTI 
Done by notebook `sourcedata2nifti.ipynb`

## QC of NIfTI data
Done by notebook `visualQC_nifti.ipynb`
While doing QC of files, edit tsv-file in Excel

## dMRI pipeline
Done by notebook `dmri_pipeline.ipynb`

