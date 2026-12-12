# Logging and log files

Whenever you run a QuNex command, QuNex writes down what it did. This is worth
knowing about in some detail, because sooner or later you will want to answer
one of two questions: *"did that run actually work?"* and, when it did not,
*"what exactly went wrong, and where?"* QuNex keeps a separate kind of log for
each of those questions, and once you know which is which, finding the answer
takes seconds.

This page describes the kinds of log QuNex writes, where they are placed, how
they are named, and the parameters and settings you can use to change any of
that.

## The two kinds of log

**Runlogs answer "what did QuNex do?"**

A runlog is written once per `qunex` call. It records the command you ran and
every parameter it ran with, then the report for each session as that session
finishes, and finally a summary listing which sessions succeeded and which did
not. If you run one command over forty sessions, you get one runlog covering
all forty. It is the place to look first, and often the only place you need to
look.

**Comlogs answer "what did the tool say?"**

Underneath, QuNex calls other software — FSL, FreeSurfer, MATLAB, HCP Pipelines
scripts. A comlog captures the raw output of one such call, together with the
QuNex report lines recorded while it ran. This is where you go when the runlog
tells you that a particular session failed and you want to see the actual error
the underlying tool printed.

There is also a third, more specialised kind. **Batchlogs** hold the output of
jobs submitted to a cluster scheduler, and the job scripts `qunex_container`
writes; they matter only when you run with `--scheduler` or through
`qunex_container`.

## Where the logs are placed

Every QuNex run keeps all of its logs in one folder, the run's log folder,
however it is started: a `qunex` call, a `run_recipe` call with or without
`--batchfile`, `--sessions` or `--scheduler`, a job submitted to a scheduler, a
step of a recipe, or a `qunex_container` call. By default the folder is inside
the study's `logs` folder, named after the moment the run started and the
command that was run, so runs never overwrite or mix with each other:

```
<study>/logs
├── 2026-08-11_10.02.10.104512_hcp_fmri_volume                     <- a run of hcp_fmri_volume
│   ├── Log-hcp_fmri_volume-2026-08-11_10.02.10.104512.log        <- its runlog
│   └── comlogs                                                   <- one file per call
│       ├── done_hcp_fmri_volume_OP101_2026-08-11_10.02.30.118324.log
│       ├── done_hcp_fmri_volume_OP102_2026-08-11_10.19.14.902551.log
│       └── error_hcp_fmri_volume_OP103_2026-08-11_10.44.51.663018.log
├── 2026-08-11_10.55.02.330127_hcp_fmri_surface                    <- a run with --scheduler
│   ├── Log-hcp_fmri_surface-2026-08-11_10.55.02.330127.log       <- the runlog of the submission
│   ├── Log-hcp_fmri_surface-2026-08-11_10.58.41.336021.log       <- and of each job
│   ├── Log-hcp_fmri_surface-2026-08-11_10.58.43.090875.log
│   ├── batchlogs                                                 <- the output of each job
│   │   ├── SLURM_hcp_fmri_surface_job00.2026-08-11_10.55.03.207446.log
│   │   └── SLURM_hcp_fmri_surface_job01.2026-08-11_10.55.03.311902.log
│   └── comlogs
│       ├── done_hcp_fmri_surface_OP101_2026-08-11_10.58.42.118324.log
│       └── done_hcp_fmri_surface_OP102_2026-08-11_10.58.44.902551.log
└── 2026-08-11_11.30.00.000715_run_recipe_hcp_preprocess           <- a run of a recipe
    ├── Log-run_recipe_hcp_preprocess-2026-08-11_11.30.00.093114.log   <- the recipe's runlog
    ├── Log-hcp_pre_freesurfer-2026-08-11_11.30.01.411908.log          <- and each command's
    ├── Log-hcp_freesurfer-2026-08-11_11.52.40.207719.log
    ├── comlogs
    └── status                                                     <- how each command went
        ├── 01_hcp_pre_freesurfer-2026-08-11_11.30.00.093114.yaml
        └── 02_hcp_freesurfer-2026-08-11_11.30.00.093114.yaml
```

So a run's folder holds:

* the runlogs, `Log-<name>-<date>_<time>.log`: one for the run, and one for every
  job, recipe and step it starts;
