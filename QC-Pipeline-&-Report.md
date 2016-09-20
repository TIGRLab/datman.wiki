Datman runs a standard QC pipeline on all major datatypes. It largely does this using the [qcmon](https://github.com/josephdviviano/qcmon) project.

We QC the data at two levels: single subject, and chronologically. When QCing a single subject, we're looking for major artifacts in the data, or problems with the subject (tumors, strokes, etc). When we are QCing chronologically, we're looking for things in one subject that look rather different from all of the others (or most of the others). This is a good practice when you don't know of a good 'cut-off'. For example, no one know what SNR number is so low that the data becomes corrupted.

The report generator also runs all of the QC metrics on our data. These files are placed (for each subject) in:

`/archive/data/${project}/qc/${subject}`

All files will have a 'prefix' being the nifti file it was generated from. So `SPN01_ZHH_0018_01_01_RST_06_Resting-State-212_spectra.csv` is the spectra of `SPN01_ZHH_0018_01_01_RST_06_Resting-State-212.nii.gz`

**human fmri metrics**

+ `${prefix}_stats.csv`
    + mean_fd: average framewise displacement (instantaneous head motion) across the whole run.
    + n_bad_fd: number of FD measures above 2 mm.
    + %_bad_fd: % of the run that are 'bad' FD measures.
    + global_corr: takes the average of the average correlation of each voxel with the rest of the brain.
    + mean_sfnr: average signal fluctuation to noise ratio measure across the brain.
+ `${prefix}_spectra.csv`: average and standard deviation of the BOLD timeseries spectra across the brain.
+ `${prefix}_scanlength.csv`: number of TRs in the obtained scan.
+ `${prefix}_qascripts_bold.csv`: a collection of QA measures from the qascripts package
    + tsnr: temporal signal to noise ratio
    + gmean: global mean intensity
    + drift: linear drift of signal over time
    + driftpercent: ?
    + outmax / outmin / outcount: outlier measuresments
    + meanABSrms, meanRELrms, maxABSrms, maxRELrms: average/maximum, absolute/relative root-mean-square of ? calculated during head motion correction.
+ `${prefix}_fd.csv`: framewise displacement vector (instantaneous head motion, per TR).
+ `${prefix}_corr.nii.gz`: per-voxel correlation of each voxel with the rest of the brain.
+ `${prefix}_sfnr.nii.gz`: per-voxel signal fluctuation to noise ratio.

**human dti metrics**

+ `${prefix}_stats.csv`:
    + ndirs: number of encoding directions
    + nb0s: number of b0 images
+ `${prefix}_qascripts_dti.csv`:
    + tsnr_bX: temporal signal to noise ratio of the encoding directions
    + gmean_bX: global mean of the encoding directions
    + drift_bX: drift of the encoding directions
    + driftpercent: ?
    + outmax_bX / outmean_bX / outcount_bX: outlier measuresments
    + meanABSrms, meanRELrms, maxABSrms, maxRELrms: average/maximum, absolute/relative root-mean-square of ? calculated during head motion correction.
