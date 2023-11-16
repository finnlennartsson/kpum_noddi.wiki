# The KPUM NODDI Data Pipeline - overview
The KPUM NODDI data pipeline consist of three parts:
1. Conversion of DICOM data into NIfTI data
2. Visual Quality Control (QC) of NIfTI data
3. dMRI analysis pipeline

The whole data pipeline is summarized in the figure below.
![image](PICs/Data_Pipeline/Processing_Pipeline_-_Flowchart.png)


# 1. Conversion of DICOM data into NIfTI data
This is done in 3 steps (A to C):
### A. Exportation of DICOM data from the MRI acquisition  
INPUT: 
- DICOMs from the MR-console (or from SECTRA-PACS)    

OUTPUT:   
- DICOM images in `KPUM_NODDI/DICOM_KPUM_NODDI/sID_ssID_number_DateMRI`  

The raw DICOM data is exported from the MR-scanner/console to the DICOM directoy `KPUM_NODDI/DICOM_KPUM_NODDI` on the `external HD`. 

Each subject's session data is saved in subfolders with name `sID_ssID_number_DateMRI`, where 
- `sID = study ID (e.g. 032)`
- `ssID = session ID (MR1 or MR2)`
- `number = exportation number (decided by scanner)`
- `DateMRI = date of MR-scan (format YYYYMMDD)`  

Here are some examples  
002/MR1
![image](PICs/Data_Pipeline/scanner2dicom.png)
035/MR1
![image](PICs/Data_Pipeline/scanner2dicom2.png)
037/MR1
![image](PICs/Data_Pipeline/scanner2dicom3.png)
The differences in subfolders above relates to when the exportation was done.

The organisation of the files and folders is **not** "human readable".

Here are the subfolders for  
037/MR1
```
DICOM_KPUM_NODDI/037_MR1_8461256_20230413
└── 20230413
    └── 15470000
        ├── 47400000
        ├── 47400001
        ├── 47400002
        ├── 47400003
        ├── 47400004
        ├── 47400005
        ├── 47400006
        ├── 47400007
        ├── 47400008
        ├── 47400009
        └── 47400010
```
which in turn contains the DICOM, as in the first of these subfolder

```
ls 20230413/15470000/47400000
37274695  37278593  37279265  37280050  37280722  37281433  37282105  37282777  37283530  37284202  37284907  37285579
37274711  37278609  37279281  37280066  37280738  37281449  37282121  37282793  37283546  37284218  37284923  37285595
37277953  37278625  37279297  37280082  37280754  37281465  37282137  37282809  37283562  37284234  37284939  37285611
37277969  37278641  37279313  37280098  37280770  37281481  37282153  37282825  37283578  37284250  37284955  37285627
37277985  37278657  37279329  37280114  37280786  37281497  37282169  37282841  37283594  37284266  37284971  37285643
37278001  37278673  37279345  37280130  37280802  37281513  37282185  37282857  37283610  37284282  37284987  37285659
37278017  37278689  37279361  37280146  37280818  37281529  37282201  37282954  37283626  37284298  37285003  37285675
37278033  37278705  37279377  37280162  37280834  37281545  37282217  37282970  37283642  37284314  37285019  37285691
37278049  37278721  37279393  37280178  37280850  37281561  37282233  37282986  37283658  37284330  37285035  37285707
37278065  37278737  37279409  37280194  37280866  37281577  37282249  37283002  37283674  37284346  37285051  37285723
37278081  37278753  37279425  37280210  37280882  37281593  37282265  37283018  37283690  37284362  37285067  37285739
37278097  37278769  37279441  37280226  37280898  37281609  37282281  37283034  37283706  37284378  37285083  37285755
37278113  37278785  37279457  37280242  37280914  37281625  37282297  37283050  37283722  37284394  37285099  37285771
37278129  37278801  37279473  37280258  37280930  37281641  37282313  37283066  37283738  37284410  37285115  37285787
37278145  37278817  37279489  37280274  37280946  37281657  37282329  37283082  37283754  37284426  37285131  37285803
37278161  37278833  37279505  37280290  37280962  37281673  37282345  37283098  37283770  37284442  37285147  37285819
37278177  37278849  37279634  37280306  37280978  37281689  37282361  37283114  37283786  37284458  37285163  37285835
37278193  37278865  37279650  37280322  37280994  37281705  37282377  37283130  37283802  37284474  37285179  37285851
37278209  37278881  37279666  37280338  37281010  37281721  37282393  37283146  37283818  37284490  37285195  37285867
37278225  37278897  37279682  37280354  37281026  37281737  37282409  37283162  37283834  37284506  37285211  37285883
37278241  37278913  37279698  37280370  37281042  37281753  37282425  37283178  37283850  37284522  37285227  37285899
37278257  37278929  37279714  37280386  37281058  37281769  37282441  37283194  37283866  37284538  37285243  37285915
37278273  37278945  37279730  37280402  37281074  37281785  37282457  37283210  37283882  37284611  37285259  37285931
37278289  37278961  37279746  37280418  37281090  37281801  37282473  37283226  37283898  37284624  37285275  37285947
37278305  37278977  37279762  37280434  37281106  37281817  37282489  37283242  37283914  37284637  37285291  37285963
37278321  37278993  37279778  37280450  37281122  37281833  37282505  37283258  37283930  37284650  37285307  37285979
37278337  37279009  37279794  37280466  37281138  37281849  37282521  37283274  37283946  37284663  37285323  37285995
37278353  37279025  37279810  37280482  37281154  37281865  37282537  37283290  37283962  37284676  37285339  37286011
```
To make things easier, we start by re-organising and renaming these (step B).

