# Organization of files and folders within a QuNex study

## Overview

This document provides an overview of the QuNex data hierarchy structure for an exemplar generic dataset analyzed using the QuNex toolset. The logic behind the data hierarchy specifications is to provide a clear and predictable structure so that both users and tools can reference data in consistent locations with a unified naming grammar, limiting the need for referential databases and metadata management. The data hierarchy is defined primarily for individual sessions. Group-level data hierarchy specification (e.g. analyses folder) is not fixed, thus enabling flexible internal organization according to specific analysis needs and goals.

## Study folder structure

* QuNex expects that each study contains a 'master' folder that contains all the data and results. This is the study folder, the folder that commands are given with `--studyfolder`.
* A study folder is created with the [`create_study`](../../api/gmri/create_study.rst) command. By default it creates only the folders every study needs, and the `.qunexstudy` file that marks the folder as a QuNex study:

``` bash
studyfolder                         # -- Overall study base folder, the folder given to commands with --studyfolder
├── .qunexstudy                     # -- Marks the folder as a QuNex study
├── logs                            # -- The logs of each run (see Logging and log files)
├── processing                      # -- The base folder for content related to data (pre)processing
│   └── scripts                     # -- Code for data (pre)processing would go here
└── sessions                        # -- The base folder that stores individual sessions' data, the default sessions folder of the study
```

The other folders are created by the commands that write into them, or by you when you bring data or files for a command to read. A study in use contains the following, where each folder is named after the command that writes or reads it:

``` bash
studyfolder                         # -- Overall study base folder, the folder given to commands with --studyfolder
├── .qunexstudy                     # -- Marks the folder as a QuNex study, created by create_study
├── qunex_settings.yaml             # -- Optional study settings, e.g. the logging policy (see Logging and log files)
├── logs                            # -- The logs of each run, a folder for each run named <date>_<time>_<command>
├── processing                      # -- The base folder for content related to data (pre)processing
│   ├── batch.txt                   # -- Batch files, by default written here by create_batch
│   ├── lists                       # -- List files, by default written here by create_list
│   ├── scenes                      # -- Scenes used in analyses and QC
│   │   └── QC                      # -- Custom QC scenes for run_qc --processcustom and hcp_run_qc --qc_processcustom, a folder for each modality but BOLD
│   └── scripts                     # -- Code for data (pre)processing would go here
├── info                            # -- Study-level information
│   └── bids                        # -- Study-level files of imported BIDS datasets, written by import_bids
├── subjects                        # -- Results of longitudinal processing, a folder for each subject (hcp_prep_long, hcp_long_* commands)
└── sessions                        # -- The base folder that stores individual sessions' data, the default sessions folder of the study
    ├── inbox                       # -- Incoming data the import commands read by default
    │   ├── MR                      # -- DICOM data for import_dicom
    │   ├── BIDS                    # -- BIDS datasets for import_bids
    │   ├── HCPLS                   # -- HCPLS datasets for import_hcp
    │   ├── NHP                     # -- NHP datasets for import_nhp
    │   ├── FS_edits                # -- FreeSurfer edits for hcp_freesurfer
    │   ├── events                  # -- <session_id>_<name>.fidl event files for the sessions
    │   └── concs                   # -- <session_id>_<name>.conc files for the sessions
    ├── archive                     # -- Imported data, archived by the import commands with --archive set to move or copy
    │   ├── MR                      # -- Archive of the imported DICOM data
    │   ├── BIDS                    # -- Archive of the imported BIDS dataset(s)
    │   ├── HCPLS                   # -- Archive of the imported HCPLS dataset(s)
    │   └── NHP                     # -- Archive of the imported NHP dataset(s)
    ├── specs                       # -- Specification files used for the sessions of the study
    │   ├── <pipeline>_mapping.txt  # -- Mapping files, read by create_session_info by default
    │   └── parameters.txt          # -- Batch file parameters, given to create_batch with --paramfile
    ├── QC                          # -- Group-level quality control data for all sessions, written by run_qc
    └── <session_id>                # -- Session specific folder (see Session folder structure)
```

Note here that one can specify a custom study folder structure. To do this prepare your own folder structure specification and provide its path in the `--folders` parameter of the [`create_study`](../../api/gmri/create_study.rst) command.

### Legacy study folder structure

Earlier QuNex versions created the full folder hierarchy up front. `create_study` still does that when it is given `--folders="legacy"`: it creates the folders listed in `$QUNEXPATH/python/qx_utilities/templates/study_folders_default.txt`, copies the example mapping file to `sessions/specs`, and creates the `.qunexstudy` file:

