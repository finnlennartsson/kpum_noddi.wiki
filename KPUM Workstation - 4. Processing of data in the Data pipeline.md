# File and Folder structure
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

## The study's "studydir"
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

# Processing of data in the Data pipeline

The KPUM NODDI data pipeline consist of three parts:
1. Conversion of DICOM data into NIfTI data
2. Visual Quality Control (QC) of NIfTI data
3. dMRI analysis pipeline

The Data pipeline is run by using a collection of Jupyter Notebooks, found in the code directory subfolder `code/kpum_noddi/notebooks`, and accompanioning bash scripts, found in `code/kpum_noddi/shell`. 

To run the Jupyter Notebooks, follow the instructions above.

## 1. Conversion of DICOM data into NIfTI data
This is done in 3 steps (A to C):

### A. Exportation of DICOM data from the MRI acquisition:  
This is done by exporting raw DICOM data from the MR-scanner/console to the DICOM directoy `KPUM_NODDI/DICOM_KPUM_NODDI` on the `external HD`. 

Each subject's session data is saved in subfolders with name `sID_ssID_number_DateMRI`, where 
- `sID = study ID (e.g. 032)`
- `ssID = session ID (MR1 or MR2)`
- `number = exportation number (decided by scanner)`
- `DateMRI = date of MR-scan (format YYYYMMDD)`  

### B. Re-organization and anonymization of DICOM data 
The raw DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sID_ssID_number_DateMRI` is re-organized and psuedo-anonymized so that the folder and file organization and naming becomes "human readable". They are then saved in subfolder `KPUM_NODDI/DICOM_KPUM_NODDI/ses-sID/ses-ssID`

This is implemented in the notebook `dicomdir2sourcedata.ipynb`

1. Start the `dicomdir2sourcedata.ipynb`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata0.png)
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata.png)

2. Fill in the "USER INPUT" section of the Notebook.  
Start with the participant details (Study ID and Session ID), and then correspoinding the DICOM folders which can be found in folder `KPUM_NODDI/DICOM_KPUM_NODDI`.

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

NOTE - Make sure that you put a "#" in front over everything that should not be active. In-activated code will be "green" in the Jupyter Notebook.  

3. Now, run the Notebook.  
This will transfer the raw DICOM data into the `sourcedata` folder.  

In the example of `009` and `MR1`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata6.png)

In the example of `037` and `MR1`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata6b.png)

The book-keeping tsv-file `sourcedata/Subject_Tracker_for_dicomdir2sourcedata.tsv` logs the conversions. The file can be inspected in Excel, or as here in Visual Code.
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata7.png)

## 2. Conversion of DICOM into NIfTI 
The conversion of the subject's re-organized and pseudo-anonymized session DICOM data in `KPUM_NODDI/DICOM_KPUM_NODDI/sourcedata/sub-sID/ses-ssID` is done by matching DICOM series with specific NIfTI files. This results in a BIDS-like organization and naming of the NIfTI data in `KPUM_NODDI/Data/nifti/sub-sID/ses-ssID` 

Implemented in notebook `sourcedata2nifti.ipynb`

1. Start the notebook `sourcedata2nifti.ipynb`

2. Fill in the "USER INPUT" section of the Notebook. 

![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti.png)

by matching the DICOM-folders in `sourcedata`-folder with the entries.

In the example of `009` and `MR1`
![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti2.png)
which should be entered into the notebook as follows
![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti3.png)
Remember that values entered correctly show up as "red" in the notebook. In this case we do not have data for `SWI`, `MCRIB` or `DKI_dirPA`, so these fields are left blank.

In cases when multiple DICOM series exists, e.g. re-runs, then the best DICOM series is chosen. If no DICOM series exist or is good enough, the entry is left "blank".   

It is adviced to inspect the DICOMs. Do do see, start `MRview` and open the images using "DICOM import".

3. Now, run the Notebook.  
This will transfer the re-organized and pseudo-anonymized DICOM data in `sourcedata`-folder into the `nifti`-folder. 

The book-keeping tsv-file `nifti/Subject_Tracker_for_sourcedata2nifti.tsv` logs the conversions. The file can be inspected in Excel, or as here in Visual Code.
![image](PICs/Data_Pipeline/ipynb_sourcedata2nifti4.png)

## 3. Visual quality control (QC) of NIfTI data
Before entering the dMRI analysis pipeline, is a visual quality control (QC) is done of the NIfTI data. This is to spot datasets with (large) image artifacts or motion-corruption and which should not be used for the dMRI analysis pipeline. The QC also notes which dMRI b0-vols that should be used as PE-revPE pairs for the fieldmaps.

Implemented in notebook `visualQC_nifti.ipynb`

1. Start the notebook `visualQC_nifti.ipynb`

2. Fill in the "USER INPUT" section of the Notebook. 

![image](PICs/Data_Pipeline/ipynb_visualQC.png)

3. Now, run the Notebook.  
This routine will first create a `session_QC.tsv`-file, then in sequence launch MRview to inspect these image files. While doing QC of image files, edit the `session_QC.tsv`-file in Excel and save frequently by using shorthand command "Ctrl+S".

In the following example we will do QC of subject `035` and session `MR1`.

Start by filling in "035" and "MR1" in the USER INPUT 
![image](PICs/Data_Pipeline/ipynb_visualQC0.png)
and run the notebook.

This generates an "empty" `session_QC.tsv`-file in `nifti/sub-035/ses-MR1`. Open this file in Excel, or as here in Visual Code
![image](PICs/Data_Pipeline/ipynb_visualQC1.png)


Now follow the QC-procedure from the notebook output
![image](PICs/Data_Pipeline/ipynb_visualQC2.png)

So, the output states visual QC is started for `nifti/sub-035/ses-MR1`, a  `session_QC.tsv` has been created (i.e. the file you have just opened) and that the first file `anat/sub-035_ses-MR1_acq-mprage_T1w.nii` is ready for inspection in the MRview window that is launched

![image](PICs/Data_Pipeline/ipynb_visualQC3.png)
Inspect this image. In this case we see that there is large and severe signal drop-outs in the lateral aspects of both temporal lobes. This poor quality is note good for further analysis. Enter "0" in column "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC4.png)

Now, quit MRview. 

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
This MCRIB image is of good quality (make sure to inspect this carefully in sagittal view to see motion between the interleaved slice-stacks). 
Enter "1" in column "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC7.png)
Quit MRview

This launches in turn `anat/sub-035_ses-MR1_acq-tra_T2w.nii`, `anat/sub-035_ses-MR1_FLAIR.nii` and `anat/sub-035_ses-MR1_acq-t2star_T2starw.nii` which are all of good quality and are marked as "1" in "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC8.png)

Thereafter, `anat/sub-035_ses-MR1_acq-swi_T2starw.nii` followed by `anat/sub-035_ses-MR1_acq-swi_rec-mnip_T2starw.nii` are launched in MRview. 
![image](PICs/Data_Pipeline/ipynb_visualQC9.png)
![image](PICs/Data_Pipeline/ipynb_visualQC10.png)
Both these "SWI", as with the "SWI" for any other subject in the study are prone to susceptibility artifacts and are all marked as "0" in "qc_pass_fail"
![image](PICs/Data_Pipeline/ipynb_visualQC11.png)

Next, comes the "DKI dir-AP" data `dwi/sub-035_ses-MR1_dir-AP_dwi.nii`. 
![image](PICs/Data_Pipeline/ipynb_visualQC12.png)
The info in the notebook now says 
```
9 dwi/sub-035_ses-MR1_dir-AP_dwi.nii
b-values 0 1000 2000 with dMRI-volumes 7 24 48
```
This states that we have in an DKI aquisition with 7b0, 24b1000 and 48b2000 (i.e. NEW protocol with a total of 79-direction = good check that the DKI is correct). 

The output in the notebook furhter states that we will start to inspect the b0 volumes, and writes out there volume indices:```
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
Pick the first b0 volume that is free from artifacts. In this case, the very first b0 volume is good. This b0 volume has the index 0 (remember they have volume indices 0,14,25,39,50,64,76). Close the MRview.

