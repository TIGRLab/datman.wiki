**all data**

+ `anat_*`: anatomical files in native, T1, and MNI space.
+ `mat_*`: fsl registration parameters.
+ `reg_*`: example co-registered files in native, T1, and MNI space.
+ `*_MNI-nonlin*`: preprocessed fMRI data in MNI space.

**imob**

IMI and OBS are output seperately.

+ `*_1stlvl_volsmooth.nii.gz`: first-level GLM outputs for this subject (for details see `*_glm_1stlevel_volsmooth.sh`).

**ea**

EA1-3 are concatenated and analysed together, leaving out output GLM file.

+ `*_glm_cvid_1stlevel.nii.gz`: first-level GLM outputs for the circle videos for this subject.
+ `*_glm_vid_1stlevel.nii.gz`: first-level GLM outputs for the empathic accuracy videos for this subject.
+ `*_vid_*_ratings.csv`: text representation of the ratings for this subject (one per video).
+ `*_part?.pdf`: graphical representation of the ratings for this subject (one per run).


