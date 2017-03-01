Datman relies on [scriptit](github.com/josephdviviano/scriptit) and [epitome](github.com/josephdviviano/epitome) to generate the fmri pipelines used by `datman`, which in turn rely on many established MRI pre-processing tools and/or methods. 

**pipeline overview**

Three pipeline are currently available: `rest.sh`, `rest-sprl.sh`, and `task.sh`. They are largely identical, except where indicated below.

+ depends on freesurfer having been run on this subject's T1.
+ deletes first n TRs
+ performs interleaved ascending slice time correction [`rest.sh` and `task.sh` only]
+ de-obliques and reslices data dimensions to match across runs
+ motion correction
+ brain masking
+ removes outliers (using AFNI's `3dDespike`)
+ calculates DVARS, a measure of per-TR whole brain signal fluctuation
+ finds 'censored' TRs: where either whole brain signal fluctuation was greater than 3% or the head was displaced greater than 0.3 mm
+ scales each run to have a global mean of 1000
+ calculates the linear registration of each EPI to the T1 from freesurfer, and the registration between that T1 and FSL's MNI space brain.
+ calculates a nonlinear warp to MNI space.
+ for 'censored' TRs, replaces these time points with a linear interpolate between the surviving time points [`rest.sh` only].
+ generates a nuisance regression model with the following regressors: 2nd order legrende polynomial, the 6 head motion parameters, the mean white matter signal (WM), the mean cerebral spinal fluid signal (CSF), the global mean brain signal, the derivative, squares, and squares of the derivatives of these signals, and finally the first 3 principal components of the WM and CSF (aCompCor). For `rest.sh` and `rest-sprl.sh`, this model is then fit to the data using a generalized linear model, and the residuals are carried forward for analysis. For `task.sh`, these regressors are computed but never applied (since they might be useful for some far-out analysis scheme, Colin).
+ Low-passes each time series using a bi-directional butterworth filter and a cutoff frequency of 0.1 Hz [`rest.sh` and `rest-sprl.sh` only].
+ Registers this preprocessed data to T1 native space.
+ Registers this same preprocessed data to MNI space.
+ Smooths the data in MNI space to a final smoothness of 12 mm FWHM, to normalize smoothness across sites.

**outputs**

Epitome outputs a lot of intermediate files, but they are not all saved by `datman`. The outputs retained are defined in the `settings.yaml` file. They following are currently output:

+ ${subjectname}_lowpass.nii.gz (resti)
+ ${subjectname}_T1.nii.gz
+ ${subjectname}_MNI-nonlin.nii.gz
+ ${subjectname}_lowpass.nii.gz
