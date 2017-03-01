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

+ `${subjectname}_lowpass.nii.gz` [`rest.sh` or `rest-sprl.sh`] OR ${subjectname}_scaled.nii.gz [`task.sh`]: preprocessed, unsmoothed data in native EPI space.
+ `${subjectname}_T1.nii.gz`: preprocessed, unsmoothed data in native T1 space.
+ `${subjectname}_MNI-nonlin.nii.gz`: preprocessed, unsmoothed data in MNI space.
+ `${subjectname}_lowpass.nii.gz`: preprocessed, smoothed data in MNI space.
+ `anat_aparc*`: the freesurfer atlases in EPI space.
+ `anat_dv*`: native space masks of the 'draining vessels'.
+ `anat_EPI_*`: the mean EPI image in various spaces. Used for registration.
+ `anat_gm.nii.gz`: a gray matter mask in EPI space.
+ `anat_vent*`: ventricle masks in EPI space.
+ `anat_wm*`: white matter masks in EPI space.
+ `mat_*`: FSL-format FLIRT transforms.
+ `reg_*`: the outputs of various transforms on the template images -- useful for QCing registration (or maybe underlays for figures).
+ `PARAMS/*`: regressors and other information collected by the pipeline (e.g., spikes from `3dDespike`, motion from `3dVolreg`, DVARS, censor vector, etc.)

**analysis**

+ for surface based analysis, the native-space EPI data is pushed to HCP space using `dm-hcp.py`. It is smoothed on the surface, but not in volume.
+ for connectivity analysis, the 268 ROI Shen et al. atlas is applied to the MNI space unsmoothed data. The average time series is collected from each ROI, which in effect smooths the data. These time series are then correlated to construct the connectivity matrix.
+ for GLM analysis, the smoothed MNI data is submitted to 3dDeconvolve, and the output statmaps at the first level and group level are generated.