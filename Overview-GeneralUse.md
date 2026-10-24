# QuNex general usage overview

This page contains some basic information about how to use QuNex and access basic help for QuNex commands.

## QuNex commands

QuNex Suite features an extensive and growing list of commands, which accomplish various operations.

To get some basic information simply run

``` bash
qunex
```

To get the comprehensive up-to-date list of all commands available in QuNex with short descriptions, run the following call from the terminal:

``` bash
qunex --a
```

To obtain further in-line documentation for a given command run:

``` bash
qunex <command_name> --h
```

When perusing documentation, please note the following conventions used:

* Square brackets `[]` denote a parameter that is optional. The value listed in the brackets is the default value used if the parameter is not explicitly specified.
* Angle brackets `<>` describe what value should be provided.
* Dashes or "flags" `-` in the documentation define input variables.
* Command names and parameters are either in small or "camel" case.
* Usage descriptions are in regular "sentence" case.
* Option values are usually specified in capital case (e.g. `YES`, `NONE`).

## Example

``` bash
qunex create_batch \
    --studyfolder="<path to study folder>" \
    [--sessionsfolder="<studyfolder>/sessions"] \
    [--sourcefiles="session_hcp.txt"] \
    [--overwrite="no"]
```

In the above example the user should provide the path to the study folder and optionally
set the sessions folder, source files and overwrite parameters. The sessions folder defaults to the
`sessions` folder of the study, the default value for the sourcefiles parameter is "session_hcp.txt"
and the default value for the overwrite parameter is "no".

## Study and sessions folders

`--studyfolder` is the main path parameter of QuNex. It names the study folder, and the folders a
command works with are found in it (see [Organization of files and folders within a QuNex study](Overview-FilesFoldersOrganization)):

* the sessions are in `<studyfolder>/sessions`,
* batch files and list files are written into `<studyfolder>/processing` by default,
* the results of longitudinal processing are in `<studyfolder>/subjects`, and
* the logs of each run are written to `<studyfolder>/logs` (see [Logging and log files](Overview-Logging)).

Use `--sessionsfolder` only when the sessions are kept somewhere other than the `sessions` folder of the
study. A sessions folder named on the command line, in the batch file header or in a recipe always wins
over `<studyfolder>/sessions`. A command given only `--sessionsfolder` takes the folder the sessions
folder is in to be the study folder, and a command given neither takes the current folder to be the
sessions folder. Give the study folder on the command line or in a recipe rather than in a batch file
header, so that the study can be moved without editing its files.

### Relative paths

A run knows its study when it names it with `--studyfolder` (on the command line, in a recipe or in
the batch file header), or when it names a sessions folder with `--sessionsfolder`; the folder that
sessions folder is in is then the study. When more than one of these names a study, the command line
wins over a recipe, and a recipe over the batch file header; a study named anywhere wins over the
folder a named sessions folder is in. From then on, every relative path the run is given is taken
relative to the study folder. This holds wherever the path is given: on the command line, in the batch
file header or a session's own `_key` entry, in a recipe, or inside a list, conc or parameter file the
command reads. It also holds for every kind of command: Python, Bash and MATLAB commands, recipe steps,
scheduled jobs and runs through `qunex_container`. QuNex does this by running the command, and every
script, MATLAB session and tool it starts, in the study folder.

Some runs keep taking relative paths from the current folder, as before:

* a run that names neither folder (a study found only through its `.qunexstudy` marker does not
  count);
* `create_study`, `manage_study` and `copy_study`, whose `--studyfolder` is the study they create;
* a run whose study does not exist yet when it starts, such as an import into a new study. A study
  folder that holds nothing but the logs QuNex writes there counts as one that does not exist yet.

Some paths have another base:

* `--studyfolder` itself is taken from the folder QuNex is started in, wherever it is written. So is a
  `--sessionsfolder` named without a study; one named together with a study (on the command line, in
  the batch file header or, for `run_recipe`, in the recipe) is taken from the study.
* The batch file, a `.list` file given to `--sessions` and the recipe file are read before QuNex knows
  every study the run may name. They are taken from the study the command line names (or the folder a
  `--sessionsfolder` on the command line is in), else from the current folder. For `run_recipe`, the
  batch file and the list are also taken from the study the recipe names.