* `comlogs`, the comlogs of the calls they make;
* `batchlogs`, each scheduled job's output and, for `qunex_container`, the job
  scripts it writes;
* for a recipe, `status`: a record of how each of its commands went,
  `<NN>_<command>-<date>_<time>.yaml`, one set for each run of the recipe. For a
  command the recipe hands to a scheduler it records the job each session was
  submitted in; how the jobs went is in their runlogs.

`run_qc` also keeps files of its own elsewhere: the scene scripts it generates,
and their output, beside its QC images, in `<outpath>/qclog`. Its runlogs and
comlogs are in the run's folder as every other command's.
`xnat_upload_download.sh` is not a QuNex command but a script run on its own
(`qunex xnat_upload_download` is not supported). It writes no runlog or comlog,
but a download keeps the XNAT project information it fetches (the project's
subjects and experiments, as CSV files) in the run's log folder, in
`XNATInfo_<date>_<time>`. The folder is decided as for any other run, with the
command named `xnat_upload_download`: `--logfolder` if you give one, else
`<studyfolder>/logs/<date>_<time>_xnat_upload_download`, and without a study
folder where a run outside a study logs. Nothing goes to
`<studyfolder>/processing/logs/xnatlogs` or to the download folder any more.

`auto_ptx`, which `qunex` runs itself rather than through `gmri`, logs in the
run's folder too, but names its files as it always has, after the run and the
session: its runlog `Log-<date>_<time>_auto_ptx_<session>.log`, its comlog
`<status>_<date>_<time>_auto_ptx_<session>.log`, and in `batchlogs` the script
it runs, `Run_<date>_<time>_auto_ptx_<session>.sh`, with a scheduled job's
output, `<batch system>_<date>_<time>_auto_ptx_<session>.log`, beside it.

The folder is decided once, where the run starts — `qunex`, `run_recipe` called
on its own, or `qunex_container` on the host — and the run prints it under its
parameters:

```
---> Logs: /data/study/logs/2026-08-11_10.02.10.104512_hcp_fmri_volume
```

Everything the run starts — a scheduler job, a recipe, a step of a recipe, the
command in the container — is handed that folder with `--logfolder`, and logs
there as it is told. A `qunex_container --script` run hands it to nothing: its
folder holds only `qunex_container`'s own files, and each QuNex command the
script runs logs in a folder of its own, unless the script gives it a
`--logfolder`.

The folder is, in this order:

1. **A `logfolder` the run states**: on the command line, else in the recipe
   file's global or recipe parameters (for `run_recipe`), else in the batch file
   header. `~` and environment variables are expanded. A relative one, wherever
   it is written, is taken from the study when the run works in it — when the
   run names its study (or a sessions folder in it), the study exists and the
   command does not create it — and from the current folder otherwise (see the
   section *Relative paths* of [QuNex general usage
   overview](Overview-GeneralUse)).
2. **For a run in a study**, `<study>/logs/<date>_<time>_<name>`. Under
   `--logfolder="legacy"`, or the `layout: legacy` setting, it is
   `<study>/processing/logs` instead, which every run of that study shares.
3. **For a run outside a study**, whatever the layout,
   `<outside>/<date>_<time>_<name>`. `<outside>` is `~/qunex_logs`, unless the
   `outside_study` setting says `cwd` (the current folder) or names a folder (a
   relative one is taken from the current folder).

