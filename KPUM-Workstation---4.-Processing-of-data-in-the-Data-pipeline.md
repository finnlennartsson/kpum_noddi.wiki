# Processing data in the KPUM NODDI Data pipeline with Jupyter Notebooks

As decribed previously, the KPUM NODDI data pipeline consist of three parts:
1. Conversion of DICOM data into NIfTI data
2. Visual Quality Control (QC) of NIfTI data
3. dMRI analysis pipeline

The whole data pipeline is summarized in the figure below.
![image](PICs/Data_Pipeline/Processing_Pipeline_-_Flowchart.png)

This section describes how Jupyter Notebooks can be used to process the data in KPUM NODDI Data pipeline.

# 1. Conversion of DICOM data into NIfTI data
This is done in 3 steps (A to C):

## A. Exportation of DICOM data from the MRI acquisition:  
This is done by exporting raw DICOM data from the MR-scanner/console to the DICOM directoy `KPUM_NODDI/DICOM_KPUM_NODDI` on the `external HD`. 

Each subject's session data is saved in subfolders with name `sID_ssID_number_DateMRI`, where 
- `sID = study ID (e.g. 032)`
- `ssID = session ID (MR1 or MR2)`
- `number = exportation number (decided by scanner)`
- `DateMRI = date of MR-scan (format YYYYMMDD)`  

This step is done manually (no notebook).

## B. Re-organization and anonymization of DICOM data 
**NOTE** - In the illustrations below `/sourcedata` is located in `/Data` and not, as it is nowadays, in `/DICOM_KPUM_NODDI`. The text is correct.

In this step, the raw DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sID_ssID_number_DateMRI` are re-organized and psuedo-anonymized so that folder and file organization and naming becomes "human readable". It is saved in subfolders in `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/ses-sID/ses-ssID`.

This step is implemented in the notebook `dicomdir2sourcedata.ipynb`

1. Start the `dicomdir2sourcedata.ipynb`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata0.png)
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata.png)

2. Fill in the "USER INPUT" section of the Notebook.  
Start with the participant details (Study ID and Session ID), and then corresponding the DICOM folders which can be found in folder `KPUM_NODDI/DICOM_KPUM_NODDI`.

In this example we want to convert `009` and `MR1`.
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata2.png)
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata3.png)
and fill in this information in the Jupyter Notebook
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata4.png)  

In this example we want to convert `037` and `MR1`.
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata2b.png)
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata3b.png)
and fill in this information in the Jupyter Notebook
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata4b.png)  

NOTE - Make sure that you put a "#" in front of everything that should **not** be active. Non-activate code is coloured  "green" in the Jupyter Notebook.  

3. Now, run the Notebook.  
This will transfer the raw DICOM data into the `sourcedata` folder.  

In the example of `009` and `MR1`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata6.png)

In the example of `037` and `MR1`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata6b.png)

The book-keeping tsv-file `sourcedata/Subject_Tracker_for_dicomdir2sourcedata.tsv` logs the conversions. The file can be inspected in Excel, or as here in Visual Studio Code (VSC)
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata7.png)

# 2. Conversion of DICOM into NIfTI 
The conversion of the subject's re-organized and pseudo-anonymized session DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/sub-sID/ses-ssID` is done by matching DICOM series with specific NIfTI files. This results in a BIDS-like organization and naming of the NIfTI data in `KPUM_NODDI/Data/nifti/sub-sID/ses-ssID`.

This step is implemented in the notebook `sourcedata2nifti.ipynb`

1. Start the notebook `sourcedata2nifti.ipynb`

2. Fill in the "USER INPUT" section of the Notebook. 

![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti.png)

by matching the DICOM-folders in `sourcedata`-folder with the entries.

In the example of `009` and `MR1`
![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti2.png)
which should be entered into the notebook as follows
![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti3.png)
Remember that values entered correctly show up as "red" in the notebook. In this case we do not have data for `SWI`, `MCRIB` or `DKI_dirPA`, so these fields are left blank.

