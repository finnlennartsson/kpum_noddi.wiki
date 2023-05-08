# The KPUM NODDI Data Pipeline - overview
The KPUM NODDI data pipeline consist of three parts:
1. Conversion of DICOM data into NIfTI data
2. Visual Quality Control (QC) of NIfTI data
3. dMRI analysis pipeline

The whole data pipeline is summarized in the figure below.
![image](PICs/Data_Pipeline/Processing_Pipeline_-_Flowchart.png)

# File and folder organization
Central to this study is the organization of the data. 

The overall parent directory for this study is the `KPUM_NODDI` folder containing: 
1. DICOM directory
2. Study directory ("studydir")

### The DICOM directory 
It is located in `KPUM_NODDI/DICOM_KPUM_NODDI` which contains:  
    - the rawdata DICOM data  
    HERE PIC OF FOLDER  
    - the pseudo-anonymized DICOM data located in `sourcedata`  
    HERE PIC OF FOLDER  
    
    The `DICOM_KPUM_NODDI` folder harboring all the study's DICOM images, both raw DICOM data and re-organized, pseudo-anonymized DICOM data, is located on the `external HD`.

### The "studydir" 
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

or visualised in the file manager:
![image](PICs/Data_Pipeline/Studydir_folder.png)  

# 1. Conversion of DICOM data into NIfTI data
This is done in 3 steps (A to C):
### A. Exportation of DICOM data from the MRI acquisition  INPUT:  
INPUT:  
OUTPUT:

In the 1st step (A), the raw DICOM images are exported from the scanner to the `external HD`. On the `external HD` the data is a subfodler in the `KPUM_NODDI/DICOM_KPUM_NODDI`.  

The subfolder are given names as `sID_ssID_number_DateMRI`, where 
- `sID = study ID (e.g. 032)`
- `ssID = session ID (MR1 or MR2)`
- `number = exportation number (decided by scanner)`
- `DateMRI = date of MR-scan (format YYYYMMDD)`  

HERE PIC OF SUBFOLDERS

### B. Re-organization and pseudo-anonymization of DICOM data 
INPUT:  
OUTPUT:

The folder and file organization and naming of the raw DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sID_ssID_number_DateMRI` is typically not "human readable". 

In the 2nd step (B), the raw DICOM data is re-organized and psuedo-anonymized so that the folder and file organization and naming becomes "human readable". They are then saved in subfolder `KPUM_NODDI/DICOM_KPUM_NODDI/ses-sID/ses-ssID`

HERE PIC OF SUBFOLDERS

### C. Conversion of DICOM data into NIfTI data
INPUT: The subject's session re-organized and pseudo-anonymized DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/sub-sID/ses-ssID`  
OUTPUT: The subject's session NIfTI data in `KPUM_NODDI/Data/nifti/sub-sI/ses-ssID`

The conversion of the subject's re-organized and pseudo-anonymized session DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/sub-sID/ses-ssID` is done by matching the DICOM series that should be converted into specidi NIfTI files. In cases when multiple DICOM series exists, e.g. re-runs, then the best DICOM series is chosen. If no DICOM series exist or is good enough, the entry is left "blank".   

HERE EXAMPLE

# 2. Visual Quality Control (QC) of NIfTI data
INPUT: The subject's session NIfTI data in `nifti/sub-sI/ses-ssID`
ROUTINE: 
OUTPUT: A QC booking file `nifti/sub-sI/ses-ssID/session_QC.tsv`

The final step for the image data, before entering the dMRI analysis pipeline, is a visual quality control (QC). The reason is to spot datasets with large image artifacts or motion-corruption and which should not be used for the dMRI analysis pipeline.

In the visual QC procedure, all the converted NIfTI images in the `nifti/sub-sID/ses-ssID` are visualized and the quality is noted in book keeping file `nifti/sub-sID/ses-ssID/session_QC.tsv`

# 3.  dMRI analysis pipeline
For data acquired with the ORIG protocol, the pipeline follows standard steps for preprocessing neonatal dMRI data and DTI/DKI/NODDI-parameter estimation using up-to-date procedures.

For data acquired with the NEW protocol, image distortion correction is included in the preprocessing and anatomically constrained CSD-probablistic white-matter fibre tractography is performed. 

An overview of the dMRI pipeline is given in the 1-5 (6-10) below: 
- ORIG/NEW protocol: steps include
1. Preparation of dMRI pipeline
2. dMRI data preprocessing  
(NOTE - NEW protocol includes FSL's TOPUP image distortion correction) 
3. Parameter estimation (DTI/DKI/NODDI)
4. Registration

- NEW protocol: also includes
5. Whole-brain probablistic CSD-tractography 

## Files and Folder  
Data is organised with inspiration/accordning to the FSL eddy-pipeline in the [3rd dHCP data release](https://biomedia.github.io/dHCP-release-notes/structure.html#diffusion-eddy-pipeline).

E.g. in the case of session MR1 of 010
```sh
derivatives/dMRI_op 
	└── sub-010 
    	    └── ses-MR1 
                ├── anat    <= anatomy files
        	    ├── dwi     <= dwi files 
        	    ├── fmap    <= fieldmap (with NEW protocol)
        	    ├── qc      <= QC files (e.g. eddy_quad)
        	    └── xfm     <= transformations between spaces
```
![image](PICs/Data_Pipeline/derivatives_sID_ssID_org.png)

## 1. Preparation for dMRI pipeline
INPUT: `nifti/sub-sID/ses-ssID`
ROUTINE:   
OUTPUT: `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID`

This steps includes copying data from the `nifti` folder into `derivatives` folder.  

In the case of the ORIG protocol, the derivatives-folder is `derivatives/dMRI_op`. In the case of the NEW protocol, the derivatives-folder is `derivatives/dMRI_np`.   

HERE PIC EXAMPLES

### dMRI preprocessing
Preprocessing is performed in `dwi/prepoc` subfolder. The final step is a B0-intensity correction. This can be done on a group-level for the NEW protocol pipeline when the study is closed.  

INPUT: 
OUTPUT: 

HERE PIC EXAMPLES

### DTI estimation

INPUT:  
OUTPUT:  

HERE PIC EXAMPLES

### DKI estimation

INPUT:  
OUTPUT:  

HERE PIC EXAMPLES

### NODDI estimation

INPUT:  
OUTPUT:  

HERE PIC EXAMPLES

### Registration

INPUT:  
OUTPUT:  

HERE PIC EXAMPLES