Next, the notebook tells us `Inspecting shell with b-value=1000` and launches all the b1000 volumes are in MRview. 

![image](PICs/Data_Pipeline/ipynb_visualQC14.png)
Inspect these by stepping through the volumes as with the b0 ("arrow >") and look for motion, signal dropouts and other artifacts. Close MRview when you are done.

Finally, for DKI dir-AP, the notebook tells us `Inspecting shell with b-value=2000` and launches all the b2000 volumes in MRview.

![image](PICs/Data_Pipeline/ipynb_visualQC15.png)
Inspect these by stepping through the volumes as with the b0 ("arrow >") and look for motion, signal dropouts and other artifacts. Close MRview when you are done.

Now, when you are done with inspecting b0, b1000 and b2000 of DKI dir-AP, put your results in the `session_QC.tsv`-file.

![image](PICs/Data_Pipeline/ipynb_visualQC16.png)   
In this case, the "DKI dir-AP" data were overall of good quality. Therefore, put "1" into "qc_pass_fail". 

In this case, and for all cases in KPUM_NODDI , we will only have 1 "DKI dir-AP" in `nifti` but we still need to mark "1" in the column "dMRI_DKI". This states that we will use this series as our "DKI dir-AP" series in our further processing.

The last thing to do is to enter the best b0-volume you chose and enter it index into column "dMRI_vol_for_b0AP" (column 8). In this case, we enter "0" here as we thought we shall use the very first b0 volume (picking it out from the b0 volume indices **0**,14,25,39,50,64,76). Had the 2nd b0 been the best you should enter 14 here (picking it out from the b0 volume indices 0,**14**,25,39,50,64,76). Had the 4th b0 been the best you should enter 39 here (picking it out from the b0 volume indices 0,14,25,**39**,50,64,76). 

