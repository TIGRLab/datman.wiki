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

+ `${subjectname}_lowpass.nii.gz` [`rest.sh` or `rest-sprl.sh`] OR `${subjectname}_scaled.nii.gz` [`task.sh`]: preprocessed, unsmoothed data in native EPI space.
+ `${subjectname}_T1.nii.gz`: preprocessed, unsmoothed data in native T1 space.
+ `${subjectname}_MNI-nonlin.nii.gz`: preprocessed, unsmoothed data in MNI space.
+ `${subjectname}_volsmooth.nii.gz`: preprocessed, smoothed data in MNI space.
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

**writeup**

First, the first 4 TRs were removed from each fMRI series to allow for stabilization, and interleaved ascending slice timing correction was performed using FSL’s slicetimer. AFNI was used to deoblique each image, perform motion correction, and brain masking. Time series outliers were removed via L1 regression (using AFNI's 3dDespike). Each run was then scaled to have a global mean of 1000. Linear registrations were then calculated between each EPI and the T1 from FreeSurfer (6 DOF search), and between the FreeSurfer T1 and FSL's MNI space brain (12 DOF search), both using FSL’s FLIRT. Further, a nonlinear warp to MNI space was calculated using FSL’s FNIRT.
	Common sources of participant-contributed noise in resting-state fMRI images include head motion and physiological undulations such as heartbeat and respiration (Van Dijk et al., 2010, 2012). To minimize their impact, we first calculated the framewise displacement (FD) from the previously-computed head motion correction step, and a measure of instantaneous global signal fluctuation (DVARS, the root mean square of in-brain intensity changes per-TR) according to the criteria laid out by (Power et al., 2012). For each subject, if FD or DVARS exceeded 0.3 mm/TR or 3% respectively for a given TR, that TR, the one preceding it, and the one following it were replaced with a linear interpolate between the surviving TRs. Next, we generated a nuisance regression model for each subject with the following regressors: 2nd order legendre polynomial, the 6 head motion parameters, the mean white matter signal (WM), the mean cerebrospinal fluid signal (CSF), the global mean brain signal, the derivative, squares, and squares of the derivatives of these signals, and finally the first 3 principal components of the WM and CSF (aCompCor). This approach combines the tissue-specific regressors suggested by (Muschelli et al., 2014), the through regression of head motion parameters suggested by (Satterthwaite et al., 2013), and the regression of the global mean signal, which while introducing artefactual negative correlations, is also known to increase the correspondence of electrophysiological and hemodynamic signals (Keller et al., 2013). This model was then fit to the data using a generalized linear model, and the residuals were carried forward for analysis. Next, we low-passed each time series using a bi-directional butterworth filter and a cutoff frequency of 0.1 Hz. This step is done after removing head motion contaminated TRs and time series filtering, as recommended in (Carp, 2013). All time series filtering and TR scrubbing was only done on the resting state data: the task data skipped both of these preprocessing steps. The data was then registered to MNI space. Next, the average time series was extracted from the MNI-space fMRI data using a 268 region of interest (ROI) atlas defined on an independent data set of healthy subjects using a group-wise spectral clustering approach (Shen et al., 2013). This atlas was selected as it was recently shown to be of sufficient resolution to allow for identifying individuals using their resting state functional connectivity alone (Finn et al., 2015). All analysis were conducted on these 268 extracted time series per subject.

**references**

>Carp, Joshua. “Optimizing the Order of Operations for Movement Scrubbing: Comment on Power et Al.” Neuroimage 76 (2013): 436–38.

>Finn, Emily S, Xilin Shen, Dustin Scheinost, Monica D Rosenberg, Jessica Huang, Marvin M Chun, Xenophon 

>Papademetris, and R Todd Constable. “Functional Connectome Fingerprinting: Identifying Individuals Using Patterns of Brain Connectivity.” Nature Neuroscience, 2015.

>Keller, Corey J, Stephan Bickel, Christopher J Honey, David M Groppe, Laszlo Entz, R Cameron Craddock, 
Fred A Lado, Clare Kelly, Michael Milham, and Ashesh D Mehta. “Neurophysiological Investigation of Spontaneous Correlated and Anticorrelated Fluctuations of the BOLD Signal.” Journal of Neuroscience 33, no. 15 (2013): 6333–42.

>Muschelli, John, Mary Beth Nebel, Brian S Caffo, Anita D Barber, James J Pekar, and Stewart H Mostofsky. “Reduction of Motion-Related Artifacts in Resting State fMRI Using aCompCor.” Neuroimage 96 (2014): 22–35.

>Power, Jonathan D, Kelly A Barnes, Abraham Z Snyder, Bradley L Schlaggar, and Steven E Petersen. “Spurious but Systematic Correlations in Functional Connectivity MRI Networks Arise from Subject Motion.” Neuroimage 59, no. 3 (2012): 2142–54.

>Satterthwaite, Theodore D, Mark A Elliott, Raphael T Gerraty, Kosha Ruparel, James Loughead, Monica E Calkins, Simon B Eickhoff, Hakon Hakonarson, Ruben C Gur, and Raquel E Gur. “An Improved Framework for Confound Regression and Filtering for Control of Motion Artifact in the Preprocessing of Resting-State Functional Connectivity Data.” Neuroimage 64 (2013): 240–56.

>Shen, Xilin, F Tokoglu, Xenios Papademetris, and R Todd Constable. “Groupwise Whole-Brain Parcellation from Resting-State fMRI Data for Network Node Identification.” Neuroimage 82 (2013): 403–15.

>Van Dijk, Koene RA, Trey Hedden, Archana Venkataraman, Karleyton C Evans, Sara W Lazar, and Randy L Buckner. “Intrinsic Functional Connectivity as a Tool for Human Connectomics: Theory, Properties, and Optimization.” Journal of Neurophysiology 103, no. 1 (2010): 297–321.

>Van Dijk, Koene RA, Mert R Sabuncu, and Randy L Buckner. “The Influence of Head Motion on Intrinsic Functional Connectivity MRI.” Neuroimage 59, no. 1 (2012): 431–38.