In cases when multiple DICOM series exists, e.g. re-runs or with `DKI dir-PA` (only "NEW" protocol), then the best DICOM series is chosen. If no DICOM series exist or is good enough, the entry is left "blank".   

It is adviced to visual inspect the DICOMs. Do this with **MRview**. See previous sections for how to start **MRview** and view the images using "DICOM import".

3. Now, run the Notebook.  
This will transfer the re-organized and pseudo-anonymized DICOM data in `sourcedata/sub-sID/ses-ssID`-folder into the `nifti/sub-sID/ses-ssID`-folder. The conversion is also logged in a file `sub-sID_ses-ssID_sourcedata2nifti.tsv`-file located in `nifti/sub-sID/ses-ssID`. This is very useful for future reference. The file can be inspected in Excel, or as here in Visual Code for  
009/MR1  
![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti4.png)

There is also an overall book-keeping tsv-file `Subject_Tracker_for_sourcedata2nifti.tsv` located in  `nifti`-folder that logs all the subjects who have gone through the conversion. A completed conversion a marked as "Done" in the "converted" column (column 3) and tagged with "Pending" in "QC" column (column 4). It is urged to write comments in the comments column (column 5).
![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti5.png)
Once the subject has gone through QC (next step below), the the entry in "QC" column (column 5) in the TSV-file will change from "Pending" to "Done".

# 3. Visual quality control (QC) of NIfTI data
Before entering the dMRI analysis pipeline, a visual quality control (QC) is done of the NIfTI data. This is to spot datasets with (large) image artifacts or motion-corruption and which should not be used for the dMRI analysis pipeline. The QC also notes which dMRI b0-vols from `DKI dir-AP` and `DKI dir-PA` that should be used as "dir-AP+dir-PA" pairs for the fieldmaps.

This step is implemented in notebook `visualQC_nifti.ipynb`

1. Start the notebook `visualQC_nifti.ipynb`

2. Fill in the "USER INPUT" section of the Notebook. 

![image](PICs/Data_Pipeline/ipynb_visualQC.png)

3. Now, run the Notebook.  
This routine will first create a `session_QC.tsv`-file (located in `nifti/sub-sID/ses-ssID`), then, in sequence, launch **MRview** to inspect these image files.   
While doing QC of image files, edit the `session_QC.tsv`-file in Excel and save frequently by using shorthand command "Ctrl+S".

In the following example we will do visual QC of subject `035` and session `MR1`.

Start by filling in "035" and "MR1" in the USER INPUT 
![image](PICs/Data_Pipeline/ipynb_visualQC0.png)
and run the notebook.

This generates an "empty" `session_QC.tsv`-file in `nifti/sub-035/ses-MR1`. Open this file in Excel, or as here in Visual Code
![image](PICs/Data_Pipeline/ipynb_visualQC1.png)


Now follow the QC-procedure from the notebook output
![image](PICs/Data_Pipeline/ipynb_visualQC2.png)

So, the output states visual QC is started for `nifti/sub-035/ses-MR1`, a `session_QC.tsv`-file has been created (i.e. the file you have just opened) and that the first file `anat/sub-035_ses-MR1_acq-mprage_T1w.nii` is ready for inspection in the **MRview** window that is launched

![image](PICs/Data_Pipeline/ipynb_visualQC3.png)
Inspect this image. In this case we see that there is large and severe signal drop-outs in the lateral aspects of both temporal lobes. This poor quality is not good for further analysis. Enter "0" in column "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC4.png)

Now, quit **MRview** (via the "File" tab or using keyboard shortcommand Ctrl+Q). 

Then the notebook output anounces that the next image (`anat/sub-035_ses-MR1_acq-mcrib_T2w.nii`) is ready 
![image](PICs/Data_Pipeline/ipynb_visualQC5.png)
to inspect in MRview
![image](PICs/Data_Pipeline/ipynb_visualQC6.png)
This MCRIB image is of good quality (make sure to inspect this carefully in sagittal view to see motion between the interleaved slice-stacks). 
Enter "1" in column "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC7.png)
Quit MRview