* A parameter documented as relative to a session folder, a session's `hcp` folder or another folder
  of its own keeps that base (for example `--inputpath`, `--sourcefiles`, `--eddypath`). A `.names`
  file's mask stays relative to the `.names` file.
* `run_recipe` itself stays in the folder it was started in, and takes its own `--scheduler_workdir`
  and `--scheduler_environment` from there. Each QuNex step works in its own study. An external step
  is found in the study and runs there, or in the current folder while the study does not exist yet
  (see [Running QuNex recipes](UsageDocs-RunningQuNexRecipes)).
* `qunex_container`'s own options (`--container`, `--script`, `--bind`, `--cuda_path`) are taken from
  the folder it is started in. It finds the batch file, a `.list` file and the recipe file as QuNex
  does, and hands them, the study folder and a sessions folder named together with it to the command
  as absolute paths; a sessions folder named without a study is handed on as it is written (see
  [Running commands against a container using qunex_container](UsageDocs-Running-Containerized-QuNex-with-qunex_container)).
* A relative `--logfolder` follows this same rule; where the logs go otherwise is described in
  [Logging and log files](Overview-Logging).

`~` and environment variables are expanded in the study folder, the sessions folder, the log folder,
the batch file, the list file and the recipe file. Absolute paths are used as they are.

A run that works in a study other than the folder it was started in says so in its parameter report,
under the table of parameters:

```
     relative paths are taken from the study folder: /data/study
```

It also warns, on the console and in the runlog, about a relative value that names something in the
current folder and nothing in the study:

```
WARNING: Relative paths are taken from the study folder [/data/study], not from the current folder [/data]. These name something in the current folder and nothing in the study folder: --paramfile=specs/parameters.txt. Give them as absolute paths, or relative to the study folder.
```

For example, with the study in `/data/study`:

``` bash
# run from the study folder: the paths are relative to it, as they always were
cd /data/study
qunex hcp_pre_freesurfer --studyfolder=. --batchfile=processing/batch.txt

# the same call from any folder: the batch file is taken from the study
qunex hcp_pre_freesurfer --studyfolder=/data/study --batchfile=processing/batch.txt

# run from the folder above the study: this writes /data/study/processing/batch_hcp.txt
cd /data
qunex create_batch --studyfolder=study --targetfile=processing/batch_hcp.txt

# run from the sessions folder, naming neither folder: the current folder is used, as before
cd /data/study/sessions
qunex hcp_pre_freesurfer --batchfile=../processing/batch.txt
```

````{admonition} Changed in QuNex 1.6.0
:class: note
Relative paths used to be taken from the current folder, except in nine Bash commands, which took
them from the folder above the sessions folder. A call made from outside the study that gave paths
relative to the folder it was run from now gives them relative to the study, or absolute. The same
holds for a call started inside the study, in its sessions folder for example, that names
`--studyfolder` or `--sessionsfolder`: its relative paths, the batch file included, are now taken from
the study, so `--batchfile=../processing/batch.txt` given from the sessions folder with
`--sessionsfolder=.` no longer finds the file. Leave out the folder parameter, as in the last example
above, or give the paths relative to the study. To help
with that, QuNex warns about a relative value that names something only in the current folder, and
says in the parameter report which folder it works in. A study folder that holds nothing but the logs
QuNex wrote there counts as one that does not exist yet.
````

## General use syntax

QuNex commands are most commonly used through the `qunex_container` call. To do that, you simply replace `qunex` with `qunex_container` and provide the path to the container through the `--container` parameter. The general use form is:

``` bash
qunex_container <command_name> --parameter="<value>" --parameter="<value>" ... --container="<path>"
```

## QuNex versioning

QuNex follows the semantic versioning system: [https://semver.org/](https://semver.org/). Given a version number MAJOR.MINOR.PATCH:

* MAJOR version is increased when incompatible API changes are made,
* MINOR version is increased when functionality is added in a backwards-compatible manner, and
* PATCH version is increased when backwards-compatible bug fixes are introduced.

The version history and change log can be found in the `CHANGELOG.md` file within the QuNex repository: [https://github.com/ULJ-Yale/qunex](https://github.com/ULJ-Yale/qunex).

The QuNex version in the provided release is listed in the `VERSION.md` file or can be invoked via the command line by running:

``` bash
qunex --version
```
