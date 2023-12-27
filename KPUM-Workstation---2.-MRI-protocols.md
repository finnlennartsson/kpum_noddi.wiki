# MRI protocols
## The ORIGINAL study MRI protocol
The study started using the ORIG protocol. It is a clinical protocol with an additional dMRI sequence used for the KPUM_NODDI study. This is called DKI sequence uses 73 diffusion volumes in 3 shells (1b0, 24b1000 and 48b2000).
![image](PICs/MRI_Protocol/ORIG_protocol.png)
## The NEW study MRI protocol
From participant with subject ID=035, the ORIG protocol was modified by adding 
- a hi-res T2w sequence ("MCRIB") 
- 7 b0 volumes interspersed into the DKI sequence (positions 0,14,25,39,50,64,76)
- adding a short sequence with 2 b0 volumes with reversed gradient-polarity (dir-PA)  

![image](PICs/MRI_Protocol/NEW_protocol.png)

The NEW protocol allows for 
- sMRI analysis (including seqmenttion and anatomical parcellation)
- improved and more robust DTI/DKI/NODDI estimations thanks to more b0s spread in time (more robust to motion) 
- distortion correction using FSL's TOPUP + EDDY techniques