Then the notebook output anounces that the next image (`anat/sub-035_ses-MR1_acq-mcrib_T2w.nii`) is ready 
![image](PICs/Data_Pipeline/ipynb_visualQC5.png)
to inspect in MRview
![image](PICs/Data_Pipeline/ipynb_visualQC6.png)
This MCRIB image is of good quality (make sure to inspect it carefully in the sagittal view to see motion between the interleaved slice-stacks). 
Enter "1" in column "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC7.png)
Quit MRview

This launches in turn `anat/sub-035_ses-MR1_acq-tra_T2w.nii`, `anat/sub-035_ses-MR1_FLAIR.nii` and `anat/sub-035_ses-MR1_acq-t2star_T2starw.nii` which are all of good quality and are marked as "1" in "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC8.png)

Thereafter, `anat/sub-035_ses-MR1_acq-swi_T2starw.nii` followed by `anat/sub-035_ses-MR1_acq-swi_rec-mnip_T2starw.nii` are launched in MRview. 
![image](PICs/Data_Pipeline/ipynb_visualQC9.png)
![image](PICs/Data_Pipeline/ipynb_visualQC10.png)
Both these "SWI:s", as with the "SWI" for any other subject in the study are prone to susceptibility artifacts and are all marked as "0" in "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC11.png)

Next, comes the "DKI dir-AP" data `dwi/sub-035_ses-MR1_dir-AP_dwi.nii`. 
![image](PICs/Data_Pipeline/ipynb_visualQC12.png)
The info in the notebook now says 
```
9 dwi/sub-035_ses-MR1_dir-AP_dwi.nii
b-values 0 1000 2000 with dMRI-volumes 7 24 48
```
This states that we have in an `DKI dir-AP` aquisition with 7b0, 24b1000 and 48b2000.  

NOTE - The difference between the NEW and OLD protocols are the number of b0:s.
- the **NEW** protocol has **79**-direction: **7b0**, 24b1000 and 48b2000. 
- the **OLD** protocol has **73**-direction: **1b0**, 24b1000 and 48b2000. 

It is a good check to sum up the volumes so that they equal the expected number of directions: 73-dir and 79-dir for ORIG and NEW protocol respectively. 

The output in the notebook further states that we will start to inspect the b0 volumes, and writes out their volume indices:
```
Inspecting shell with b-value=0
b0 have this volume indices
0,14,25,39,50,64,76
```
We will start to inspect these b0 volumes, which are launched in MRview. Go through these volumes by stepping with "arrow >"  
![image](PICs/Data_Pipeline/visualQC_b0_0000.png)
![image](PICs/Data_Pipeline/visualQC_b0_0001.png)
![image](PICs/Data_Pipeline/visualQC_b0_0003.png)
![image](PICs/Data_Pipeline/visualQC_b0_0004.png)
![image](PICs/Data_Pipeline/visualQC_b0_0005.png)
![image](PICs/Data_Pipeline/visualQC_b0_0006.png)
![image](PICs/Data_Pipeline/visualQC_b0_0007.png)  
Pick the first b0 volume that is free from artifacts. In this case, the very first b0 volume is good. This b0 volume has voxel index 0 in the b0:s you are inspecting, but this corresponds to volume index 0 in the (remember that the b0:s have volumes indices (0,14,25,39,50,64,76) in the `DKI dir-AP file`). Close the MRview.

Next, the notebook tells us `Inspecting shell with b-value=1000` and launches all the b1000 volumes in MRview. 

![image](PICs/Data_Pipeline/ipynb_visualQC14.png)
Inspect these by stepping through the volumes as with the b0 ("arrow >") and look for motion, signal dropouts and other artifacts. Close MRview when you are done.

Finally, for `DKI dir-AP`, the notebook tells us `Inspecting shell with b-value=2000` and launches all the b2000 volumes in MRview.

