# MRI protocols
## ORIG protocol
The study started using the ORIG protocol. It is a clinical protocol with an additional dMRI sequence used for the KPUM_NODDI study. This is called DKI sequence uses 73 diffusion volumes in 3 shells (1b0, 24b1000 and 48b2000).
![image](PICs/MRI_Protocol/ORIG_protocol.png)
## NEW protocol
From participant with subject ID=035, the ORIG protocol was modified by adding 
- a hi-res T2w sequence ("MCRIB") 
- 6 b0 volumes interspersed into the DKI sequence 
- adding a short sequence with 2 b0 volumes with reversed gradient-polarity (dir-PA)  

The NEW protocol allows for 
- sMRI analysis (including seqmenttion and anatomical parcellation)
- improved and more robust DTI/DKI/NODDI estimations thanks to more b0s spread in time (more robust to motion) 
- distortion correction using FSL's TOPUP + EDDY techniques
 
HERE PIC OF NEW MRI PROTOCOL 

# The data file and folder structure
The overall parent directory for this study is the `KPUM_NODDI` folder. This contains the 
- raw DICOM folder (`KPUM_NODDI/DICOM_KPUM_NODDI`)
- the study's "studydir" (`KPUM_NODDI/Data`) 

HERE PIC OF FOLDERS 

## The Raw DICOM directory (`KPUM_NODDI/DICOM_KPUM_NODDI`)
Raw DICOM images are exported from the scanner and saved as subfodlers in the `DICOM_KPUM_NODDI` folder. The subfolder are given names as `sID_ssID_number_DateMRI`, where 
- `sID = study ID (e.g. 032)`
- `ssID = session ID (MR1 or MR2)`
- `number = exportation number (decided by scanner)`
- `DateMRI = date of MR-scan (format YYYYMMDD)`  

HERE PIC OF SUBFOLDERS

The `DICOM_KPUM_NODDI` folder harboring all the study raw DICOM images is located on the `external HD`.

## The "studydir" (`KPUM_NODDI/Data`)
The study's "studydir" is `KPUM_NODDI/Data`. 

The files and folders of the "studydir" are organized in a [BIDS-inspired](https://bids.neuroimaging.io/) fashion:
```sh
KPUM_NODDI/Data
    ├── atlases     <= Atlases used in the study (e.g. JHU)
    ├── code        <= Any code or misc files you need
    ├── derivatives <= Processed data (i.e. the dMRI pipeline)
    ├── nifti       <= NIfTI images (i.e. the rawdata folder)
    ├── sourcedata  <= DICOM images (re-organized and anonymized)
    └── sequences   <= Scanning protocols (PDFs of MR-protocols)
```

![image](PICs/Data_Pipeline/Studydir_folder.png)  

All the processing of the data will been done in this "studydir" and is located on the `external HD`.


# Data Pipeline

## dMRI Pipeline overview

![image](PICs/Data_Pipeline/Processing_Pipeline_-_Flowchart.png)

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

## Pipeline in detail
## dMRI pipeline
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

### Preparation of dMRI pipeline
This steps includes copying data from the `nifti` folder into `derivatives` folder.  

In the case of the ORIG protocol, the derivatives-folder is `derivatives/dMRI_op`. In the case of the NEW protocol, the derivatives-folder is `derivatives/dMRI_np`.   

INPUT: Study subject's session NIfTI-folder (`nifti/sub-sID/ses-ssID`)  
OUTPUT:  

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