The final image to inspect is, as the notebook tells us,`fmap/sub-035_ses-MR1_dir-PA_epi.nii`. This is the "DKI dir-PA" that we only have in the NEW protocol and which is an acquisition with 2 b0:s followed by 1 b1000. However, we are only interested in the b0:s and to find a matching b0 for the one we picked out from "DKI dir-AP". The images are launched in MRview. The volumes can be viewed by stepping through with "arrow >"

![image](PICs/Data_Pipeline/visualQC_b0PA_0000.png)
![image](PICs/Data_Pipeline/visualQC_b0PA_0001.png)
![image](PICs/Data_Pipeline/visualQC_b0PA_0003.png)

Here you should be pick the first good b0 out of the two. These have volume indices 0 and 1. Here the 1st b0 has an alternating signal intensity pattern in the slice stack (look in sagittal and coronal views). The second b0 is good quality. 

Now, when you are done with inspecting b0, b1000 and b2000 of DKI dir-AP, put your results in the `session_QC.tsv`-file.

![image](PICs/Data_Pipeline/ipynb_visualQC17.png)   
So we enter "1" in "qc_pass_fail" and "1" in "dMRI_vol_for_b0PA" (column 9). 

After closing this final image in MRview, the notebook says `End of script` and we are done! 

As a last check, make sure to check that you have entered the correct information in the `session_QC.tsv`-file. This also includes putting your signautre in the "qc_signature" column (column 5).

NOTE - remember to save (Ctrl+S) after each time you enter data into the `session_QC.tsv`-file. 

You can now "Close and Halt" the notebook and then "Quit" the Jupyter Notebook altogether (see instructions on running Jupyter Notebooks).

## 4. Running the dMRI pipeline
The dMRI pipeline includes 1-4 (5) steps: 
- ORIG/NEW protocol:
1. Preparation of dMRI pipeline
2. dMRI data preprocessing  
3. Parameter estimation (DTI/DKI/NODDI)
4. Registration

- NEW protocol: 
5. Whole-brain probablistic CSD-tractography 

This is implemented by running the shell script `dmri_pipeline.sh`.

First, launch the Ubuntu terminal

Then run the KPUM_NODDI alias  
Type `KPUM_NODDI` in the terminal.
![image](PICs/Data_Pipeline/dmri_pipeline_alias_KPUM_NODDI.png)
and the "kpum_wsl" conda environment is activated and you change directory to "studydir"
![image](PICs/Data_Pipeline/dmri_pipeline_alias_KPUM_NODDI2.png)

Now, we are ready to run the `dmri_pipeline.sh` script.

However, first we need to understand the Input/Output of the script. This is return by the script when running it without any inputs.

![image](PICs/Data_Pipeline/dmri_pipeline_bash_script.png)
The script tells us it has 3 required arguments: 
- "sID"  
Subject ID (e.g. 035)
- "ssID"  
Session id (e.g. MR1)
- studydir                      
Studydir with full path (e.g. $PWD or /mnt/e/Finn/KPUM_NODDI/Data)

Then there are several optional arguments (which has defaults).

So running the script with the required input arguments, then the optional arguments will use default values. 

In our analysis we have opted to use `derivatives/dMRI_op` as the derivatives folder for running with the ORIG protocol.

E.g. running the dmri pipeline for subject 035 and session MR1 using the ORIG protocol, we have to run the script as 
```sh
$ bash code/kpum_noddi/shell/dmri_pipeline.sh 035 MR1 -derivatives derivatives/dMRI_op
```

We can also make use of the NEW protocol for which we should use  `derivatives/dMRI_np` as the derivatives folder. Now running a subject with the NEW protocol, we need to tell the script that we should use this by giving it the optional argument `-p NEW` or `-protocol NEW`. 

E.g. running the dmri pipeline for subject 035 and session MR1 using the NEW protocol, we have to run the script as 
```sh
$ bash code/kpum_noddi/shell/dmri_pipeline.sh 035 MR1 -derivatives derivatives/dMRI_np -protocol NEW
```

If we want to change the parallell diffusivity parameter for the NODDI calculation from the default 1.7e-3, we can do this the optional argument `-dPar`.

E.g. running the dmri pipeline for subject 035 and session MR1 using the ORIG protocol and dPar=0.0018, we have to run the script as 
```sh
$ bash code/kpum_noddi/shell/dmri_pipeline.sh 035 MR1 -derivatives derivatives/dMRI_op -dPar 0.0018
```
or for the same subject and session but using dPar=0.0020 and the NEW protocol, we have to run the script as 
```sh
$ bash code/kpum_noddi/shell/dmri_pipeline.sh 035 MR1 -derivatives derivatives/dMRI_np -protocol NEW -dPar 0.0020
```