``` bash
studyfolder                         # -- Overall study base folder
├── .qunexstudy                     # -- Marks the folder as a QuNex study
├── analysis                        # -- The base folder for group data analysis and results that follow basic (pre)processing
│   └── scripts                     # -- Code for analyses that use preprocessed data would go here
├── info                            # -- The base folder that stores various information and materials
│   ├── bids                        # -- Study-level information in BIDS format
│   ├── demographics                # -- Participant demographic information
│   ├── hcpls                       # -- HCPLS dataset related information
│   ├── stimuli                     # -- Task-related stimuli if used
│   └── tasks                       # -- Task-related information
├── processing                      # -- The base folder for content related to data (pre)processing
│   ├── lists                       # -- List files used for processing and analyses
│   ├── logs                        # -- Log folder of the legacy log layout
│   │   └── comlogs                 # -- Detailed output of the executed commands under the legacy log layout
│   ├── scenes                      # -- Scenes used in analyses and QC
│   │   └── QC                      # -- Custom QC scenes, a folder for each modality but BOLD
│   │       ├── DWI
│   │       ├── myelin
│   │       ├── T1w
│   │       └── T2w
│   └── scripts                     # -- Code for data (pre)processing would go here
└── sessions                        # -- The base folder that stores individual sessions' data
    ├── archive                     # -- Archived raw data
    │   ├── behavior                # -- Archive of the raw behavioral data
    │   ├── BIDS                    # -- Archive of the imported BIDS dataset(s)
    │   ├── EEG                     # -- Archive of the raw EEG data
    │   ├── HCPLS                   # -- Archive of the imported HCPLS dataset(s)
    │   └── MR                      # -- Archive of the imported DICOM data
    ├── inbox                       # -- Incoming data
    │   ├── behavior                # -- Incoming behavioral data
    │   ├── BIDS                    # -- Incoming BIDS dataset
    │   ├── concs                   # -- .conc files for the sessions
    │   ├── EEG                     # -- Incoming EEG data
    │   ├── events                  # -- .fidl files for the sessions
    │   ├── HCPLS                   # -- Incoming HCPLS dataset
    │   └── MR                      # -- Incoming MR data from the scanner
    ├── QC                          # -- Group-level quality control data for all sessions
    └── specs                       # -- Specification files used for the sessions of the study
        └── hcp_mapping_example.txt # -- Example HCP mapping file
```

The legacy structure has no `logs` folder of its own: the first run that logs creates it. Runs log to `processing/logs` only under the legacy log layout, which is a logging setting rather than a folder structure (see [Logging and log files](Overview-Logging)).

### How commands find the study's folders

`--studyfolder` is the main path parameter of QuNex. A command given the study folder finds the folders it works with in it:

* the sessions in `<studyfolder>/sessions`,
* batch files and list files in `<studyfolder>/processing`,
* the results of longitudinal processing in `<studyfolder>/subjects`, and
* the logs of each run in `<studyfolder>/logs` (see [Logging and log files](Overview-Logging)).

`--sessionsfolder` is needed only by a study that keeps its sessions somewhere other than its `sessions` folder. A sessions folder named that way — on the command line, in a recipe or in the batch file header — always wins over `<studyfolder>/sessions`. A command given only `--sessionsfolder` takes the folder the sessions folder is in to be the study folder. A command given neither takes the current folder to be the sessions folder, as earlier QuNex versions did, and files its logs in the study it is run in, the first folder upwards from the current folder that carries the `.qunexstudy` file; else it runs outside a study, and its logs go to `~/qunex_logs`, or where the `outside_study` setting says. A command that names its study, or its sessions folder, takes every relative path it is given from the study folder (see the section *Relative paths* of [QuNex general usage overview](Overview-GeneralUse)).