`<name>` is the command; `run_recipe_<recipe>` for a recipe (`run_recipe_steps`
for `--steps` without a recipe file); the script's name for a `qunex_container
--script` run. `<date>_<time>` is the moment the run started,
`<date>_<hour>.<minute>.<second>.<microsecond>`.

`<study>` is the study folder, the folder you give with `--studyfolder`, the
main path parameter of QuNex: the study named on the command line, else in the
recipe file, else in the batch file header, else the folder a named sessions
folder is in. Its logs go there even when the study does not exist yet; the
folder is created. A run that names neither folder finds its study by looking
upwards from a log, source or session folder or reference it names, else from
the current folder: the first folder that carries the `.qunexstudy` file written
by `create_study` is the study. With none, the run is **outside** a study. Logs
never go into an unmarked folder nobody named: the current folder's parent,
which QuNex takes as the study of a run that names neither folder when no study
is marked, is not where it logs.

`layout` and `outside_study` come from your `qunex_settings.yaml`, with the
study's over it (see [Setting the logging policy for a
study](#setting-the-logging-policy-for-a-study)). Only a `logfolder` written
against a single command of a recipe sends that command's logs elsewhere.

`qunex_container` decides the folder on the host by this same rule, reading the
batch file header, the recipe file and the settings files, and hands it to the
command in the container (see [Running commands against a container using
qunex_container](UsageDocs-Running-Containerized-QuNex-with-qunex_container)).

## Runlogs

A runlog is named after the command and the time the run started:

```
Log-<command>-<date>_<hour>.<minute>.<second>.<microsecond>.log
```

For a recipe `<command>` is `run_recipe_<recipe>`, and a `--longitudinal` run
adds `-long` after it. One folder may hold several runlogs: the jobs of a
scheduled run and the commands of a recipe each write their own beside the
run's.

A runlog begins with the QuNex version and the full call, written out one parameter
per line, so that months later you can see exactly how a result was produced —
and reproduce it by copying the call back out. The reports of the individual
sessions follow, each added as that session finishes.

At the end comes the summary, which is the part most worth reading:

```
---> Final report for command hcp_fmri_volume
     3 run, 2 successful, 1 failed, 0 did not complete
     Successful:
     ... OP101 ---> HCP fMRI Volume completed [log: .../done_hcp_fmri_volume_OP101_....log]
     ... OP102 ---> HCP fMRI Volume completed [log: .../done_hcp_fmri_volume_OP102_....log]
     Failed:
     ... OP103 ---> HCP fMRI Volume failed [log: .../error_hcp_fmri_volume_OP103_....log]
---> Not all tasks completed fully!
```

The counts come first, then the sessions grouped by how they ended, and each
line names the comlog that holds the detail. So the path from "something went
wrong" to the file that explains it is a single glance.

The summary distinguishes three possible outcomes for a session. *Successful*
and *failed* are self-explanatory. *Did not complete* covers the sessions that
never reported back at all, which happens when a job is killed, runs out of
memory, or loses its compute node — QuNex counts these separately, because "no
news" is not good news.

Finally, a run in which one or more sessions fail ends with a **non-zero exit
status**. This matters if you call QuNex from a shell script, a `&&` chain, a
CI step or a scheduler job: those can act on the exit status directly, without
anyone having to read the log.

## Comlogs

A comlog is created the moment an external call starts. While the call is
running, the file is prefixed `tmp_`:

```
tmp_<command>[_<logtag>]_<session id>_<date>_<hour>.<minute>.<second>.<microsecond>.log
```

QuNex prints the path as it starts the call, so you can watch the work as it
happens:

``` bash
# follow a running call as it writes its output
tail -f <study>/logs/<run folder>/comlogs/tmp_hcp_fmri_volume_OP101_*.log
```

When the call ends, the file is renamed to say how it went — which means you can
see the state of a whole run from a directory listing alone:

| Prefix | What it means |
|---|---|
| `tmp_` | the call is still running |
| `done_` | the call completed |
| `error_` | the call failed |
| `incomplete_` | the call ran, but a full file check found some of its outputs missing |

A call that exits with an error has failed. A call that exits cleanly is then
checked against the test file its command names, the one output whose presence
shows that the work was done. A call without a test file has failed when it
wrote an error line (`ERROR:`, `Error:` ...) into its comlog. The longitudinal
HCP commands are the exception: where their pipelines write results depends on
the pipeline version and the session naming, so they are judged by the
pipeline's exit code alone.

A command that makes several external calls in the course of processing one
session collects all of them in a **single** comlog, named after the QuNex
command. So one session processed by one command gives you one file to read,
in the order the work happened.

### Keeping and removing comlogs

Comlogs are kept by default. Since a large study can accumulate a great many of
them, `--log="remove"` deletes the comlog of any call that completed cleanly,
leaving the failures behind for inspection. Two safeguards apply when you ask
for that:

* a comlog whose contents report errors is kept even if the call otherwise
  looked successful — this covers tools that report a problem and still exit
  with a success status;
* the runlog records that the call ran and how it ended in any case, so the
  outcome survives the deletion of the file.

`--keep_comlogs` does the opposite and protects every comlog of a run,
regardless of what individual commands ask for.

### Comlogs when several sessions run at once

With `--parsessions` greater than 1, several sessions are processed
simultaneously, and each of them writes to its own comlog. Your terminal shows
the announcement of each call as it starts (with the path to follow), the
confirmation as each one finishes, and the closing summary. The detailed output
of each session lives in that session's comlog, which keeps the terminal
readable and each session's story in one piece.

## Batchlogs

When a command is submitted to a cluster queue with `--scheduler`, the standard
and error output of each submitted job is captured, both in one file, into the
run's `batchlogs` folder, named:

```
<batch system>_<command>[_job<job number>].<date>_<hour>.<minute>.<second>.<microsecond>.log
```

`<command>` is `run_recipe_<recipe>` for a recipe. The jobs a run spreads over
its sessions are numbered from `00`; a run without sessions submits one job,
whose name has no `_job` part, and a SLURM job array writes `_job<array index>`.
Each job's own runlog and comlogs are in the run's folder as well (see [Where the
logs are placed](#where-the-logs-are-placed)). `qunex_container` keeps its files
there too: the script each job runs in the container and, with `--scheduler`,
the script it submitted for each job beside that job's output. A `qunex
schedule` call given no `--output` writes the job's output there as
`<batch system>_schedule.<date>_<time>.log`.

These are the files to consult when a job never starts, or when the queueing
system itself has something to say. A dry run started with `qunex`, `--test`,
submits nothing and creates no `batchlogs` folder. `qunex_container` hands
`--test` on to the command: with `--scheduler` it still writes its scripts in
`batchlogs` and submits the jobs, each of which runs the command's dry run in
the container.

## Logging parameters

The following parameters can be added to any `qunex` command:

```
--logfolder       ... A path to place this run's logs in, or "legacy" for the
                      <study>/processing/logs layout [<study>/logs/<run folder>].
