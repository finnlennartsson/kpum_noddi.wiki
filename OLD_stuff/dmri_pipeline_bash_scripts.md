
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
The script tells us it has 3 required arguments (sID, ssID and studydir) and several optional arguments (which has defaults). So when running the script with only the required input arguments, the optional arguments will take on  their default values.

In our analysis we have opted to use `derivatives/dMRI_op` as the derivatives folder for running with the ORIG protocol, so we need to use this optional argument.

E.g. running the dmri pipeline for subject 035 and session MR1 using the ORIG protocol, we have to run the script as 
```sh
$ bash code/kpum_noddi/shell/dmri_pipeline.sh 035 MR1 -derivatives derivatives/dMRI_op
```

We can also make use of the NEW protocol for which we should use  `derivatives/dMRI_np` as the derivatives folder. Now running a subject with the NEW protocol, we need to tell the script that we should use this by giving it the optional argument as `-p NEW`, or `-protocol NEW`. 

E.g. running the dmri pipeline for subject 035 and session MR1 using the NEW protocol, we have to run the script as 
```sh
$ bash code/kpum_noddi/shell/dmri_pipeline.sh 035 MR1 -derivatives derivatives/dMRI_np -protocol NEW
```

If we want to change the parallell diffusivity parameter for the NODDI calculation from the default 1.7e-3, we can do this the optional argument `-dPar`.

E.g. running the dmri pipeline for subject 035 and session MR1 using the ORIG protocol and dPar=0.0018, we have to run the script as 
```sh
$ bash code/kpum_noddi/shell/dmri_pipeline.sh 035 MR1 -derivatives derivatives/dMRI_op -dPar 0.0018
```
or for the same subject and session but using dPar=0.0020 and the NEW protocol, we run the script as 
```sh
$ bash code/kpum_noddi/shell/dmri_pipeline.sh 035 MR1 -derivatives derivatives/dMRI_np -protocol NEW -dPar 0.0020
```
