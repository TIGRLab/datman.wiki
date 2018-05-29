# Overview

Datman's configuration is managed by two types of [yaml configuration](https://gettaurus.org/docs/YAMLTutorial/) files:
1. A site wide configuration file (`tigrlab_config.yaml` in our case)
2. Study configuration files (named `${study_name}_settings.yml` in our lab)

The site wide config file holds settings that affect every study and holds default configuration that can be overridden by the study config files. The study config file holds study specific overrides of defaults, details of the expected data in each scan session, and pipeline settings to use for the nightly pipelines. In our lab, we store all of our config files at `/archive/code/config`.

The configuration files are made available to datman by setting the shell variables `DM_CONFIG`, which should be the full path to your site wide config file, and `DM_SYSTEM`, which should be the name of a system configured in the site wide config file's `SystemSettings` block.

**NOTE:** Keys in the config files are case sensitive.

## Table of Contents
1. [Site Configuration File](#site-configuration-file)
   * [Projects Block](#projects-block)
   * [SystemSettings Block](#systemsettings-block)
   * [Paths Block](#paths-block)
   * [ExportSettings Block](#exportsettings-block)
   * [Misc. Settings](#misc-settings)
   * [Example Site Template](#example-site-template)
2. [Study Configuration File](#study-configuration-file)
   * [Metadata Block](#metadata-block)
   * [Sites Block](#sites-block)
   * [Pipeline Config](#pipeline-config)
   * [Example Study Template](#example-study-template)

## Site Configuration File
This configuration file helps locate the study config files, configures servers that Datman may need to communicate with, configures the structure of datman managed study folders, and details expected scan tags and how to handle them.

This file must have the following mandatory 'blocks' defined:
  * [Projects](#projects-block)
  * [SystemSettings](#systemsettings-block)
  * [Paths](#paths-block)
  * [ExportSettings](#exportsettings-block)

As well as some optional fields (described in [Misc. Settings](#misc-settings))

### Projects Block
The projects block holds a list of study short-hand codes and maps to the name of the file holding that study's configuration. These study codes are usually, but not necessarily, the same as [the study code that begins the Datman ID for sessions in that study](https://github.com/TIGRLab/documentation/wiki/Data-Naming) and the code must be unique to that study. 

New studies must be added to this list in order for Datman to manage them. While you can change the name of the file here you **can't** set the location of the study config file. All config files for a 'system' are expected to be found in one single directory pointed to by the `CONFIG_DIR` setting in [SystemSettings](#SystemSettings)

#### Example Block
Note the capital "P" on projects, which is case sensitive. Study codes do not need to be all caps, but however you type them in the Projects block is how you must type them at the command line.
```
Projects:
  STUDY1: <study_1 filename here>
  STUDY2: <study_2 filename here>
   ...
  STUDYN: <study_n filename here>
```
And an example excerpt from our lab's `tigrlab_config.yaml`
```
Projects:
  ANDT: ANDT_settings.yml
  ASDD: ASDD_settings.yml
  COGBDO: COGBDO_settings.yml
  DBDC: DBDC_settings.yml
```

### SystemSettings Block
At least one system must be configured within this block. This block can allow multiple users to have their own separately managed Datman projects or allow multiple systems with different folder structures to work with the same NFS mounted one.

The system config to use must be specified by providing the name in the environment variable `DM_SYSTEM`

#### Needed Keys
* `DATMAN_PROJECTSDIR`: Must be the full path to the folder where a set of datman managed projects will be kept. For example, on our local system this is `/archive/data/`
* `DATMAN_ASSETSDIR`: The full path to your datman assets folder. For example, on our local system this is `/archive/code/datman/assets/`
* `CONFIG_DIR`: The full path to the folder of study config files to use for this system. For example, on our system this is `/archive/code/config/`

#### Optional Keys
* `QUEUE`: This defines the queue type that jobs will be submitted to if a queue is available. Currently this can be either 'sge' or 'pbs'. 

#### Example Block
Note the capitalization on 'SystemSettings', and that the needed/optional keys are all caps. The system name can be whatever case you prefer, however, you must match the spelling and capitalization exactly when you set `DM_SYSTEM` in your environment
```
SystemSettings:
  system_name:
    DATMAN_PROJECTSDIR: <your projects path here>
    DATMAN_ASSETSDIR: <full path to the assets folder here>
    CONFIG_DIR: <full path to your study config file folder>
    QUEUE: <'pbs' or 'sge' goes here>
```
And an example excerpt from our `tigrlab_config.yaml` where we have two systems, 'kimel' and 'scc', configured:
```
SystemSettings:
  kimel:
    DATMAN_PROJECTSDIR: '/archive/data/'
    DATMAN_ASSETSDIR: '/archive/code/datman/assets/'
    CONFIG_DIR: '/archive/code/config/'
    QUEUE: 'sge'
  scc:
    DATMAN_ASSETSDIR: '/KIMEL/quarantine/datman/latest/src/datman/assets/'
    DATMAN_PROJECTSDIR: '/external/rprshnas01/tigrlab/archive/data/'
    CONFIG_DIR: '/external/rprshnas01/tigrlab/archive/code/config/'
    QUEUE: 'pbs'
```

### Paths Block
The paths block determines the structure of each Datman managed study. Each time a new pipeline folder or other resource is added to your projects a new entry needs to be added to the list. The keys determine how the path will be referenced within the code and the values are a relative path that gets appended to the study folder (which is itself the path from `DATMAN_PROJECTSDIR` with the `PROJECTDIR` from the [study config](#metadata-block) appended).

#### Expected Paths
Below is a list of paths that must be configured for Datman to function correctly. Most of the core scripts read from or write to the directories configured here.

* **meta**: Points to the folder meant to hold metadata like scans.csv, blacklist.csv, checklist.csv, etc.
* **data**: Parent folder for the original dicom data and its other raw formats like nifti, mnc, etc.
* **dcm**: The folder that will hold raw dicom data. Only one dicom image per series is stored here
* **dicom**: The folder that will hold the raw zip files of dicoms before the site naming convention is applied
* **zips**: The folder that holds correctly named links that point to the raw zip files in `data/dicom`
* **resources**: The folder that holds all non-dicom data that was present in the raw zip files
* **nii, mnc, nrrd**: Folders that hold the converted data in nifti, mnc and nrrd formats respectively
* **qc**: Holds all the QC pipeline outputs
* **logs**: The folder that will store log output from various scripts and nightly pipelines

#### Optional Paths
These paths must be configured if the scripts listed are in use, but may be omitted otherwise

* **std**
  * Description: Points to the folder that will hold any defined 'standards' for use in the QC pipeline. Usually these are DICOMs or json files that contain expected DICOM header fields. 
  * Used by: 
    * dm_qc_report.py - Reads from this folder
* **dtiprep**
  * Description: Points to the destination folder for dtiprep pipeline outputs
  * Used by: 
    * dm_proc_dtiprep.py - Generates the contents
    * dm_proc_tractmap.py - Reads from this folder
* **freesurfer**
  * Description: Points to the destination for freesurfer outputs
  * Used by: 
    * dm_proc_freesurfer.py - Generates the contents
    * dm_proc_fs2hcp.py - Reads from this folder
* **hcp**
  * Description: Points to the folder holding ciftify's HCP format outputs. These are a subset of the HCP pipelines outputs, where temp files and folders have been deleted to save space, and can be generated from legacy datasets
  * Used by:
    * dm_proc_fs2hcp.py - Generates the contents
    * dm_proc_ea.py - Reads from this folder
    * dm_proc_fmri.py - Reads from this folder
* **fmri**
  * Description: Points to the folder that holds epitome pipeline fmri outputs (e.g. rest, imobs, ea)
  * Used by:
    * dm_proc_ea.py - Generates contents of 'ea' subfolder
    * dm_proc_fmri.py - Generates contents of 'fmri' subfolder
    * dm_proc_imob.py - Generates contents of 'imob' subfolder
    * dm_proc_rest.py - Generates contents of 'rest' subfolder
* **hcp_fs**
  * Description: Points to the folder that holds the HCP Pipelines full FreeSurfer pipeline outputs.
  * Used by:
    * dm_hcp_freesurfer.py - Generates the contents
* **unring**
  * Description: Points to the folder that holds the outputs of [unring](https://github.com/TIGRLab/unring).
  * Used by:
    * dm_proc_unring.py - Generates the contents

#### Example Block
This example is a subset of all keys available. 
```
Paths:
  meta: metadata/
  std:  metadata/standards/
  data: data/
  dcm:  data/dcm/
  nii:  data/nii/
  nrrd: data/nrrd/
  qc:   qc/
  log:  logs/
  fmri: pipelines/fmri/
  freesurfer: pipelines/freesurfer/
```
Assuming a configuration where the `DATMAN_PROJECTSDIR` is `/archive/data` (as it is in ours) and a `PROJECTDIR` of `SPINS` the above settings would generate a project with the following folder structure:
```
/archive/data/SPINS/   
                   │
                   └─── metadata
                   │   │
                   │   └─── standards
                   │
                   └─── data
                   │   │
                   │   └─── dcm
                   │   │
                   │   └─── mnc
                   │   │
                   │   └─── nrrd
                   │   
                   └─── qc
                   │   
                   └─── logs
                   │   
                   └─── pipelines
                       │
                       └─── fmri
                       │
                       └─── freesurfer
```

### ExportSettings Block
This block defines the expected tags. Each tag has its own dictionary of config values that defines which formats to convert to, which QC function to use for human data, and which QC function to use for phantoms with that tag. 

**NOTE** Any of the settings in this block can be overridden by the ExportInfo settings in the study config file

#### Expected tag settings
The following settings must be used to define site wide defaults for each tag

* **formats**
  * Description: This should be a list of formats to convert any series matching this tag to. 
  * Accepted values: 'nii', 'dcm', 'mnc', 'nrrd'
* **qc_types**
  * Description: This defines the QC function to use in dm_qc_report.py to process human data with the matching tag
  * Accepted values: 'anat', 'fmri', 'dti', 'ignore'
* **qc_pha**
  * Description: This setting defines the QC function to use in dm_qc_report.py to process phantom data with a matching tag
  * Accepted values: 'qa_dti', or 'default'. You can also omit 'qc_pha' entirely and the default will be chosen.

#### Optional tag settings
Site wide default values can optionally be set for any of the keys usually set in ExportInfo. To see available keys and advice for setting them see the [ExportInfo section in 'Sites Block'.](#sites-block)

#### Example Block
The following is a small excerpt from our own ExportSettings
```
ExportSettings:
  T1:         {formats: ['nii', 'dcm', 'mnc'], qc_type: anat}
  T2:         {formats: ['nii', 'dcm'], qc_type: anat}
  RST:        {formats: ['nii', 'dcm'], qc_type: fmri}
  SPRL:       {formats: ['nii'], qc_type: fmri}
  DTI60-1000: {formats: ['nii', 'dcm', 'nrrd'], qc_type: dti, qc_pha: qa_dti}
  FMAP:       {formats: ['nii', 'dcm'], qc_type: ignore}
```

### Misc. Settings
### Example Template:
This template can be copied and modified when setting up a new site config file
```
FTPSERVER: <your ftp server here>
XNATSERVER: <your xnat server here>
XNATPORT: <your port here>
REDCAPAPI: <your redcap api url here>
LOGSERVER: <IP of machine running dm_log_server.py here>



```