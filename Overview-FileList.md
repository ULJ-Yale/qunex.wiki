# List files

List files (\*.list) are similar to conc files in that they list the files that are related to a single analysis. Whereas conc files list only one type of image files that are to be concatenated, list files enumerate different types of files necessary for a specific analysis grouped by sessions (or subjects). Information on each session starts with keyword `session id:` followed by a unique identification code for that session. The following lines then list paths to all the files that relate to that session. The files can represent different information and are preceded by a keyword specifying what information the file holds. Keywords currently in use are:

* `file:` — the file listed is an image file (can also be a conc file)
* `roi:` — the file listed is a session-specific ROI mask image file
* `fidl:` — the file listed is a fidl file corresponding to the listed image file(s)
* `glm:` — the file listed holds results of GLM analyses with additional metadata
* `folder:` — a folder with results of the session, for commands that read a number of files from it

More than one image file can be listed in which case the image files will be concatenated in the order listed.

## Example

Here is an example content of a list file:

``` bash
session id: s03
    roi:/data/study1/session3/segmentations/freesurfer/mri/aseg.nii.gz
    file:/data/study1/session3/bold/wm-run.conc
    fidl:/data/study1/session3/task/wm.fidl
session id: s07
 id: s07
    roi:/data/study1/session7/segmentations/freesurfer/mri/aseg.nii.gz
    file:/data/study1/session7/bold/wm-run.conc
    fidl:/data/study1/session7/task/wm.fidl
...
```

List files are used in analyses that are optimized to run on group data and provide an efficient way to list all the relevant information for the entire group, enabling to run the analysis and provide group results in a single command call.

## Groups and other information on sessions

Any other line of the form `<key>:<value>` states information on the session, such as the group it belongs to or the age of the participant:

``` bash
session id: s03
    group:control
    age:34
    folder:/data/study1/sessions/s03/images/diffusion/whim
session id: s07
    group:patient
    age:29
    folder:/data/study1/sessions/s07/images/diffusion/whim
...
```

Commands that compare groups, such as [`fsl_whim_glm`](UsageDocs-FSLWHIM), take the groups and the covariates from here. Commands that do not use this information ignore it, so the same list can be used with all of them. When a list file is given as `--batchfile`, its information can also be used to [select sessions](UsageDocs-RunningMultipleSessions), e.g. with `--filter="group:patient"`.

## Creating list files

To ease generation of `.list` files, a [`create_list`](../../api/gmri/create_list.rst) QuNex command is available. The command can be called with a set of parameters that allow flexible generation of `.list` files for a specific set of sessions and the desired set of files. For details, please consult in-line documentation by running `qunex create_list --help`.

The command takes the information on sessions from the batch file. State it there, with a line such as `group: patient` in the block of each session, which the [`add_batch_labels`](../../api/gmri/add_batch_labels.rst) command can add, and name the fields to copy with `--info`. Use `--results` to add a folder within the `images` folder of each session. The second example above is made with:

``` bash
qunex create_list \
    --studyfolder="/data/study1" \
    --batchfile="processing/batch.txt" \
    --info="group,age" \
    --results="diffusion/whim" \
    --listfile="processing/lists/whim.list"
```

The command stops if a session does not have one of the fields, so a session can not be left out of an analysis unnoticed.