### B. Re-organization and pseudo-anonymization of DICOM data 
INPUT: 
- DICOM images in `KPUM_NODDI/DICOM_KPUM_NODDI/sID_ssID_number_DateMRI` 

OUTPUT:  
- Re-organized and pseudo-anonymized DICOM images in `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/ses-sID/ses-ssID`

The folder and file organization and naming of the raw DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sID_ssID_number_DateMRI` is typically not "human readable". 

In this step, the raw DICOM data is re-organized and psuedo-anonymized so that the folder and file organization and naming becomes "human readable". They are then saved in subfolder `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/ses-sID/ses-ssID`

In the example of subject 037 and session MR1 we get:

```sh
sourcedata/sub-037/ses-MR1/
├── s01_SURVEY_H32
├── s02_SURVEY_FLASH_SAG
├── s03_FLAIR_TRA_FS
├── s04_T2W_TRA
├── s05_FLAIR_TRA_FS
├── s06_T2W_MCRIB
├── s07_MPRAGE
├── s08_T2starW_COR
├── s09_MPRAGE
├── s100_MPRAGE
├── s10_SWI_TRA
├── s11_SWI_TRA
├── s12_FLAIR_TRA_FS
├── s13_DTI_2.5mm_iso
├── s14_DTI_2.5mm_iso
├── s15_DTI_2.5mm_iso
├── s16_DTI_2.5mm_iso
├── s17_DTI_2.5mm_iso
├── s18_DTI_2.5mm_iso
├── s19_T2W_MCRIB
├── s20_T2W_MCRIB
├── s21_DKI_2.5mm_NODDI_dir-PA_2dir_0
├── s22_DKI_2.5mm_NODDI_dir-AP_79dir_0_1000_2000
├── s23_DKI_2.5mm_NODDI_dir-PA_2dir_0
├── s24_MPRAGE
└── s99_Phoenix_Document
```
or in file manager
![image](PICs/Data_Pipeline/dicom2sourcedata.png)


### C. Conversion of DICOM data into NIfTI data
INPUT:  
- Re-organized and pseudo-anonymized DICOM images in `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/sub-sID/ses-ssID`  

OUTPUT:  
- NIfTI images `KPUM_NODDI/Data/nifti/sub-sID/ses-ssID`
- TSV-conversion file in `KPUM_NODDI/Data/nifti/sub-sID/ses-ssID`:  
`sub-sID_ses-ssID_sourcedata2nifti.tsv`

The conversion of the subject's re-organized and pseudo-anonymized session DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/sub-sID/ses-ssID` is done by matching the DICOM series that should be converted into specific NIfTI files. In cases when multiple DICOM series exists (e.g. re-runs or for the `DKI dir-PA` in the NEW protocol), then the best DICOM series is chosen. If no DICOM series exist or is good enough, the entry is left "blank".   

This results in a BIDS-like organization and naming of the NIfTI data in `KPUM_NODDI/Data/nifti/sub-sID/ses-ssID`.

