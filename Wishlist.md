# Pipeline development wishlist

Find here posted processing ideas and requests for newly developed pipelines. 

Pipeline name | Description | Requester | Date added | Priority | Status| 
------------ | -------------|------------ | -------------| ------------ | ------------ |
[DTI preprocessing](https://github.com/jhuguetn/xnat-pipelines/tree/master/dti_preprocessing) | NSG DTIPreprocessing app. See [here](https://neuro.ebioscience.amc.nl/portal/web/nsg/dtipreprocessing) | M.Caan |  15/12/2016 | HIGH | In production! 
fMRI preprocessing | Basic processing steps (coregistration, normalization, unwarping, noise component extraction, segmentation, skullstripping,...) for fMRI analysis preparation. See [here](http://fmriprep.readthedocs.io) | J.Huguet | 19/01/2017 | MEDIUM | In production...
MRS format conversion (SPAR/SDAT) | Converting Magnetic Resonance Spectroscopic data files (MRS) in DICOM to Philips .spar/.sdat format more suited for analysis tools (i.e. jMRUI,TARQUIN). See [here](https://www.3tmri.nl/wiki/index.php/Analysis_pipelines_(SOPs)#Dicom2SPARSDAT) | P.Buur | 12/01/2017 | LOW | Planned
[Deidentification of Structural Brain MRI](https://github.com/jhuguetn/xnat-pipelines/tree/master/mri_anat_deface) | Automated scan defacer (graphical anonymizer). See [here](https://surfer.nmr.mgh.harvard.edu/fswiki/AutomatedDefacingTools) | J.Huguet/FAB4V|  15/11/2016 | LOW | Beta version
[MRI bias field correction](https://github.com/jhuguetn/xnat-pipelines/tree/master/bias_correction) | pipeline based on Freesurfer's _mri_nu_correct.mni_ (that wraps _nu_correct_, a tool from Non-parametric Non-uniformity Normalization suite (N3), Montreal Neurological Institute). See [here](http://ftp.nmr.mgh.harvard.edu/pub/docs/wiki/mri_nu_correct.mni.help.xml.html) | M.Caan |  24/03/2017 | MEDIUM | In production!
[qMRI/multi-parametric mapping (T1/T2)](https://github.com/jhuguetn/xnat-pipelines/tree/master/qMRI) | [wiki entry](https://odo-02-b.amc.nl/wiki/index.php/Analysis_pipelines_(SOPs)#Brain_T1.2FT2.2A.2FQSM-mapping_.28a.k.a._qMRI.29) | M.Caan/FAB4V |  10/10/2017 | MEDIUM | In development...
optiBET | [optimized brain extraction protocoI](https://montilab.psych.ucla.edu/fmri-wiki/optibet) | D.Stoffers |  07/07/2017 | MEDIUM | Planned
pydeface | [defacing tool for nifti images](https://pypi.python.org/pypi/pydeface) | J.Huguet |  25/07/2017 | LOW | Planned


