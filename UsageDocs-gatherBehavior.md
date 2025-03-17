---
orphan: true
---


# Extracting Behavioral Data from Individual Sessions

Under the QuNex directory structure, behavioral data for single sessions are stored in:

`<StudyPath>/sessions/<SessionID>/behavior/behavior.txt`

To collect data from multiple sessions and create an output delimited file (as expected by N-BRIDGE), the `gather_behavior` command can be used. This command will find all the session folders within `/data/myStudy/sessions` that have a `behavior` subfolder. It will then look for presence of any files that match the glob pattern specified by `sourcefiles`. The compiled data will be saved in the default location to the filename specified by `targetfile`. The command can also create information on file generation or processing report.

## Example

``` bash
qunex gather_behavior \
    --sessionsfolder="<absolute_path_to_sessionsfolder>" \
    --sessions="<subject1_session_id>|<subject2_session_id>" \
    --overwrite=yes \
    --check=yes \
    --targetfile="groupbehavior.txt" \
    --sourcefiles="behavior.txt" \
    --report=yes
```

This command creates the group behavioral data file by default to this location:

`<absolute_path_to_sessionsfolder>/inbox/behavior/groupbehavior.txt`

From these files:

`<absolute_path_to_sessionsfolder>/<subject_session_id>/behavior/behavior.txt`
