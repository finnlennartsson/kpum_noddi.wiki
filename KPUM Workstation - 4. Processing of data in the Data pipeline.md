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

# Processing of data in the Data pipeline
A collection of Jupyter Notebooks are found in the code directory subfolder `code/kpum_noddi/notebooks`. Run the Jupyter Notebooks by following the instructions above.

### 1. Re-organization and anonymization of DICOM data 
Done by notebook `dicomdir2sourcedata.ipynb`

Start the `dicomdir2sourcedata.ipynb`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata0.png)
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata.png)

Fill in the "USER INPUT" section of the Notebook.  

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

Now, run the Notebook.

This will transfer the DICOM data into the `sourcedata` folder.  

In the example of `009` and `MR1`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata6.png)

In the example of `037` and `MR1`
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata6b.png)

The book-keeping tsv-file `sourcedata/Subject_Tracker_for_dicomdir2sourcedata.tsv` logs the conversions. The file can be inspected in Excel, or as here in Visual Code.
![image](PICs/Running_dMRI_Notebooks/dicomdir2sourcedata7.png)

### 2. Conversion of DICOM into NIfTI 
Done by notebook `sourcedata2nifti.ipynb`

The book-keeping tsv-file `nifti/Subject_Tracker_for_sourcedata2nifti.tsv` logs the conversions. The file can be inspected in Excel, or as here in Visual Code.

### 3. QC of NIfTI data
Done by notebook `visualQC_nifti.ipynb`

While doing QC of files, edit tsv-file in Excel. Save by using shorthand command "Ctrl+S".

### 4. Running the dMRI pipeline
Done by running shell script `dmri_pipeline.sh`
