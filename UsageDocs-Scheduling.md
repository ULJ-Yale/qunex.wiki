# Parallel Execution and Scheduling of QuNex commands

## Parallelism in QuNex

QuNex provides native support for parallel processing. To process multiple sessions in parallel use the `parsessions` parameter. Some commands also allow parallelism on a lower level, the level of individual elements within sessions, to process several of these elements in parallel use the `parelements` parameter. For example, with `parelements` you can process multiple BOLDs in [`hcp_fmri_volume`](../../api/gmri/hcp_fmri_volume.rst) or [`hcp_fmri_surface`](../../api/gmri/hcp_fmri_surface.rst) in parallel. If you are not using a scheduler, QuNex will execute everything sequentially by default (`parsessions=1, parelements=1`).

When using a scheduler, QuNex will by default create a separate job for each session in the study, inside each job everything will run sequentially. As a result all sessions will be processed in parallel as independent jobs. So, if you are using the scheduler and you do not provide the `parjobs` parameter in a study with 10 sessions QuNex would spawn 10 jobs.

If you are using the scheduler (via the `scheduler` parameter) and want to fine tune QuNex's parallelism, you can also specify how many jobs you want QuNex to create through the `parjobs` parameter. QuNex will then automatically distribute sessions in your study over these jobs. How sessions get distributed also depends on the `parsessions` parameter. For example, if I schedule a QuNex command in a study with 10 sessions and set `parjobs` to 2 and `parsessions` to 5 then 5 sessions will be run in parallel within the first spawned job and the other 5 within the second spawned job. If you do not provide the `parsessions` parameter then QuNex will distribute all of the sessions across spawned jobs uniformly and execute them in sequence inside each of the jobs. For example, if we have 13 sessions and set `parjobs` to 4, QuNex will create 4 jobs, 3 jobs will execute 3 sessions and 1 will execute 4 sessions in a sequential manner.

Note that the values of the scheduling parameters (`parjobs`, `parsessions` and `parelements`) are only setting the upper bounds for each level of parallelism. If I set `parjobs` to 5 and `parsessions` to 10 in a study that has only 2 sessions then QuNex will spawn a single job that will run both sessions in parallel. Furthermore, QuNex does not spawn more jobs than it needs to run all the sessions with up to `parsessions` of them in parallel inside each job. For example, if my study has 10 sessions, and I set `parjobs` to 5 and `parsessions` to 4 then QuNex will spawn only 3 jobs, as 3 jobs running up to 4 sessions each are enough for all 10 sessions. On that note, if `parjobs` is not set then QuNex will spawn a job for every `parsessions` sessions, e.g. 5 jobs, each running 2 sessions in parallel, for a study with 10 sessions and `parsessions` set to 2.

With SLURM schedulers users can facilitate the extremely efficient and convenient functionality of SLURM job arrays. To use this option, you have to set the `array` option for SLURM, e.g. `--scheduler="SLURM,array,cpus-per-task=4,time=48:00:00,mem-per-cpu=8000,jobname=surface"`. With job arrays the `parsessions` parameter is ignored and each session is assigned its own job within the array, `parelements` still determines the amount of elements that will run in parallel within a job.

## Scheduler functionality overview

Currently you can use the QuNex's internal scheduling implementation to schedule commands via three commonly used schedulers: SLURM, PBS and GridEngine. For more information about scheduling please consult the following resources:

