This file holds metadata for a study, configures the expected scans for each scan site, helps to properly tag them, and holds settings for pipelines that the data is run through.

Settings in the study config file can override settings from the site wide file. If a ['Paths' block](#paths-block) is declared here it will completely replace the site settings, allowing you to restructure individual studies. Unfortunately, an entire 'Paths' block must be setup to allow this which means individual paths **can't** be changed in the study config without re-declaring all needed paths (even unchanged ones) there. Additionally, keys from [ExportSettings](#exportsettings-block) can be re-declared in a scan site's ExportInfo to override site defaults for the tag.

## Table of Contents
  * [Study Metadata Block](#study-metadata-block)
    * [Required Settings](#expected-settings)
    * [Optional Settings](#optional-settings)
    * [Example](#example-metadata)
  * [Sites Block](#sites-block)
    * [Required Settings](#expected-site-settings)
    * [Optional Settings](#optional-site-settings)
      * [Site Specific SFTP server](#unique-sftp-server)
      * [Fetch Data from External XNAT Server](#fetching-site-data-from-an-external-xnat-server)
      * [Overriding the Study Tag](#overriding-the-study-tag)
      * [Configuring Additional REDCap servers](#configuring-additional-redcap-servers)
    * [Example](#example-site-block)
  * [Pipeline Config](#pipeline-config)
    * [Required Settings](#pipeline-required-settings)
    * [Optional Settings](#extra-pipeline-settings)
    * [Example](#example-pipeline-block)
  * [Example Study Template](#example-study-template)

## Study Metadata Block
This block holds descriptive information about the study, and some configuration needed to retrieve new scans from an sftp server.

### Required Settings
* **MRUSER**: The user name used to access this study's data on the sftp server configured. Only needs to be set if `FTPSERVER` is set in the site config or the study's config file.
* **MRFOLDER**: The folder on the sftp server in which the data will be found. If more than one folder exists a regex can be used to match them all. e.g. `ASDD*MR` to match all folders beginning with 'ASDD' and ending in 'MR'. Or a list can be used, e.g. '['FOLDER1', 'FOLDER2']'. You can also use include a regex in the list of folder names. This only needs to be set if `FTPSERVER` is set in the site config or the study's config file.
* **PROJECTDIR**: The name of the folder that will hold all of the study's contents
* **STUDY_TAG**: The tag used in the [Datman ID](https://github.com/TIGRLab/documentation/wiki/Data-Naming) for all of this study's data. This tag can be overridden by `SITE_TAGS` in the site config block if different sites will use slightly different study tags (not advisable because it makes the data harder to work with for humans). [See here for more info](#sites-block)

### Optional Settings
These settings are useful documentation for humans but are not read by any Datman scripts and therefore are not strictly required to be defined. 
* **FullName**: The full name of the study.
* **Description**: A freeform description of the study and the data it contains. 
* **PrimaryContact**: The name of the contact for the study. 

### Example Metadata
This is an excerpt from our 'STOPPD' study. Not that in this case MRFOLDER is making use of a list of regexes instead of a single folder name.
```
MRUSER : [STOP, SRSD]                             
MRFOLDER : ["STOP*MR", "SRSD*MR"]                
PROJECTDIR: STOPPD 
STUDY_TAG: STOPPD
FullName: 
Description: Effects of Maintenance Treatment with Olanzapine vs. Placebo on Brain Structure
PrimaryContact: Aristotle Voineskos
```
## Sites Block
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

### Expected Settings
These settings should be nested within each defined site block. Note the capitalization on the keys, as always these are **case sensitive**.

* **XNAT_Archive**: This should contain the name of the archive on XNAT where this site's data will be stored. That is, it should match XNAT's 'Project ID' field for the project this site will upload to / download from.
* **ExportInfo**: This should hold one entry for each tag this site will use. Each tag is expected to have at least these keys:
  * Pattern: A string or regex that will match the series description field in the DICOM headers for all scans intended to receive this tag. For example, a 'DTI60-1000' tag meant to be assigned to scans with a series description of 'somethingDTI-60something' might have a pattern set to 'DTI.60' or even just 'DTI' if that is unique enough not to match other series descriptions. If there are multiple different values the series descriptions might take for a single tag a list of strings / regexs can be used in place of a single one. 
  * Count: The number of matching series for each session at this site. e.g. if a session is expected to collect one T1 for set `Count: 1` for the T1 tag, if three DTI60-1000s are taken set `Count: 3` for that tag, etc.

### Unique Site SFTP Server
Including these tags in a site block will let you configure a different sftp server just for a site:
 * **FTPSERVER**: This overrides the default server that is usually set in the site wide config.
 * **FTPPORT**: An optional setting that allows a site to use a a non-standard port for the sftp server
 * **MRFTPPASS**: This should be set to the name of the file in the metadata folder that will hold this site's sftp account password. A full path can be provided if the file is stored outside of the metadata folder. 
 * **MRUSER**: Overrides the default MRUSER for the study. See [the section on study metadata for more](#study-metadata-block)
 * **MRFOLDER**: Overrides the default MRFOLDER for the study. See [the section on study metadata for more](#study-metadata-block)

### Fetching Site Data from an External XNAT Server
Including these tags will allow you to use xnat_fetch_remote.py to pull in data from an external XNAT server for a site:
 * **XNAT_source**: The URL for the remote XNAT server to pull from
 * **XNAT_source_archive**: The Project ID on the XNAT server that holds this site's data
 * **XNAT_source_credentials**: The name of the text file in the metadata folder that will hold the username and password on separate lines (in that order).

### Overriding the Study Tag
Due to historical reasons to override the study tag for a site you have to use a unique tag instead of just re-declaring the same key with a different value. This can be done with the `SITE_TAGS` setting and must be set to a list even if there is only one alternate tag that a site uses (again because of ancient design decisions, sorry).

### Configuring Additional Redcap Servers
### Example Site Block
## Pipeline Config
### Required Pipeline Settings
### Extra Pipeline Settings
### Example Pipeline Block
## Example Study Template