NOTE - the dMRI data gets tagged with `_dir-AP_` as it is acquired with phase-encoding direction A -> P. The NEW protocol contains series with reveresed phase-encoding direction (tagged in filename with `_dir-PA_`) and are saved in `fmap` folder

In the example of subject 037 and session MR1 we get:
```sh
nifti/sub-037/ses-MR1/
├── anat
│   ├── sub-037_ses-MR1_FLAIR.json
│   ├── sub-037_ses-MR1_FLAIR.nii
│   ├── sub-037_ses-MR1_acq-mcrib_T2w.json
│   ├── sub-037_ses-MR1_acq-mcrib_T2w.nii
│   ├── sub-037_ses-MR1_acq-mprage_T1w.json
│   ├── sub-037_ses-MR1_acq-mprage_T1w.nii
│   ├── sub-037_ses-MR1_acq-swi_T2starw.json
│   ├── sub-037_ses-MR1_acq-swi_T2starw.nii
│   ├── sub-037_ses-MR1_acq-swi_rec-mnip_T2starw.json
│   └── sub-037_ses-MR1_acq-swi_rec-mnip_T2starw.nii
├── dwi
│   ├── sub-037_ses-MR1_dir-AP_dwi.bval
│   ├── sub-037_ses-MR1_dir-AP_dwi.bvec
│   ├── sub-037_ses-MR1_dir-AP_dwi.json
│   └── sub-037_ses-MR1_dir-AP_dwi.nii
├── fmap
│   ├── sub-037_ses-MR1_dir-PA_epi.json
│   └── sub-037_ses-MR1_dir-PA_epi.nii
├── logs
├── session_QC.tsv
└── sub-037_ses-MR1_sourcedata2nifti.tsv
```
or in file manager
![image](PICs/Data_Pipeline/sourcedata2nifti.png)

The generated TSV-file keeps track of which images that has been converted. 

# 2. Visual Quality Control (QC) of NIfTI data
INPUT: 
- NIfTI images in `nifti/sub-sID/ses-ssID`    

OUTPUT: 
- QC book-keeping file `nifti/sub-sID/ses-ssID/session_QC.tsv`

The final step for the image data, before entering the dMRI analysis pipeline, is a visual quality control (QC). The reason is to spot datasets with large image artifacts or motion-corruption and which should not be used for the dMRI analysis pipeline. The QC also notes which dMRI b0-vols that should be used as PE-revPE pairs for the fieldmap.

In the visual QC procedure, all the converted NIfTI images in the `nifti/sub-sID/ses-ssID` are visualized and the quality is noted in book keeping file `nifti/sub-sID/ses-ssID/session_QC.tsv`. This `session_QC.tsv` file is the output of the QC procedure.

In the example of subject 035 and session MR1, this is how the `session_QC.tsv` file can look after visual QC-assessment and editing of the tsv-file:
![image](PICs/Data_Pipeline/session_QC.png)

For each image (listed in column 3 = filename), a value should be entered in the "qc_pass_fail" column (column 4). 
Acceptable valuse are:
- qc_pass_fail = 1  - the image has good enough quality for further analysis  
- qc_pass_fail = 0.5 = image quality sub-optimal but probably good enough  for further analysis  
- qc_pass_fail = 0 = poor image quality, should not be used for further analysis

The person performing the visual QC should enter his/her  initials in "qc_signature" column (column 5). E.g. `FL`, `KA` or `FL_and_KA`.

The dMRI file that corresponds to the `DKI dir-AP` data that should be used for the dMRI analysis pipeline be noted with "1" in "dMRI_DKI" column (column 6). 

The "volume index" for the b0 with the best quality for both `DKI dir-AP` data (ORIG or NEW protocol) and `DKI dir-PA` data (NEW protocol only) should be entered in columns "dMRI_vol_for_b0AP" (column 8) and "dMRI_vol_for_b0PA" (column 9) respectively. 

# 3.  dMRI analysis pipeline
For data acquired with the ORIG protocol, the pipeline follows standard steps for preprocessing neonatal dMRI data and DTI/DKI/NODDI-parameter estimation.

For data acquired with the NEW protocol, procedures for image distortion correction is included in the preprocessing and anatomically constrained CSD-probablistic white-matter fibre tractography is performed. 

