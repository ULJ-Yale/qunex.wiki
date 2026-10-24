---
orphan: true
---


# On specification of processing parameters

QuNex commands make use of a large number of parameters — the HCP Pipelines, the additional functional processing of images, and the utility commands that prepare and inspect the data all take their own. Rather than requiring every one of them on every call, QuNex lets you state a value once, at whatever level it belongs to, and picks it up from there.

A parameter value can be specified at six levels. In order of priority, from lowest to highest, they are:

* the command's own default value
* the header section of the study batch file
* the recipe file, when the command is run as a step of a `run_recipe` call
* the command line
* the session section of the study batch file
* the image specification within the session section of the study batch file

The rule that governs them is simple to state: **each level fills a value in, and never overrides one given at a higher level.** So a parameter you type on the command line is used as you typed it, whatever the batch file says; and a parameter nobody mentions anywhere keeps the command's own default.

Two things are worth knowing before the details.

**These levels apply to every command.** The batch file's header is not read only by the HCP pipelines. Any command you give a `--batchfile` to picks up the parameters it recognises from that file's header, which is what makes the header a good place to record the settings that hold for a whole study. Parameters in the header that a particular command does not take are simply not passed to it.

**Every run tells you what it used.** You do not have to work the precedence out by hand — each run opens by printing the parameters the command is about to be run with and where each value came from. See [What a run reports](#what-a-run-reports) at the end of this page.

## The command's default value

Every parameter has a default, documented in the command's own help (`qunex <command> --help`). This is what is used when nothing else states a value, and it is why you only need to specify the parameters you actually want to change.

## Header section of the study batch file

To run most of processing steps, a batch file needs to be provided (please see [batch file specification](Overview-FileBatch), for information on how to generate it, see [Generating Group Batch Files](UsageDocs-GeneratingBatchFiles)). A batch file consists of a header section and a list of imaging sessions. The header section provides the possibility to specify the default parameter values that are to be used throughout the study. Specifically, the parameters are provided as `--<parameter name>: <parameter value>` pairs (the `_<parameter name>: <parameter value>` form is read as well). An example might be:

```
--hcp_brainsize          : 150
--hcp_t1samplespacing    : 0.0000021000
--hcp_t2samplespacing    : 0.0000021000
--hcp_unwarpdir          : y
```

If these parameters are not specified anywhere else, the above values will be used.

## QuNex recipe file

When the `run_recipe` QuNex command is used, parameters can be specified at the global level, at a specific recipe level, and at an individual command level. The parameters specified will then be passed to the command as command line parameters. For details on the `run_recipe` command itself and how to specify parameters at different levels within the `recipe.yaml` file, please see [Running QuNex recipes](UsageDocs-RunningQuNexRecipes). These parameters will take priority over the parameters specified in the header section of the study batch file.

## Command line parameters

Parameters can be specified when running the command on the command line. Any parameter specified on the command line takes precedence over the parameters specified in the header section of the study batch file.

## Batch file individual session section

The second part of the study batch file consists of information for each individual session. Within the individual session sections the parameters can be specified in the `--<parameter name>: <parameter value>` (or `_<parameter name>: <parameter value>`) format. Any parameter value specified in such a way will override the parameter values specified either in the header section of the study batch file or as command line parameters.

## Image details section

Each image can have a number of parameters associated with it. They are listed as `<key>(<value>)` pairs separated by colon in the relevant sequence line. The keys currently in use are:

* `phenc` – Phase Encoding direction (used for BOLD, SE and DWI images, overriding the `hcp_bold_unwarpdir`, `hcp_seunwarpdir` and `hcp_dwi_PEdir` parameters, respectively)
* `UnwarpDir` – Unwarp direction (used for T1w and T2w images, overriding the `hcp_unwarpdir` parameter)
* `EchoSpacing` - Echo Spacing (used for BOLD, SE, and DWI images, overriding the `hcp_bold_echospacing`, `hcp_dwelltime`, and `hcp_dwi_dwelltime` parameters, respectively; note that the value has to be provided in ms for DWI images and in seconds for BOLD and Spin-Echo images)
* `DwellTime` – Dwell Time in seconds, overriding `hcp_t1samplespacing` and `hcp_t2samplespacing` parameters
* `se` - the spin echo pair to use for distortion correction (integer)
* `filename` – the exact (unique) name of the BOLD file

An example section from `batch.txt` file header, individual session section parameter specification and image details section:

```
--overwrite         : no
--parsessions       : 1
--parelements       : 4
--hcp_seechospacing : 0.0006029
--hcp_unwarpdir     : y

---
session: OP386_baseline
subject: OP386
dicom: dicom
raw_data: nii
hcp: hcp

age: 21
handedness: right
gender: male
group: control

institution: MR Imaging Center New Amsterdam
device: Siemens|Prisma_fit|123456

--hcp_brainsize : 150
--hcp_conf2hires : FALSE

01: Survey
02: T1w:             T1w 0.7mm N2 : se(1): DwellTime(0.0000459): UnwarpDir(z)
03: T2w:             T2w 0.7mm N2 : se(1): DwellTime(0.0000066): UnwarpDir(z)
04: Survey
05: SE-FM-AP:        C-BOLD 3mm 48 2.5s FS-P   : se(1): phenc(AP):
06: SE-FM-PA:        C-BOLD 3mm 48 2.5s FS-A   : se(1): phenc(PA):
07: bold1:rest:      BOLD 3mm 48 2.5s          : se(1): phenc(PA): EchoSpacing(0.0006029): filename(rest_PA)
08: bold2:task:      BOLD 3mm 48 2.5s          : se(1): phenc(PA): EchoSpacing(0.0006029): filename(task1_PA)
09: bold2:task:      BOLD 3mm 48 2.5s          : se(1): phenc(PA): EchoSpacing(0.0006029): filename(task2_PA)
```

The session's folders (`dicom`, `raw_data`, `hcp`) are recorded relative to the session's own folder, the `OP386_baseline` folder in the sessions folder, which is why that folder has to be named after the session id (see [batch file specification](Overview-FileBatch)).

## The study and sessions folders

`--studyfolder` is the main path parameter, and the sessions folder follows from it:

* the sessions folder is the `sessions` folder of the study, `<studyfolder>/sessions`;
* a sessions folder stated at any level — in the batch file header, in the recipe or on the command line — always wins over it, even over a `--studyfolder` given at a higher level, so `--sessionsfolder` is needed only when the sessions are kept somewhere else;
* the study folder, when it is not stated, is the folder the sessions folder is in;
* with neither stated, the current folder is taken to be the sessions folder, and the study is the one marked by the `.qunexstudy` file `create_study` writes, in the current folder or above it, else the folder the current folder is in;
* a relative path is taken from the study folder once the run names the study or its sessions folder, and from the current folder otherwise. `--studyfolder` itself is taken from the current folder, and a relative `--sessionsfolder` named together with a study is taken from the study. See the section *Relative paths* of [QuNex general usage overview](Overview-GeneralUse) for the details and the exceptions.

The logs of a run are written to a folder of its own in `<studyfolder>/logs`, which the run names in its report (see [Logging and log files](Overview-Logging)), and a sessions folder taken from the study folder is reported with the source `studyfolder` (see [What a run reports](#what-a-run-reports)). Give the study folder on the command line or in the recipe, and keep it and the sessions folder out of the batch file header: as each session's folders are recorded relative to the session's own folder, the batch file then keeps working when the study is moved.

## Use scenario

If the following example call were made in combination with the above example batch.txt file:

``` bash
qunex hcp_pre_freesurfer \
    --studyfolder=/data/my_study \
    --batchfile=/data/my_study/processing/batch.txt \
    --overwrite="yes" \
    --parsessions=2
```

The following parameter values would be used:

* `sessionsfolder=/data/my_study/sessions`

    as no level states a sessions folder, the `sessions` folder of the study given with `--studyfolder` is used, so the folders of session `OP386_baseline` are found in `/data/my_study/sessions/OP386_baseline`

* `hcp_unwarpdir=z`

    as the per sequence value of `UnwarpDir(z)` would take precedence over general specification of `--hcp_unwarpdir : y` in the header section of the batch.txt file

* `parsessions=2`

    as the command line parameter `--parsessions=2` would take precedence over the `--parsessions : 1` specification in the header section of the batch.txt file

* `overwrite=yes`

    as the command line parameter `--overwrite="yes"` would take precedence over the `--overwrite : no` specification in the header section of the batch.txt file

* `hcp_seechospacing=0.0006029`

    as this information is not provided anywhere else but in the batch.txt header section

## What a run reports

Working the precedence out by hand is rarely necessary, because every run opens by printing the parameters the command is about to be run with, each one next to the level its value came from:

```
---> Parameters for hcp_pre_freesurfer

     parameter        source         value
     -----------------------------------------------------------
     batchfile        command line   /study/processing/batch.txt
     hcp_brainsize    batch file     170
     hcp_t2           batch file     NONE
     overwrite        default        False
     sessionsfolder   studyfolder    /study/sessions
     studyfolder      command line   /study
     -----------------------------------------------------------

     relative paths are taken from the study folder: /study

---> Logs: /study/logs/2026-08-11_10.02.10.104512_hcp_pre_freesurfer
```

The `source` column names the level, using the same names as the sections above: `default`, `batch file`, `recipe`, `command line`, and `batch file (session)` for a value the batch file states for one session alone. A sessions folder that no level states, and that is therefore the `sessions` folder of the study folder, has the source `studyfolder` (see [The study and sessions folders](#the-study-and-sessions-folders)).

Under the table, a run started outside its study says which folder it takes its relative paths from, and a run that is logged says where its logs are.

Where a session's own section overrides something, that is reported inside the session, so you can see it against the run it applies to:

```
---> Parameters for hcp_pre_freesurfer on session OP386_baseline

     parameter       source                 value
     --------------------------------------------
     hcp_brainsize   batch file (session)   150
     --------------------------------------------
```

The same table is written into the run's log file and into the command's log, so what a run used is a matter of record rather than something to be reconstructed afterwards.

This is also the quickest way to check a study's setup. Processing commands accept a `--test` flag, which resolves everything and reports what the command *would* do without doing it (a bash or MATLAB command given `--test` reports the call it would make, `test, not run: <call>`, and makes none) — so you can read the table, correct the batch file, and only then commit a long pipeline to it.