--logging         ... What to write: "full" (runlogs and comlogs), "runlog",
                      "comlog", or "none" [full].
--keep_comlogs    ... Protects every comlog of this run from removal. Given bare
                      or as "yes"/"no" [no].
--runlog_content  ... Whether the runlog also repeats the report of each
                      non-processing command: "manifest" or "full" [manifest].
```

`--logfolder` may also be written in the batch file header or in a recipe, and
the one on the command line wins (see [Where the logs are
placed](#where-the-logs-are-placed)).

Three more apply only to processing commands, such as the HCP pipeline and the
BOLD processing commands. Utility commands reject them as unknown parameters,
and Bash and MATLAB commands are not handed them:

```
--log             ... Whether a comlog is kept after its call succeeds: "keep"
                      or "remove" [keep].
--comlog_folders  ... Where comlogs are placed: "study", "session", "hcp", or a
                      path. Several can be given [study].
--logtag          ... An extra word placed in comlog names, useful for telling
                      several runs of the same command apart [].
```

### Choosing where comlogs are placed

`--comlog_folders` accepts one destination or several, separated by a comma or a
pipe (`|`). When you give several, the comlog is placed in the first and copied
to the others, so the same log can be found in more than one convenient place:

* `study` — the `comlogs` folder of the run's log folder,
  `<study>/logs/<run folder>/comlogs` by default, keeping all logs of a run
  together;
* `session` — `logs/comlogs` in the session's own folder,
  `<study>/sessions/<session id>/logs/comlogs`, so that a session's logs travel
  with the session if it is moved or archived;
* `hcp` — `logs/comlogs` in the session's HCP folder,
  `<study>/sessions/<session id>/hcp/<session id>/logs/comlogs`, next to the HCP
  results the call produced;
* any path you provide.

````{admonition} Destination values passed to --log
:class: note
`--log` also accepts the destination values `study`, `session` and `hcp`. When it
is given one, QuNex reads it as `--comlog_folders` and prints a warning naming
the values it moved, so that existing scripts keep working. Write new calls with
`--comlog_folders`.
````

## Setting the logging policy for a study

Repeating the same logging parameters on every command line is tedious and easy
to get wrong. Instead, the policy can be written once into a
`qunex_settings.yaml` file. QuNex reads two of them:

* a **user** file, from your home folder — `~/.qunex_settings.yaml` (also
  accepted as `~/qunex_settings.yaml`, `~/qunex/qunex_settings.yaml` or
  `~/.qunex/qunex_settings.yaml`);
* a **study** file, at `<study>/qunex_settings.yaml`.

The study file takes precedence over your user file, and any parameter given on
the command line takes precedence over both. So a study can set the house style
while you keep your personal preferences elsewhere, and you can still override
either for a single run. A study file whose `logging:` section is empty leaves
your user file's settings in place, and a `logging:` section that is not a
mapping of settings is reported as an error.

``` yaml
logging:
    enabled: true             # write logs at all
    runlog: true              # write the per-run summary log
    comlog: true              # write the per-call raw output logs
    outside_study: home       # home | cwd | <path>, when the run has no study
    layout: default           # default | legacy | nested
    keep_comlogs: false       # protect every comlog from removal
    comlog_folders: [study]   # study | session | hcp | <path>, one or more
    runlog_content: manifest  # manifest | full
    skip_commands: []         # commands to run without logging
    log_commands: []          # commands to always log
    skip_types: []            # command types to run without logging, e.g. [utility]