Give the study folder on the command line or in a recipe rather than in a batch file header. The study can then be moved, copied or mounted elsewhere without editing its files, because session and batch files record each session's folders relative to the session's own folder (see [Session folder structure](#session-folder-structure)).

## Session folder structure

Each session will have a subfolder inside the main QuNex study structure which contains everything related to the particular session. Its `session.txt` and `session_<pipeline>.txt` files record the session's folders relative to this folder (`dicom: dicom`, `raw_data: nii`, `data: 4dfp`, `hcp: hcp`, and `bids: bids` or `hcpls: hcpls` for a session onboarded from those formats), and commands read them back against `<sessionsfolder>/<session_id>`, which is why the session's folder has to be named after its session id. Absolute values, as written by older QuNex versions, still work, and a folder outside the session folder is recorded as an absolute path (see [Session acquisition information files](Overview-FileSession)).

Below is the folder structure of a session.

``` bash
studyfolder                         # -- Overall study base folder
...
└── sessions                        # -- The base folder that stores individual sessions' data
    ...
    └── <session_id>                # -- session specific processing and analysis folder (naming formula is "<subject id>[_<session name>]", e.g "s12" or "s12_pre", "s12_post")
        ├── session.txt             # -- an information file describing the session's data generated following sorting of DICOMs, its folders recorded relative to <session_id>
        ├── session_<pipeline>.txt  # -- an information file describing the session's data with mapping for further pipeline processing
        ├── inbox                   # -- folder with incoming raw data from the scanner
        ├── nii                     # -- folder with original data in NIfTI format after initial import from DICOMs, BIDS or HCPLS input
        ├── physio                  # -- folder with physiological recordings files
        ├── behavior                # -- folder with behavioral data
        ├── QC                      # -- folder with session-specific quality control data
        ├── bids                    # -- folder with subject and session specific data in BIDS format
        ├── dicom                   # -- folder with sorted dicom images along with a log txt file documenting what was acquired
        │   ├── 1                   # -- Hypothetical T1w scan DICOM folder
        │   ├── 2                   # -- Hypothetical T2w scan DICOM folder
        │   ├── 3                   # -- Hypothetical SpinEcho Field Map Phase Encoding Direction 1 (original)
        │   ├── 4                   # -- Hypothetical SpinEcho Field Map Phase Encoding Direction 2 (reversed)
        │   ├── 5                   # -- Hypothetical BOLD_1 acquisition
        │   ├── 6                   # -- Hypothetical BOLD_1 acquisition
        │   ├── 7                   # -- Hypothetical DWI acquisition
        │   ├── 8                   # -- Hypothetical DWI acquisition
        │   ├── 9                   # -- Hypothetical DWI acquisition
        │   └── 10                  # -- Hypothetical DWI acquisition
        ├── eyetracking             # -- Eye tracking data
        ├── EEG                     # -- EEG data
        │   ├── raw                 # -- converted unprocessed EEG data
        │   ├── preproc             # -- EEG data in different preprocessing stages
        │   └── results             # -- results of EEG data ready for further group based analyses
        ├── images                  # -- folder with processed neuroimaging data mapped for further analyses
        │   ├── functional          # -- holds BOLD and related files
        │   │   ├── concs           # -- conc files specifying fMRI files that constitute a series
        │   │   ├── events          # -- event (.fidl) files used for de-noising or task analyses
        │   │   ├── glm             # -- general linear model descriptions (e.g. for task analyses)
        │   │   └── movement        # -- motion regressors
        │   ├── ROI                 # -- holds any information on ROI used in preprocessing (e.g. nuisance ROI)
        │   │   └── nuisance        # -- maps used for definition of ROI used to extract nuisance regressors used for BOLD de-noising
        │   ├── segmentation        # -- holds any files related to segmentation (e.g. bold brain masks, freesurfer segmentations, hcp surface files, etc.)
        │   │   ├── boldmasks       # -- whole-brain masks for the BOLD data specifying actual coverage of the brain
        │   │   ├── freesurfer      # -- mapping of select freesurfer segmentation data as part of the HCP pipelines (detailed below)
        │   │   │   ├── mri         # -- freesurfer mapping following HCP pipelines
        │   │   │   │   └── orig    # -- freesurfer mapping following HCP pipelines
        │   │   │   └── surf        # -- freesurfer mapping following HCP pipelines
        │   │   └── hcp             # -- mapping of surface files from the HCP pipelines (detailed below)
        │   │       └── fsaverage_LR32k # -- HCP mapping of surfaces
        │   ├── structural          # -- holds structural images (T1w image and BOLD template image)
        │   └── diffusion           # -- holds processed DWI images
        └── hcp                     # -- folder with data for and from HCP pipeline
            └── <session_id>        # -- session id is repeated here for hcp folder mapping
                ├── BOLD_1                                          # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │   ├── BOLD_1_nonlin_norm.wdir                     # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │   ├── DistortionCorrectionAndEPIToT1wReg_FLIRTBBRAndFreeSurferBBRbased    # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │   │   └── FieldMap                                # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │   ├── MotionCorrection_FLIRTbased                 # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │   │   └── BOLD_1_mc.mat                           # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │   ├── MotionMatrices                              # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │   └── OneStepResampling                           # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │       ├── postvols                                # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                │       └── prevols                                 # -- HCP pipeline outputs (Initial processing for BOLD series 1)
                ├── BOLD_2                                          # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │   ├── BOLD_2_nonlin_norm.wdir                     # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │   ├── DistortionCorrectionAndEPIToT1wReg_FLIRTBBRAndFreeSurferBBRbased    # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │   │   └── FieldMap                                # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │   ├── MotionCorrection_FLIRTbased                 # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │   │   └── BOLD_2_mc.mat                           # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │   ├── MotionMatrices                              # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │   └── OneStepResampling                           # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │       ├── postvols                                # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                │       └── prevols                                 # -- HCP pipeline outputs (Initial processing for BOLD series 2)
                ├── Diffusion                                       # -- HCP pipeline outputs (Raw DWI images mapped for input)
                │   ├── data                                        # -- HCP pipeline outputs (DWI processing output)
                │   ├── eddy                                        # -- HCP pipeline outputs (DWI processing output)
                │   ├── rawdata                                     # -- HCP pipeline outputs (DWI processing output)
                │   ├── reg                                         # -- HCP pipeline outputs (DWI processing output)
                │   └── topup                                       # -- HCP pipeline outputs (DWI processing output)
                ├── MNINonLinear                                    # -- HCP pipeline outputs (Final HCP processing results)
                │   ├── fsaverage                                   # -- HCP pipeline outputs (Low-res surfaces used for CIFTI format generation in atlas space)
                │   ├── fsaverage_LR32k                             # -- HCP pipeline outputs (Low-res surfaces used for CIFTI format generation in atlas space)
                │   ├── Native                                      # -- HCP pipeline outputs (???)
                │   ├── Results                                     # -- HCP pipeline outputs (All images processed and mapped in MNI space)
                │   │   ├── BOLD_1                                  # -- HCP pipeline outputs (BOLD 1 images results in MNI space)
                │   │   │   ├── BOLD_1_hp2000.ica                   # -- HCP pipeline outputs (BOLD 1 images FIXICA denoising results)
                │   │   │   │   ├── filtered_func_data.ica          # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   │   ├── report                      # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   │   ├── stats                       # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   ├── fix                             # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   ├── mc                              # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   └── reg                             # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   └── RibbonVolumeToSurfaceMapping        # -- HCP pipeline outputs (BOLD 1 images surface mapping ouputs)
                │   │   ├── BOLD_2                                  # -- HCP pipeline outputs (BOLD 2 images results in MNI space)
                │   │   │   ├── BOLD_2_hp2000.ica                   # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   ├── filtered_func_data.ica          # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   │   ├── report                      # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   │   ├── stats                       # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   ├── fix                             # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   ├── mc                              # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   │   └── reg                             # -- HCP pipeline outputs (BOLD 2 images FIXICA denoising results)
                │   │   │   └── RibbonVolumeToSurfaceMapping        # -- HCP pipeline outputs (BOLD 2 images surface mapping ouputs)
                │   │   └── Tractography                            # -- HCP pipeline outputs (DWI tractography results in MNI space)
                │   │       ├── Mat1_logs                           # -- HCP pipeline outputs (DWI tractography results in MNI space)
                │   │       └── Mat3_logs                           # -- HCP pipeline outputs (DWI tractography results in MNI space)
                │   ├── ROIs                                        # -- HCP pipeline outputs (Structural ROIs for CIFTI file generation in MNI space)
                │   └── xfms                                        # -- HCP pipeline outputs (Transformation matrix files)
                ├── MMORFNonLinear                                  # -- HCP pipeline outputs (hcp_pre_mmorf, hcp_mmorf and hcp_post_mmorf results in MMORF space)
                │   ├── Diffusion                                   # -- HCP pipeline outputs (diffusion tensor in MMORF space)
                │   ├── fsaverage_LR*k                              # -- HCP pipeline outputs (surfaces on the standard meshes in MMORF space)
                │   ├── Native                                      # -- HCP pipeline outputs (surfaces on the native mesh in MMORF space)
                │   └── xfms                                        # -- HCP pipeline outputs (linear registration and warps)
                ├── T1w                                             # -- HCP pipeline outputs (T1w processing inputs mapped here and all structural and DWI native space results)
                │   ├── ACPCAlignment                               # -- HCP pipeline outputs (T1w processing results)
                │   ├── BiasFieldCorrection_sqrtT1wXT1w             # -- HCP pipeline outputs (T1w processing results)
                │   ├── BrainExtraction_FNIRTbased                  # -- HCP pipeline outputs (T1w processing results)
                │   ├── Diffusion                                   # -- HCP pipeline outputs (DWI processing results for dtifit)
                │   ├── Diffusion.bedpostX                          # -- HCP pipeline outputs (DWI processing results for bedpostX)
                │   │   ├── logs                                    # -- HCP pipeline outputs (DWI processing results for bedpostX)
                │   │   │   ├── logs_gpu                            # -- HCP pipeline outputs (DWI processing results for bedpostX)
                │   │   │   └── monitor                             # -- HCP pipeline outputs (DWI processing results for bedpostX)
                │   │   └── xfms                                    # -- HCP pipeline outputs (Transformation matrix files)
                │   ├── fsaverage                                   # -- HCP pipeline outputs (Hi-res surfaces used for CIFTI format generation in native space)
                │   ├── fsaverage_LR32k                             # -- HCP pipeline outputs (Low-res surfaces used for CIFTI format generation native space)
                │   ├── Native                                      # -- HCP pipeline outputs (???)
                │   ├── <session_id>                                # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── bem                                     # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── label                                   # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── mri                                     # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   │   ├── orig                                # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   │   └── transforms                          # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   │       └── bak                             # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── scripts                                 # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── src                                     # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── stats                                   # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── surf                                    # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── tmp                                     # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   ├── touch                                   # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   │   └── trash                                   # -- HCP pipeline outputs (FreeSurfer processing results in session native space)
                │   ├── Results                                     # -- HCP pipeline outputs (DWI tractography results in session native space)
                │   │   └── log_pretractographydense                # -- HCP pipeline outputs
                │   ├── ROIs                                        # -- HCP pipeline outputs (Structural ROIs for CIFTI file generation in native space)
                │   ├── T1w1_GradientDistortionUnwarp               # -- HCP pipeline outputs
                │   └── xfms                                        # -- HCP pipeline outputs (Transformation matrix files)
                ├── T2w                                             # -- HCP pipeline outputs (T2w processing inputs mapped here)
                │   ├── ACPCAlignment                               # -- HCP pipeline outputs
                │   ├── BrainExtraction_FNIRTbased                  # -- HCP pipeline outputs
                │   ├── T2w1_GradientDistortionUnwarp               # -- HCP pipeline outputs
                │   ├── T2wToT1wDistortionCorrectAndReg             # -- HCP pipeline outputs
                │   │   ├── FieldMap                                # -- HCP pipeline outputs
                │   │   └── T2w2T1w                                 # -- HCP pipeline outputs
                │   └── xfms                                        # -- HCP pipeline outputs (Transformation matrix files)
                └── unprocessed                                     # -- The folder holding unprocessed data
                    ├── T1w                                         # -- HCP pipeline unprocessed input folder: high-resolution T1w image(s)
                    ├── SpinEchoFieldMap1                           # -- HCP pipeline unprocessed input folder: high-resolution T2w image(s)
                    ├── SpinEchoFieldMap1                           # -- HCP pipeline unprocessed input folder: spin echo field map images
                    ├── BOLD_1                                      # -- HCP pipeline unprocessed input folder: bold 1 image
                    ├── BOLD_1_SBRef                                # -- HCP pipeline unprocessed input folder: bold 1 single-band reference image
                    ├── BOLD_2                                      # -- HCP pipeline unprocessed input folder: bold 2 image
                    ├── BOLD_2_SBRef                                # -- HCP pipeline unprocessed input folder: bold 2 single-band reference image
                    └── Diffusion                                   # -- HCP pipeline unprocessed input folder: diffusion weighted images
```

## Considerations for BOLD Naming Output Convention

* Please note that the specific names of folders in the hcp hierarchy may vary based on provided batch parameters and structure options.

* If `hcp_filename` is set to `userdefined` instead of the default `automated`, the image and folder names will be named based on the filename specification in `session_<pipeline>.txt`. This is a stylistic decision whether you want images to be named numerically (`automated`, for example `BOLD_1`, `BOLD_2` ...) or in a more verbose way (`userdefined`, for example `rfMRI_REST_AP`, `rfMRI_REST_PA`, ...).

* For instance: `rfMRI_REST2_PA` and `rfMRI_REST2_PA_SBRef` instead of `BOLD_1` and `BOLD_1_SBRef`.

* Additionally, if `automated` `hcp_filename` is used, the prefix for the resulting bold file names and folders can be defined using `--hcp_bold_prefix` parameter. The default value is `BOLD_`.

* For full details on how `hcp processing` naming convention settings affect the file hierarchy see [HCP File Naming Wiki Section](UsageDocs-HCPPreprocessGeneral)