* [What is scheduling?](https://en.wikipedia.org/wiki/Scheduling_(computing))
* [SLURM](https://slurm.schedmd.com/)
* [PBS](https://en.wikipedia.org/wiki/Portable_Batch_System)

In all three cases the scheduling is achieved via the `scheduler` parameter. The `scheduler` parameter should be a comma separated list of scheduler parameters. The first parameter has to be the scheduler name (PBS, SLURM or GridEngine) and the rest of the parameters are `key=value` pairs that are passed as settings to the scheduler (GridEngine settings are passed as they are written, see [GridEngine details](#gridengine-details)). Key here represents a scheduler's parameter (or flag), while value represents the value that we want to set to that particular parameter. The examples below show how to schedule the QuNex `hcp_fmri_surface` command via SLURM and PBS.

If you wish to execute any bash commands on the compute node before the scheduled QuNex command, you can use the `bash` parameter. For example, setting `--bash="module load CUDA/9.1.85"` will first execute the `module load` command and then execute the scheduled QuNex command. A recipe's `{{$NAME}}` labels that say where a `run_recipe` run logs are resolved before the job is submitted, from the environment it is submitted from and from the `export NAME=value` statements of `--bash`; a variable a sourced file or a module sets is not seen there (see *Parameter injection* in [Running QuNex recipes](UsageDocs-RunningQuNexRecipes)).

Note here that scheduler parameters that determine required computational resources (`cpus-per-task` in SLURM, `nodes` and `ppn` in PBS) are set automatically based on the defined parallelism (based on the `parsessions` and `parelements` parameters). If users are not satisfied with these automatically calculated defaults they can set the scheduler parameters manually.

Give `--scheduler` on the command line. A job reads the batch file again when it starts, so a scheduler stated in the batch file header would have every job submit itself rather than run: a processing command whose batch file header states one stops with an error saying so, and the other commands are submitted only by `--scheduler` on the command line.

A scheduled job starts in the folder the command was run from, on every scheduler: QuNex adds the `cd` to the job, as PBS and GridEngine would otherwise start it in your home folder. The job is handed the study folder, the sessions folder, the batch file and a list of sessions as absolute paths (the study also when the batch file header names it), so it works in the same study as the command that submitted it, and takes its relative paths from it as that command does (see the section *Relative paths* of [QuNex general usage overview](Overview-GeneralUse)). `--scheduler_workdir` names another folder to start the job in; a relative one is taken from where the run takes its other relative paths from — the study, once the run knows it — and for `run_recipe` from the folder it was started in. A `run_recipe` job is handed the recipe file rather than the study, because a study on its command line would override the one each step states: it reads the recipe file, and the batch file header its steps read, again in the folder it starts in, so with `--scheduler_workdir` name the study in them as an absolute path.

Each job decides its study, and where it takes its relative paths from, again when it starts. A run whose study does not exist yet takes them from the current folder, and warns that its jobs decide again: a job that starts after an earlier one has created the study takes them from the study. Give such paths as absolute paths, or create the study first.

### SLURM

``` bash
qunex hcp_fmri_surface \
    --studyfolder="/data/testStudy" \
    --batchfile="/data/testStudy/processing/batch.txt" \
    --overwrite="yes" \
    --parsessions=2 \
    --parelements=4 \
    --scheduler="SLURM,cpus-per-task=8,time=48:00:00,mem-per-cpu=2000,jobname=surface"
```

### PBS

``` bash
qunex hcp_fmri_surface \
    --studyfolder="/data/testStudy" \
    --batchfile="/data/testStudy/processing/batch.txt" \
    --overwrite="yes" \
    --parsessions=2 \
    --parelements=4 \
    --scheduler="PBS,nodes=1:ppn=4,walltime=48:00:00,mem=8gb,jobname=surface"
```

## Logs of a scheduled run

A scheduled run keeps all its logs in one folder, the run's log folder, which it prints as `---> Logs: <folder>` (see [Logging and log files](Overview-Logging)). Every job is handed that folder with `--logfolder`, so each job's runlog and comlogs sit beside the runlog of the call that submitted it, and each job's own output, its standard output and error together, is in the folder's `batchlogs`:

```
<study>/logs/2026-08-11_10.02.10.104512_hcp_fmri_surface/
├── Log-hcp_fmri_surface-2026-08-11_10.02.10.104512.log      <- the submission
├── Log-hcp_fmri_surface-2026-08-11_10.05.41.336021.log      <- job 00
├── Log-hcp_fmri_surface-2026-08-11_10.05.43.090875.log      <- job 01
├── batchlogs
│   ├── SLURM_hcp_fmri_surface_job00.2026-08-11_10.02.11.207446.log
│   └── SLURM_hcp_fmri_surface_job01.2026-08-11_10.02.11.311902.log
└── comlogs
    ├── done_hcp_fmri_surface_OP101_2026-08-11_10.05.42.118324.log
    └── done_hcp_fmri_surface_OP102_2026-08-11_10.05.44.902551.log
```

A job's output is named `<scheduler>_<command>_job<NN>.<date>_<time>.log`, the jobs numbered from 00, or `<scheduler>_<command>.<date>_<time>.log` when the run has no sessions to spread over jobs; `<command>` is `run_recipe_<recipe>` for a recipe, and a SLURM job array writes `_job<array index>`. A dry run started with `qunex`, `--test`, submits nothing and creates no `batchlogs` folder: it records each job it would have submitted, with its command, as `test, not submitted`. `qunex_container` hands `--test` on to the command, so it still submits its jobs, each of which runs the command's dry run in the container.

## Scheduling details

Besides the settings flags that are scheduler dependent, you can use the `jobname` and `jobnum` flags to define the final name of the scheduled job:

* `jobname` - the name of the job to run [the name of the command when it is run over sessions, `qx_schedule` otherwise],
* `jobnum` - the number of the job being run. When QuNex spreads a run over several jobs, it numbers them itself, starting with 0.

The final name of the scheduled job is composed as `<jobname>_<jobnum>`, or is `<jobname>` alone for a job without a number. Set the name of the job with `jobname` rather than with a scheduler specific flag (e.g., `N` for PBS, `J` for SLURM), as QuNex submits the job under the name it composes.

### SLURM details

For SLURM any provided key/value or parameter/value pair will be passed in the form: `#SBATCH --<key>=<value>`

Some of the possible keys/parameters to set are:

* `partition`        ... The partition (queue) to use
* `nodes`            ... Total number of nodes to run on
* `cpus-per-task`    ... Number of cores per task
* `time`             ... Maximum wall time DD-HH:MM:SS
* `constraint`       ... Specific node architecture
* `mem-per-cpu`      ... Memory requested per CPU in MB
* `mail-user`        ... Email address to send notifications to
* `mail-type`        ... On what events to send emails

### PBS details

PBS uses various flags to specify parameters. Be careful that the settings string includes only comma separated `key=value` pairs. Scheduler will then do its best to use the right flags. Specifically:

Keys: `mem`, `walltime`, `software`, `file`, `procs`, `pmem`, `feature`, `host`, `naccesspolicy`, `epilogue`, `prologue` will be submitted using: `#PBS -l <key>=<value>`.

Keys: `j`, `m`, `o`, `S`, `a`, `A`, `M`, `q`, `t`, `e`, `l` will be submitted using: `#PBS -<key> <value>`

Key: `depend` will be submitted using: `#PBS -W depend=<value>`

Key: `umask` will be submitted using: `#PBS -W umask=<value>`

Key: `nodes` is a special case. It will be submitted as: `#PBS -l nodes=<value>`, and when it is not given, QuNex submits `#PBS -l nodes=1:ppn=<parsessions × parelements>`.

The name of the job is submitted as `#PBS -N <name>`, see [Scheduling details](#scheduling-details).

### GridEngine details

For GridEngine the comma separated list of settings is unwrapped and each setting is passed to the scheduler as it is written, except for `jobname`, which is submitted as `N`. For example, `--scheduler="GridEngine,jobname=example_job,l h_rt=24:00:00,pe smp 1,l mem_free=32G"` will be submitted using:

```
#$ -N example_job
#$ -l h_rt=24:00:00
#$ -l mem_free=32G
#$ -pe smp 1
```

The computational resources are not set automatically for GridEngine, request them in the settings string (e.g. with `pe smp <number of cores>`).

## A Visualization of Parallelism and Scheduling in QuNex

The figure below visualizes the parallelism and scheduling logic in QuNex. Panel A shows the study information, our sample study has 4 sessions and each session has 5 BOLDs. Panel B visualizes the default execution, QuNex will create an individual job for each session, within each sessions elements/BOLDs will run in a serial fashion. Panel C shows a completely serial execution, where all elements/BOLDs will be executed in a serial fashion within a single job. Panel D shows complete parallelism within a single job, where all elements/BOLDs will be executed in parallel.

![QuNex Parallelism and Scheduling](Images//QuNexParallelism.png)