![image](PICs/Data_Pipeline/ipynb_visualQC15.png)
Inspect these by stepping through the volumes as with the b0 ("arrow >") and look for motion, signal dropouts and other artifacts. Close MRview when you are done.

Now, when you are done with inspecting b0, b1000 and b2000 of `DKI dir-AP`, put your results in the `session_QC.tsv`-file.

![image](PICs/Data_Pipeline/ipynb_visualQC16.png)   
In this case, the `DKI dir-AP` data were overall of good quality. Therefore, put "1" into "qc_pass_fail" (column 4) 

In this case, and for all cases in KPUM_NODDI, we will only have 1 "DKI dir-AP" in `nifti` but we still need to mark "1" in the column "dMRI_DKI" (column 6). This states that we will use this series as our `DKI dir-AP` series in our further processing.

The last thing to do is to enter the best b0-volume you chose and enter it index into column "dMRI_vol_for_b0AP" (column 8). In this case, we enter "0" here as we thought we shall use the very first b0 volume (picking it out from the b0 volume indices **0**,14,25,39,50,64,76). Had the 2nd b0 been the best you should enter 14 here (picking it out from the b0 volume indices 0,**14**,25,39,50,64,76). Had the 4th b0 been the best you should enter 39 here (picking it out from the b0 volume indices 0,14,25,**39**,50,64,76). 

Remember that for the ORIG protocol, the `DKI dir-AP` only contains 1 b0 and it is acquired as the first imaging volume. Therefore, its volume index will always be 0 and is the only possible entry in in the column "dMRI_vol_for_b0AP" (column 8).

The final image to inspect is, as the notebook tells us,`fmap/sub-035_ses-MR1_dir-PA_epi.nii`. This is the "DKI dir-PA" that we only have in the NEW protocol and which is an acquisition with 2 b0:s followed by 1 b1000. However, we are only interested in the b0:s and to find a matching b0 for the one we picked out from "DKI dir-AP". The images are launched in MRview. The volumes can be viewed by stepping through with "arrow >"

![image](PICs/Data_Pipeline/visualQC_b0PA_0000.png)
![image](PICs/Data_Pipeline/visualQC_b0PA_0001.png)  
(NOTE - Press ESC to autowindow in MRview)  
![image](PICs/Data_Pipeline/visualQC_b0PA_0003.png)

Here you should be pick the first good b0 out of the two. These have volume indices 0 and 1. Here the 1st b0 has an alternating signal intensity pattern in the slice stack (look in sagittal and coronal views). The second b0 is good quality. 

![image](PICs/Data_Pipeline/ipynb_visualQC17.png)   
So we enter "1" in "qc_pass_fail" and "1" in "dMRI_vol_for_b0PA" (column 9). 

After closing this final image in MRview, the notebook says `End of script` and we are done! 

As a last check, make sure to check that you have entered the correct information in the `session_QC.tsv`-file. This also includes putting your signature in the "qc_signature" column (column 5).

Remember to save (Ctrl+S) after each time you enter data into the `session_QC.tsv`-file. 

You can now "Close and Halt" the notebook and then "Quit" the Jupyter Notebook altogether (see instructions on running Jupyter Notebooks).

# 4. Running the dMRI analysis pipeline
The dMRI analysis pipeline is divided into three parts 
1. `dmri_dtidkinoddi_pipeline`
2. `dmri_registration`
3. `dmri_tractography_pipeline`  

which have to run after each other (i.e. the `dmri_tractography_pipeline` can only be run if the `dmri_dtidkinoddi_pipeline` and `dmri_registration` have been run).

NOTE - the `dmri_registration` will in the future be incorporated into `dmri_dtidkinoddi_pipeline`
 
# The dmri_dtidkinoddi_pipeline
The `dmri_dtidkinoddi_pipeline` can be run for both ORIG and NEW protocols.

