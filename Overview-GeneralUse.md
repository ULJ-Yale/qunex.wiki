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