```

Most of these mirror the command line parameters above. Three are worth a word
of their own:

* `outside_study` decides where a run with no study folder writes its logs,
  whatever the layout: `home` (`~/qunex_logs`), `cwd` (the folder you are in),
  or a path of your choice, a relative one taken from the current folder. Each
  run gets a folder of its own there;
* `layout` chooses the folder arrangement of a study's logs: `default` gives
  each run its own folder under `<study>/logs`, `legacy` collects the logs of
  all runs in `<study>/processing/logs`, and `nested` is `default` plus a
  numbered subfolder, `<NN>_<command or script>`, for each step of a
  `run_recipe` run, external scripts included, with the recipe's `status`
  folder at the top. That
  is handy when a recipe has many steps and you want each step's logs on their
  own;
* `runlog_content` decides whether the runlog also repeats the report of each
  non-processing command. Under `manifest` the runlog carries the call, a
  status line naming the comlog, and the closing summary, while the report
  itself stays in the comlog. Choose `full` when you would rather have one
  self-contained file to read or to pass on to someone.

## A worked example

``` bash
# run from the study folder
qunex hcp_fmri_volume \
    --studyfolder="." \
    --batchfile="processing/batch.txt" \
    --parsessions="4" \
    --comlog_folders="study|session" \
    --log="keep"
```

The breakdown of the logging parameters is as follows:

* `--parsessions="4"` ... four sessions are processed at the same time, so four
  comlogs are being written at once
* `--comlog_folders="study|session"` ... each comlog is placed with the study's
  logs and copied into its own session's folder
* `--log="keep"` ... comlogs of successful calls are kept (this is the default,
  spelled out here for clarity)

While the command runs, the terminal announces each session as it starts, names
the comlog to follow, and confirms each session as it finishes. When it is done,
this is what has been written:

```
<study>
├── logs
│   └── 2026-08-11_10.02.10.104512_hcp_fmri_volume
│       ├── Log-hcp_fmri_volume-2026-08-11_10.02.10.104512.log
│       └── comlogs
│           ├── done_hcp_fmri_volume_OP101_2026-08-11_10.02.30.118324.log
│           ├── done_hcp_fmri_volume_OP102_2026-08-11_10.19.14.902551.log
│           └── error_hcp_fmri_volume_OP103_2026-08-11_10.44.51.663018.log
└── sessions
    ├── OP101
    │   └── logs
    │       └── comlogs
    │           └── done_hcp_fmri_volume_OP101_2026-08-11_10.02.30.118324.log
    ├── OP102
    │   └── logs
    │       └── comlogs
    │           └── done_hcp_fmri_volume_OP102_2026-08-11_10.19.14.902551.log
    └── OP103
        └── logs
            └── comlogs
                └── error_hcp_fmri_volume_OP103_2026-08-11_10.44.51.663018.log
```

Reading that back: the runlog gives you the whole run at a glance and tells you
that `OP103` failed; the `error_` file named in its summary line holds the
output of the call that failed; and because `session` was among the comlog
destinations, each session also carries a copy of its own log. The command
itself ended with a non-zero exit status, so a script wrapping this call would
have noticed the failure without reading anything at all.