An overview of the dMRI pipeline is given in the 1-4 (5) below: 
- "ORIG"/"NEW" protocol: steps include
1. Preparation of dMRI pipeline
2. dMRI data preprocessing  
("NEW" protocol includes FSL's TOPUP image distortion correction) 
3. Parameter estimation (DTI/DKI/NODDI)
4. Registration

- "NEW" protocol: also includes
5. Whole-brain anatomical-constrained probablistic CSD-tractography 

## Files and Folder  
Data is organised with inspiration/accordning to the FSL eddy-pipeline in the [3rd dHCP data release](https://biomedia.github.io/dHCP-release-notes/structure.html#diffusion-eddy-pipeline).

E.g. in the case of session MR1 for subject 010 (scanned with ORIG protocol), the data directory `derivatives/dMRI_op/sub-010/ses-MR1` contains:
```sh
derivatives/dMRI_op 
	└── sub-010 
    	    └── ses-MR1 
				├── anat    <= anatomy files
				├── dwi     <= dwi files 
				├── fmap    <= fieldmaps (only NEW protocol)
				├── logs    <= log files from the dMRI pipeline
				├── qc      <= QC files (e.g. from eddy_quad)
				└── xfm     <= transformations between spaces
```
or as viewed in a file manager
![image](PICs/Data_Pipeline/derivatives_sID_ssID_org.png)

## 1. Preparation for dMRI pipeline
INPUT: 
- Data in `nifti/sub-sID/ses-ssID`
- Edited visual QC book-keeping file `nifti/sub-sID/ses-ssID/session_QC.tsv`  

OUTPUT: 
- Relevant data for the dMRI pipeline copied into `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID`

This steps includes copying relavant data from the `nifti` folder into the processing folder in `derivatives`. 

In the case of the "ORIG" protocol, the derivatives-folder is `derivatives/dMRI_op`. In the case of the "NEW" protocol, the derivatives-folder is `derivatives/dMRI_np`.   

E.g. in the case of session MR1 for subject 035 (scanned with "NEW" protocol), the data directory for the `derivatives/dMRI_op/sub-035/ses-MR1` contains:
```sh 
derivatives/dMRI_op/sub-035/ses-MR1/
├── anat
│   └── orig
│       ├── sub-035_ses-MR1_FLAIR.json
│       ├── sub-035_ses-MR1_FLAIR.nii
│       ├── sub-035_ses-MR1_acq-mcrib_T2w.json
│       ├── sub-035_ses-MR1_acq-mcrib_T2w.nii
│       ├── sub-035_ses-MR1_acq-t2star_T2starw.json
│       ├── sub-035_ses-MR1_acq-t2star_T2starw.nii
│       ├── sub-035_ses-MR1_acq-tra_T2w.json
│       └── sub-035_ses-MR1_acq-tra_T2w.nii
├── dwi
│   ├── orig
│   │   ├── sub-035_ses-MR1_dir-AP_dwi.bval
│   │   ├── sub-035_ses-MR1_dir-AP_dwi.bvec
│   │   ├── sub-035_ses-MR1_dir-AP_dwi.json
│   │   └── sub-035_ses-MR1_dir-AP_dwi.nii
├── fmap
│   └── orig
│       ├── sub-035_ses-MR1_dir-PA_epi.json
│       └── sub-035_ses-MR1_dir-PA_epi.nii
├── logs
│   └── sub-035_ses-MR1_dmri_prepare_pipeline.log
├── qc
├── session_QC.tsv
└── xfm
```
Once the data has been transferred it is ready for processing.

## 2. dMRI preprocessing
INPUT: 
- Relevant input data from `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi` 

OUTPUT:  
- Data from all preprocessing steps in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi/preproc` 
- Output files are saved in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi` and include:  

- Preprocessed and b0-intensity normalised dwi data (tagged in the filename with `_desc-preproc-inorm_`):  
in BIDS-style .nii-format:   
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi.bval`  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi.bvec`  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi.json`  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi.nii`  
and in MRtrix's .mif-format  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi.mif`

- Brain mask
in BIDS-style .nii-format:   
`sub-sID_ses-ssID_space-dwi_mask.json`  
`sub-sID_ses-ssID_space-dwi_mask.nii`  
and in MRtrix's .mif-format  
`sub-sID_ses-ssID_space-dwi_mask.mif`

- Mean b0, b1000 and b2000 images   
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_meanb0.mif`  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_meanb1000.mif`  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_meanb2000.mif`  
which are also skull-stripped  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm-brain_meanb0.mif`   
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm-brain_meanb1000.mif` 
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm-brain_meanb2000.mif`  


Preprocessing is performed in the `prepoc` subfolder (i.e. in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi/preproc`)  and is [following standard preprocessing procedures adviced in MRtrix3](https://mrtrix.readthedocs.io/en/latest/). 

NOTE - The final step is a "b0-intensity" correction, where the tag `-inorm` indicates that is on an individual level (i.e. for the subject itself). "B0-intensity" correction can also be done on a group-level and this is important if techniques such as [MRtrix's FBA](https://mrtrix.readthedocs.io/en/0.3.16/workflows/fixel_based_analysis.html) is going to be used. For KPUM NODDI, this is only relevant for the "NEW" protocol and can only be done once the study has been closed (i.e. all subjects have been imaged). 

```sh
sub-035/ses-MR1/dwi/
├── logs
├── orig
├── preproc
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm-brain_meanb0.mif
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm-brain_meanb1000.mif
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm-brain_meanb2000.mif
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi.bval
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi.bvec
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi.json
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi.mif
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi.scheme
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_meanb0.mif
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_meanb1000.mif
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_meanb2000.mif
├── sub-035_ses-MR1_dir-AP_desc-preproc_dwi.mif
├── sub-035_ses-MR1_space-dwi_mask.json
├── sub-035_ses-MR1_space-dwi_mask.mif
└── sub-035_ses-MR1_space-dwi_mask.nii
```
and in the file manager
![image](PICs/Data_Pipeline/dmri_preprocess.png)


## 3a. DTI estimation
INPUT: 
- dMRI files in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi`

OUTPUT: 
- Diffusion tensor and tensor parametric maps in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi/dti`  
- The generated files in the `dti` folder are:  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_AD.nii` = axial diffusivity  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_DT.nii` = diffusion tensor  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_FA.nii` = fractional anisotropy   
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_MD.nii` = mean diffusivity  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_RD.nii` = radial diffusivity  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_RGB.nii` = color-coded FA-map  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_Trace.nii` = Trace (3 x MD)  

This is done using [MRtrix3](mrtix.org)'s command `dwi2tensor` followed by the command `tensor2metric`. Diffusion tensor fitting and tensor parametric maps are calculated using the b0 and b1000 data only (i.e. omitting higher shell b2000 data). 

In the example of subject 035 and session MR1 we get:
```
sub-035/ses-MR1/dwi/dti
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_AD.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_DT.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_FA.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_MD.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_RD.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_RGB.nii
└── sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_Trace.nii
```
and in the file manager
![image](PICs/Data_Pipeline/dti.png)


## 3b. DKI estimation

INPUT: 
- dMRI files in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi`

OUTPUT: 
- Diffusion kurtosis and kurtosis (and tensor) parametric maps in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi/dki`
- The generated files in the `dki` folder are:  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_ad.nii` = axial diffusivity  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_ak.nii` = axial kurtosis  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_dk.nii` = diffusion kurtosis  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_dt.nii` = diffusion tensor  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_eval.nii` = tensor eigenvalues  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_evec.nii` = tensor eigenvectors  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_fa.nii` = fractional anistropy  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_ga.nii` = geometrical anisotropy  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_md.nii` = mean diffusivity  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_mk.nii` = mean kurtosis  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_mode.nii` = ??  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_rd.nii` = radial diffusivity  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_rgb.nii` = color-coded FA-map  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_rk.nii` = radial kurtosis  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi_trace.nii` = Trace image  

The kurtosis paramater maps are `_ak.nii`, `_rk.nii`, `_mk.nii`. 

DKI model fitting and parameter estimation is done using [DIPY](dipy.org), specifically DIPY's command `dipy_fit_dki`. 

For DTI calculations, output in the `dti` (i.e. 3a. DTI estimation) should be used for reasons discussion above.

In the example of subject 035 and session MR1 we get:
```sh
sub-035/ses-MR1/dwi/dki
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_ad.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_ak.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_dk.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_dt.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_eval.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_evec.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_fa.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_ga.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_md.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_mk.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_mode.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_rd.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_rgb.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_rk.nii
└── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_dwi_trace.nii
```
and in the file manager
![image](PICs/Data_Pipeline/dki.png)

## 3c. NODDI estimation
INPUT: 
- dMRI files in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi`

OUTPUT: 
- NODDI parametrics maps in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi/noddi`
- The generated files in the `noddi` folder are:  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_recon-NODDI-dPar-0p0017_FIT_ICVF.nii` = Neurite density (or intra-cellular volume fraction)  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_recon-NODDI-dPar-0p0017_FIT_ISOVF.nii` = CSF volume fraction  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_recon-NODDI-dPar-0p0017_FIT_OD.nii` = Orientation dispersion index (ODI)  
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_recon-NODDI-dPar-0p0017_FIT_dir.nii` = ??  
- A NODDI-gradient file is also generated (from bval/bvec) and is saved in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi`:   
`sub-sID_ses-ssID_dir-AP_desc-preproc-inorm_dwi.scheme`


Estimation of NODDI is done using the [AMICO](https://github.com/daducci/AMICO) software. 

Currently, there is no consencus on the optimal NODDI parameters that should be used for neonatal data. For adults, parallell diffusivity (`dPar`) is set to 1.7e-3, and most of the current neonatal NODDI studies have used this value. However, a recent study (Guerrero et al 2021) suggested that dPar=1.7e-3 is too high for neonatal WM and GM, and that the optimal value of dPar in WM to around 1.45e-3. Nevertheless, lowering the dPar-vaule results in salt-n-peppar patterns in especially the periventriclar WM on orientation dispersion imaging (ODI) maps. The salt-n-peppar behaviour suggests missfitting. 

In the NODDI estimation in KPUM_NODDI, that value of dPar can be altered. Therefore, the file names are tagged with the dPar-value used for the fit, i.e. `_recon-NODDI-dPar-"value"_`.

In the example of subject 035 and session MR1 using and using dPar=0.0017 we get:
```sh
sub-035/ses-MR1/dwi/noddi/
├── config.pickle
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_recon-NODDI-dPar-0p0017_FIT_ICVF.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_recon-NODDI-dPar-0p0017_FIT_ISOVF.nii
├── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_recon-NODDI-dPar-0p0017_FIT_OD.nii
└── sub-035_ses-MR1_dir-AP_desc-preproc-inorm_recon-NODDI-dPar-0p0017_FIT_dir.nii
```
and in the file manager
![image](PICs/Data_Pipeline/noddi.png)


## 4. Registration
INPUT: 
- dMRI files in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi`

OUTPUT: 
- Transformations between the diffusion space (`_space-dwi_`) and the anatomical spaces (e.g. T2w space `_space-T2w_`) or atlases  ( saved in `KPUM_NODDI/Data/atlases` - e.g. JHU = `_space-JHU_`) are saved in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/xfm`
- Corresponding anatomical parcellation maps are transformed into diffusion space (`_space-dwi_`) and saved in the folder `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi/parcellation`

For the analysis, the anatomical parcellation maps, either generated in the subject's anatomical space or from atlases, are used as regions-of-interest (ROIs) for dMRI parametric analysis in the study and/or as input to the tractography pipeline.

There two different

Kentaro's approach have been to use [MRI Studio](https://www.mristudio.org/) to co-register the Trace dMRI-image to the JHU atlas. The parcellation of the JHU atlas has been transformed into dMRI space and used for analysis. This is currently the adapted methodology in KPUM_NODDI.

dMRI_5TT.sh (run prior)

dMRI_registration.sh

HERE PIC EXAMPLES

## 5. dMRI Tractography (NEW protocol)
INPUT: 
- dMRI files in `derivatives/dMRI_op{OR}np/sub-sID/ses-ssID/dwi`

OUTPUT: 
- Output...

The tractography pipeline that is implemented follows a standard anatomically-constrained probabilistic CSD whole-brain tractography as implemented in Finn's other studies. 

A. Reponse function estimation  
Uses shell script `shell/response.sh`

B. CSD estimation  
Uses shell script `shell/csd.sh`

C. Generation of 5TT image  
(sMRI_preprocess.sh)
neonatal-5TT (neonatal-5TT_DrawEM or neonatal-5TT_MCRIB)
Takes around ... XXhYYm

D. Registration (T2w <-> dwi)
registration.sh

E. Tractography  
tractography.sh

F. Connectome generation  
connectome.sh

