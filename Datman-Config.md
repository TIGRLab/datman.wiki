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
   * [Study Metadata Block](#study-metadata-block)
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

**NOTE:** Any of the settings in this block can be overridden by the ExportInfo settings in the study config file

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
  T1:         {formats: ['nii', 'dcm', 'mnc'], qc_type: anat, qc_pha: default}
  T2:         {formats: ['nii', 'dcm'], qc_type: anat}
  RST:        {formats: ['nii', 'dcm'], qc_type: fmri}
  SPRL:       {formats: ['nii'], qc_type: fmri}
  DTI60-1000: {formats: ['nii', 'dcm', 'nrrd'], qc_type: dti, qc_pha: qa_dti}
  FMAP:       {formats: ['nii', 'dcm'], qc_type: ignore}
  DTI-ABCD:   { formats: ['nii', 'dcm'], qc_type: dti, Pattern: 'ABCD_dMRI$'}
```
In this example all of the tags except DTI60-1000 will use the default phantom QC for their respective `qc_type`. The last tag (DTI-ABCD) provides an example of using one of the optional settings to set up a site wide default series description pattern that will match this tag. Any study with the same tag in their ExportInfo can override this by including their own 'Pattern' setting.

### Misc. Settings
There are a few site wide settings that are not part of any configuration block and that are only needed for a few datman scripts. These are documented here, along with the name of the scripts that use these values. 

* **FTPSERVER**
  * Description: This should contain the fully qualified domain name of an sftp server that new scans will be pulled from. 
  * Used by: 
    * dm_sftp.py
* **XNATSERVER**
  * Description: Contains the full URL to the XNAT server this site will use to archive its data
  * Used by: 
    * datman/xnat.py - Reads this value to find a server to read from / write to
    * dm_xnat_upload.py - Uploads new scans to this server
    * dm_xnat_extract.py - Downloads new scans from this server
    * dm_link_shared_ids.py - Adds shared ID / study alias info to this server
* **XNATPORT**
  * Description: Only used alongside XNATSERVER. Specifies which port to connect to on the server. 
  * Used by: 
    * Same scripts as XNATSERVER
* **REDCAPAPI**
  * Description: The full URL to the site's REDCap server where 'scan completed' forms are stored
  * Used by:
    * dm_link_shared_ids.py - Reads shared IDs / session aliases from this server
* **LOGSERVER**
  * Description: The IP of the machine that will run the logging server. 
  * Used by:
    * dm_log_server.py - This is the actual log server, needs to know this IP to start up
    * The following scripts read this setting to get the destination for the log output **ONLY** when the remote option is used:
      * dm_hcp_freesurfer.py
      * dm_proc_freesurfer.py
      * dm_qc_report.py
      * nii_to_bids.py
      * xnat_fetch_sessions.py
* **SERVER_LOG_DIR**
  * Description: The full path to the folder where all server logs will be stored. Should be accessible to the machine running the log server (i.e. a path local to that machine or a path NFS mounted to it). Only needed if LOGSERVER is set.
  * Used by:
    * dm_log_server.py

### Example Site Template
This template can be copied, modified and expanded when setting up a new site config file. Remember to save it as a '.yml' or '.yaml' file and to add the full path to it in the environment variable `DM_CONFIG`. Also choose one of your configured systems as `DM_SYSTEM`

```
# Misc settings can go here (or anywhere really)
FTPSERVER: some.sftpserver.ca
XNATSERVER: xnat.somedomain.ca
XNATPORT: 443
REDCAPAPI: somedomain.ca/redcap/api/
LOGSERVER: 1.1.1.1
SERVER_LOG_DIR: /some/path/on/1.1.1.1/logs

# Projects defined here
Projects:
  ANDT: ANDT_settings.yml
  ASDD: ASDD_settings.yml
  COGBDO: COGBDO_settings.yml
  COGBDY: COGBDY_settings.yml
  DBDC: DBDC_settings.yml

# Add in Systems (be sure to set one as your current DM_SYSTEM when running datman scripts)
SystemSettings:
  kimel:
    DATMAN_PROJECTSDIR: '/archive/data/'
    DATMAN_ASSETSDIR: '/archive/code/datman/assets/'
    CONFIG_DIR: '/archive/code/config/'
    QUEUE: 'sge'

# Set up the structure of your installation
Paths:
  meta: metadata/
  data: data/
  dcm:  data/dcm/
  nii:  data/nii/
  mnc:  data/mnc/
  nrrd: data/nrrd/
  dicom: data/dicom/
  resources: data/RESOURCES/
  qc:   qc/
  std:  metadata/standards/
  log:  logs/
  zips: data/zips/
  dtiprep: pipelines/dtiprep/
  fmri: pipelines/fmri/
  hcp:  pipelines/hcp/
  hcp_fs: pipelines/hcp_freesurfer/
  freesurfer: pipelines/freesurfer/
  unring: pipelines/unring/

# Configure tags available at this site
ExportSettings:
  T1:         {formats: ['nii', 'dcm', 'mnc'], qc_type: anat}
  T2:         {formats: ['nii', 'dcm'], qc_type: anat}
  PD:         {formats: ['nii', 'dcm'], qc_type: anat}
  PDT2:       {formats: ['nii', 'dcm'], qc_type: anat}
  FLAIR:      {formats: ['nii', 'dcm'], qc_type: anat}
  RST:        {formats: ['nii', 'dcm'], qc_type: fmri}
  OBS:        {formats: ['nii', 'dcm'], qc_type: fmri}
```
## Study Configuration File
This file holds metadata for a study, configures the expected scans for each scan site, helps to properly tag them, and holds settings for pipelines that the data is run through.

Settings in the study config file can override settings from the site wide file. If a ['Paths' block](#paths-block) is declared here it will completely replace the site settings, allowing you to restructure individual studies. Unfortunately, an entire 'Paths' block must be setup to allow this which means individual paths **can't** be changed in the study config without re-declaring all needed paths (even unchanged ones) there. Additionally, keys from [ExportSettings](#exportsettings-block) can be re-declared in a scan site's ExportInfo to override site defaults for the tag.

### Study Metadata Block
This block holds descriptive information about the study, and some configuration needed to retrieve new scans from an sftp server.

#### Expected Settings
* **MRUSER**: The user name used to access this study's data on the sftp server configured. Only needs to be set if `FTPSERVER` is set in the site config or the study's config file.
* **MRFOLDER**: The folder on the sftp server in which the data will be found. If more than one folder exists a regex can be used to match them all. e.g. `ASDD*MR` to match all folders beginning with 'ASDD' and ending in 'MR'. Or a list can be used, e.g. '['FOLDER1', 'FOLDER2']'. You can also use include a regex in the list of folder names. This only needs to be set if `FTPSERVER` is set in the site config or the study's config file.
* **PROJECTDIR**: The name of the folder that will hold all of the study's contents
* **STUDY_TAG**: The tag used in the [Datman ID](https://github.com/TIGRLab/documentation/wiki/Data-Naming) for all of this study's data. This tag can be overridden by `SITE_TAGS` in the site config block if different sites will use slightly different study tags (not advisable). [See here for more info](#sites-block)
* **FullName**: The full name of the study.
* **Description**: A freeform description of the study and the data it contains. 
* **PrimaryContact**: The name of the contact for the study. 

#### Example Block
This is an excerpt from our 'STOPPD' study. Not that in this case MRFOLDER is making use of a list of regexs instead of a single folder name.
```
MRUSER : [STOP, SRSD]                             
MRFOLDER : ["STOP*MR", "SRSD*MR"]                
PROJECTDIR: STOPPD 
STUDY_TAG: STOPPD
FullName: 
Description: Effects of Maintenance Treatment with Olanzapine vs. Placebo on Brain Structure
PrimaryContact: Aristotle Voineskos
```
### Sites Block
Each scan site for a study needs its own 'site block' of configuration. This section takes the form
```
Sites:
   SITE1:
        <site1 config>
   SITE2:
        <site2 config here>
   ...
   SITEN:
        <siteN config here>
```
where SITEX should match the 'site' tag from the [Datman style ID](https://github.com/TIGRLab/documentation/wiki/Data-Naming). 

#### Expected Settings
These settings should be nested within each defined site block. Note the capitalization on the keys, as always these are **case sensitive**.

* **XNAT_Archive**: This should contain the name of the archive on XNAT where this site's data will be stored. That is, it should match XNAT's 'Project ID' field for the project this site will upload to / download from.
* **ExportInfo**: This should hold one entry for each tag this site will use. Each tag is expected to have at least these keys:
  * Pattern: A string or regex that will match the series description field in the DICOM headers for all scans intended to receive this tag. For example, a 'DTI60-1000' tag meant to be assigned to scans with a series description of 'somethingDTI-60something' might have a pattern set to 'DTI.60' or even just 'DTI' if that is unique enough not to match other series descriptions. If there are multiple different values the series descriptions might take for a single tag a list of strings / regexs can be used in place of a single one. 
  * Count: The number of matching series for each session at this site. e.g. if a session is expected to collect one T1 for set `Count: 1` for the T1 tag, if three DTI60-1000s are taken set `Count: 3` for that tag, etc.

#### Unique Site SFTP Server
Including these tags in a site block will let you configure a different sftp server just for a site:
 * **FTPSERVER**: This overrides the default server that is usually set in the site wide config.
 * **FTPPORT**: An optional setting that allows a site to use a a non-standard port for the sftp server
 * **MRFTPPASS**: This should be set to the name of the file in the metadata folder that will hold this site's sftp account password. A full path can be provided if the file is stored outside of the metadata folder. 
 * **MRUSER**: Overrides the default MRUSER for the study. See [the section on study metadata for more](#study-metadata-block)
 * **MRFOLDER**: Overrides the default MRFOLDER for the study. See [the section on study metadata for more](#study-metadata-block)

#### Fetching Site Data from an External XNAT Server
Including these tags will allow you to use xnat_fetch_remote.py to pull in data from an external XNAT server for a site:
 * **XNAT_source**: The URL for the remote XNAT server to pull from
 * **XNAT_source_archive**: The Project ID on the XNAT server that holds this site's data
 * **XNAT_source_credentials**: The name of the text file in the metadata folder that will hold the username and password on separate lines (in that order).

#### Overriding the Study Tag
Due to historical reasons to override the study tag for a site you have to use a unique tag instead of just re-declaring the same key with a different value. This can be done with the `SITE_TAGS` setting and must be set to a list even if there is only one alternate tag that a site uses (again because of ancient design decisions, sorry).

### Pipeline Config
### Example Study Template