The `dmri_dtidkinoddi_pipeline` includes 3(4) steps: 
1.  Preparation of dMRI pipeline
2.  dMRI data preprocessing  
    (NOTE - FSL's TOPUP distortion-correct is only available for the NEW protocol)
3.  Parameter estimation (DTI/DKI/NODDI) 
4.  Registration (currently **not** implemented in the notebook)
    (NOTE - with new protocol dMRI_5TT is run prior to the actuall registration.)

The `dmri_dtidkinoddi_pipeline` is implemented in the Jupyter Notebook `dmri_dtidkinoddi_pipeline.ipynb`.

## Visual Quality Control of output in the dmri_dtidkinoddi_pipeline

After having run the `dMRI pipeline` (or its part/s), the output needs to be checked. 

This step is implemented in notebook `visualQC_dmri_dtidkinoddi_pipeline.ipynb`

1. Start the notebook `visualQC_dmri_dtidkinoddi_pipeline.ipynb`

2. Fill in the "USER INPUT" section of the Notebook. 

3. Now, run the Notebook.  
### Preprocess steps

#### Denoising (PCA-denoising)
Evaluated by checking the residuals. It should not contain anatomical structures (b0 volumes can).

Go through the dMRI volumes ("arrow >"). 

**PICTURE HERE**

#### Gibbs Ringing 
Evaluated by checking the residuals. It should not contain anatomical structures.

Go through the dMRI volumes ("arrow >"). 

**PICTURE HERE**

#### Motion- and Eddy-current correction (ORIG protocol) and susceptibility image distortion correction (NEW protocol)

Check corrected dMRI-data, shell by shell, for residual motion, signal dropout, (excessive) image distortions.

Data is shown shell-by-shell (b0, b1000 and b2000). Go through the dMRI volumes ("arrow >"). 

**PICTURE HERE**

#### Brain mask
Check the so that brain mask is covering the whole brain but not excessively extends into the extra-axial tissue.

Visualisation of Brain Mask as an ROI-overlay on meanb0-image

**PICTURE HERE**

#### Final output as the meanb0, meanb1000 and meanb2000 maps
The final preprocessing output (N4-biasfield corrected and B0-intensity normalised) is checked by eye-balling the skull-stripped meanb0, meanb1000 and meanb2000 maps

**PICTURE HERE**

### DTI calculations
Eye-balling of generated DTI maps (FA, MD, AD, RD, RGB, Trace).

Check for artifacts and/or obvious oddities.

**PICTURE HERE**

### DKI calculations
Eye-balling of generated DKI maps (AK, RK, MK)

Check for artifacts and/or obvious oddities.

**PICTURE HERE**

### NODDI calculations
Eye-balling of generated NODDI maps (ICVF, ISOVF, OD)

Check for artifacts and/or obvious oddities.

**PICTURE HERE**

## Analysis of dmri_dtidkinoddi_pipeline
The analysis is run through the `dmri_dtidkinoddi_analysis` notebook.

![image](PICs/Data_Pipeline/dmri_dtidkinoddi_analysis_1.png)  

The clinical data file is defined is defined in the line `clinicaldata` (here NODDI_Clinical_Information_FL_suggestion_20250326.xlsx) and the file must be located in `$studydir/clinicaldata`

The different cells of the notebook are excuted and the output can be viewed.

E.g. Cell with printing of demographic data
![image](PICs/Data_Pipeline/dmri_dtidkinoddi_analysis_printdemographics_1.png)
and its output
![image](PICs/Data_Pipeline/dmri_dtidkinoddi_analysis_printdemographics_2.png)  

# The dmri_tractrophy_pipeline
The `dmri_tractography_pipeline` can only be run for the NEW protocol and is run after the `dmri_dtidkinoddi_pipeline` and `dmri_registration` (which has to be run with the NEW protocol).

The following scripts are run:
dmri_response.sh
dmri_csd.sh
dmri_tractography.sh
dmri_connectome.sh

This is implemented in Jupyter Notebook `dmri_tractrophy_pipeline.ipynb`