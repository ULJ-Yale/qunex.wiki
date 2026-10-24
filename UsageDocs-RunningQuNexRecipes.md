# Running QuNex recipes

Often preprocessing and analysis of data in a study progresses through a number of steps using commands that are executed in a standard sequence and with a specific set of parameters. QuNex allows such sets of commands to be grouped in YAML files that contain named recipes that define command sequences. Each of these recipes can combine multiple commands with common and/or specific parameters. This setup allows one to design a predefined set of steps that can be run with a single command. This allows careful design and explicitly documented processing and analysis of all steps in a study.

The QuNex command that enables running such recipes is `run_recipe`. It is invoked using the following call:

``` bash
qunex run_recipe \
    --recipe_file=<path to the recipe file> \
    --recipe=<name of the recipe to run> \
    [--steps=None] \
    [--startwith=None] \
    [--logfolder=None] \
    [<extra arguments>]
```

The `run_recipe` command takes two parameters:

* `--recipe_file` - path to a YAML file that contains recipe definitions, see below for examples.
* `--recipe` - the name of the recipe from the `recipe_file` to run.

This way the `run_recipe` command will execute all commands in the `recipe` in the defined sequence.

## Logging

All the logs of a `run_recipe` call are kept in one folder, however the recipe is run: on its own, with `--batchfile` or `--sessions`, with `--scheduler`, or through `qunex_container`. By default it is the study's `logs` folder, in a folder named after the date and time the run was started and the recipe: `<studyfolder>/logs/<date>_<time>_run_recipe_<recipe>` (`<date>_<time>_run_recipe_steps` for `--steps` without a recipe file). The study is the one named on the command line, else in the recipe file (see below), else in the header of the batch file the command line names, else the one marked by `.qunexstudy` at or above the current folder; with none, the logs go where the logs of a run outside a study go, `~/qunex_logs` unless the `outside_study` setting says otherwise. `run_recipe` prints the folder as `---> Logs: <folder>`.

The folder holds the `run_recipe` runlog; the runlog and comlogs of every command the recipe runs, and of every recipe run for a set of sessions, scheduled or not; and the commands' status records, `status/<NN>_<command>-<date>_<time>.yaml`, through which each command tells the recipe how it went.

The folder is created before the first command runs, so a recipe can name a study that its own `create_study` step creates. To keep the logs elsewhere, give the folder with `--logfolder`, or as `logfolder` among the recipe file's global or recipe parameters; one given on the command line wins over the recipe file's. A relative one is taken from the study the run names, once that study exists: before the recipe's `create_study` step has made it, and when no study is named, it is taken from the current folder. A `logfolder` written against a single command sends only that command's logs elsewhere. For the legacy layout in `<studyfolder>/processing/logs`, the `nested` layout that gives each command of a recipe a numbered folder of its own, and the logs of a run outside a study, see [Logging and log files](Overview-Logging). If the folder cannot be created the `run_recipe` command will exit with a failure.

Individual commands that are run can generate their own logs, the presence and location of those logs depend on the specific command and settings specified in the recipe file.

## Dry runs

`run_recipe --test` (or `test` among the recipe's parameters) is a dry run of the whole recipe. Each processing command is handed `--test` and reports what it would do; a bash or MATLAB command is named in the log as `test, not run: <call>` and not run; a utility command that does not take `--test`, and every `external` script, is likewise named, as `test, not run`, and not started. A step that reads what an earlier, not run step would have written may then report it missing.

## Failures

`run_recipe` is checking for a successful completion of commands that it runs. If any of the commands fail to complete successfully, the execution of the commands will stop and the failure will be reported both in stdout as well as the log.

## The recipe YAML file

The commands to run and the parameters to use when running them are specified using a recipe file in the YAML format.

Inside the YAML file, you can use the `global_parameters` block to define global parameters in the form of `<parameter>: <value>` pairs. These are the settings that will be used as defaults throughout the defined recipes and commands.

The study is best named there once, with `studyfolder`, the main path parameter of QuNex: every QuNex command in the recipe is given it, the commands that work on sessions take them from its `sessions` folder (`<studyfolder>/sessions`), and the logs go to its `logs` folder. Set `sessionsfolder` as well only when the sessions are in another folder; a sessions folder named in the recipe, on the command line or in the batch file header always wins over `<studyfolder>/sessions`. With neither given, the commands use the current folder.

Relative paths in a recipe follow QuNex's general rule (see the section *Relative paths* of [QuNex general usage overview](Overview-GeneralUse)):

* a relative `studyfolder` is taken from the folder `run_recipe` is started in;
* a relative `--sessionsfolder` on the command line is taken from the study named there, else from the recipe's, else from the current folder;
* everything else a QuNex command of the recipe is given is taken from the study that command works in, once that study exists: the one named on the command line, else the one stated against the command, else the recipe's;
* `--recipe_file` is taken from the study named on the command line (or the folder a `--sessionsfolder` on the command line is in), else from the current folder;
* a relative `--batchfile` or `--sessions` list is taken from that same study, else from the recipe's, else from the current folder, and `--sessions` patterns are matched in the sessions folder of that study.

The `recipes` block is used for defining recipes that chain/link QuNex commands together. Each recipe starts with a name that is used for the `recipe` parameter of the `run_recipe` command, followed by a list of commands to execute. Here, you can define both recipe level parameters that are applied over all commands in a recipe, and command level parameters that are used only for a specific command. Recipe level parameters are written in the recipe's `parameters` block, and the commands, each with its own parameters, in its `commands` block (see the example below).

Parameter values can also be specified in the command call itself (`qunex run_recipe`); these have the highest priority and will override all parameter values set inside the recipe file.

### Parameters a step is not to inherit

A parameter stated for the whole run is passed to every command that accepts it. When a step must not have one, say so. This is the reliable way to express it, and the recommended one — a recipe that states what its steps do not inherit reads correctly to the next person and does not depend on QuNex working anything out.

There are two ways to write it, and they mean the same thing. Use `unset_parameters`, which takes a parameter name, a comma separated list of them, or an array:

```
- create_session_info:
    mapping          : /data/specs/hcp_mapping.txt
    unset_parameters : batchfile
```

or write the name itself with a leading `-` and no value, which keeps it on the parameter's own line:

```
- create_session_info:
    mapping    : /data/specs/hcp_mapping.txt
    -batchfile :
```

Both are accepted against a single command and in a recipe's `parameters` block, where they apply to every command of that recipe. Neither is allowed in `global_parameters`: a parameter unset for every command of the run is one you need not write at all, and QuNex will tell you so rather than ignore it.

Note that an empty value does **not** unset a parameter. `''` and `None` are values that commands accept — `img_suffix : ""` states the empty string — so removing a parameter has to be said explicitly.

`unset_parameters` is about what the *recipe* hands a step. What a *batch file* hands a command is a separate question with its own two parameters, described in [Batch files](Overview-FileBatch):

| to stop | write | where it can be written |
|---|---|---|
| what the recipe hands a step | `unset_parameters`, or `-<name>:` | against a command, or for a recipe |
| what the batch file's header states | `unset_batch_header_parameters` | the command line, against a command, for a recipe, or globally |
| what the batch file states for one session | `unset_batch_session_parameters` | the command line, against a command, for a recipe, or globally |

The batch ones are allowed in `global_parameters` where `unset_parameters` is not, and the difference is not an oversight: the recipe cannot sensibly unset what it supplies itself for every command, but "no step of this run takes anything from the header" is a statement about a different file. The batch ones also accept glob patterns and `all`, since a header can state a great many parameters at once.

### A batch file the recipe itself creates

Recipes commonly state the study's `batchfile` in `global_parameters` and then build that file with `create_batch` partway through. The commands before it cannot be given a file that does not exist yet, and `create_batch` cannot be told to take its sessions from the file it is about to write. QuNex therefore withholds the run wide `batchfile` from every step up to and including the one that writes it, and says so in the log. Those steps select their sessions from the study's sessions folder, as they must.

This is a safety net, not a substitute for saying what you mean. Three things follow from it:

- If the batch file **already exists** and the recipe rebuilds it, it is still withheld — so that running a recipe a second time does what running it the first time did — and a warning says so. If one of the earlier commands is meant to read the file that is there, state `batchfile` against that command. If none of them is, `unset_parameters: batchfile` says so and the warning stops.
- If **nothing creates the file** and it does not exist, the recipe does not start, and the error names the commands that would have been given it. This is the case of a recipe file whose batch file is built by a different recipe: state the exclusion in the recipe that runs first, and it is then correct however it is invoked.
- If your recipe's commands all resolve their sessions from the study's sessions folder, none of this applies — nothing takes a batch file, so nothing is withheld or refused.

### External scripts

You can use the `external` keyword (`script` in older recipe files, which still works) to invoke execution of your own scripts in the recipe. The script can be executed at the beginning, between QuNex commands or at the end of a recipe, meaning that you can seamlessly intertwine your own analyses and processing in-between QuNex commands. The only thing you need to provide is the path to the script, as `path`. Any other parameters written under the step are passed to the script as `--<parameter>=<value>`; set `external_parameter_prefix` and `external_parameter_delimiter` to use a prefix other than `--` or a delimiter other than `=`. Bash (`.sh`), python (`.py`) and R (`.R`) scripts are supported.

A relative `path` is found in the study, and the script runs there, so the relative paths it is given are taken from the study too. A script that runs before the study exists, such as one before the recipe's `create_study` step, is found and run in the folder `run_recipe` was started in, even though the recipe's log folder is already in the new study: a study folder that holds nothing but the recipe's logs counts as one that does not exist yet.

### Example

Here is an example of a recipe file:

```
global_parameters:
  studyfolder       : /data/qx_study
  sessions          : OP101,OP102
  overwrite         : "yes"
  batchfile         : /data/qx_study/processing/batch.txt

recipes:
  onboard_dicom:
      commands:
          - external:
              path: /data/scripts/download_data.sh
          - create_study
          - import_dicom:
              inbox: /data/qx_data
              archive: leave
          - create_session_info:
              mapping: /data/qx_specs/hcp_mapping.txt
          - create_batch:
              targetfile: /data/qx_study/processing/batch.txt
              paramfile : /data/qx_specs/hcp_parameters.txt
          - setup_hcp

  hcp_preprocess:
      parameters:
          parsessions: 2

      commands:
          - hcp_pre_freesurfer
          - hcp_freesurfer
          - hcp_post_freesurfer
          - hcp_fmri_volume
          - hcp_fmri_surface

  hcp_denoise:
      commands:
          - hcp_icafix:
              hcp_matlab_mode: "{{$MATLAB_MODE}}"
          - hcp_msmall:
              hcp_matlab_mode: "{{$MATLAB_MODE}}"
```

## Examples

Here are a few examples on running lists of commands:

The first call will execute all the commands in recipe `onboard_dicom`. Note that this recipe starts with an `external` script. So before executing the first QuNex command (`create_study`), QuNex will execute the `/data/scripts/download_data.sh` bash script which downloads some data that will be used later on. The study is named once, in `global_parameters`, so `create_study` creates it and the commands after it work in it.

``` bash
qunex run_recipe \
    --recipe_file="/data/settings/recipe.yaml" \
    --recipe="onboard_dicom"
```

The second call will execute all the steps of the HCP minimal preprocessing pipeline in sequence. Two sessions will be processed in parallel: since we are using a scheduler, QuNex will create 1 job for each of the sessions. Every job logs in the one folder of the run, in the study's `logs` folder (see [Logging](#logging)).

``` bash
qunex run_recipe \
    --recipe_file="/data/settings/recipe.yaml" \
    --recipe="hcp_preprocess" \
    --studyfolder="/data/qx_study" \
    --batchfile="/data/qx_study/processing/batch.txt" \
    --scheduler="SLURM,jobname=hcp,time=04-00:00:00,mem-per-cpu=32G,partition=day"
```

The third call will execute `hcp_icafix` and `hcp_msmall`, this example showcases how we can inject parameter values into recipes through environment variables.

``` bash
export MATLAB_MODE="compiled"
qunex run_recipe \
    --recipe_file="/data/settings/recipe.yaml" \
    --recipe="hcp_denoise"
```

The fourth call runs a list of commands in sequence without a recipe file. With no `global_parameters` to name the study in, the study folder is given on the command line, and every command is given it from there.

``` bash
qunex run_recipe \
    --studyfolder="/data/qx_study" \
    --batchfile="/data/qx_study/processing/batch.txt" \
    --steps="hcp_pre_freesurfer,hcp_freesurfer,hcp_post_freesurfer"
```

## run_recipe parameters

### Core parameters

`run_recipe` is executed using the following parameters:

* `--recipe_file`

  ... Path to a YAML file that contains recipe definitions.

* `--recipe`

  ... Name of the recipe in the recipe_file to run.

* `--steps`

  ... A comma separated list of steps (QuNex commands) to run. This can be used to run only a subset of commands from the recipe or as an alternative to specifying the recipe file and a recipe name.

* `--startwith`

  ... Name of the step (QuNex command) in the recipe to start with. If provided, the execution of the recipe will start with the specified step, skipping any preceding steps.

* `--logfolder`

  ... The folder the run logs in: the `run_recipe` runlog, and the runlogs, comlogs and status records of every command and every recipe run (see [Logging](#logging)). A relative path is taken from the study the run names once that study exists, else from the current folder; `legacy` is `<studyfolder>/processing/logs`. A `logfolder` the recipe file states is used when the command line gives none. [`<studyfolder>/logs/<date>_<time>_run_recipe_<recipe>`]

### Parameter injection

Inside the `recipe` YAML file you can define placeholder parameter labels which can then be dynamically injected from the system environment. To do this, encapsulate a placeholder parameter value with double curly braces, and put it in quotes, as YAML would otherwise read the braces as a mapping:

``` yaml
qunex_parameter : "{{$parameter_label}}"
```

Now we can set the `parameter_label` by setting the environment variable called `parameter_label`, for example:

``` bash
export parameter_label=<some_value>

# once the variable is set we can execute run_recipe
qunex run_recipe \
    ...
```

Above, the `{{$parameter_label}}` in the recipe file will be replaced with `<some_value>` when `run_recipe` is executed.

Where the run logs is decided when it starts, before any of its commands runs, so a label in the recipe's `studyfolder`, `sessionsfolder` or `logfolder` places the logs only when it can be resolved there: from the environment `qunex` is started in, from the `export NAME=value` statements of `--bash` for a run given `--scheduler` (the commands `--bash` runs on the compute node before the recipe), and, for `qunex_container`, from those of `--bash_post`. Only values written out, `$NAME` and `${NAME}`, and a leading `~` are read from those exports; what a sourced file, a command or a statement after `||` sets is not seen. A label that can not be resolved there is reported with a warning, and does not place the run: its logs then go where those of a run that names no study go, though `run_recipe` itself resolves the label once it runs, if the variable is set by then. Export the variable before the run starts or in `--bash`/`--bash_post`, or name `--studyfolder` or `--logfolder` on the command line.

### Parameters allowing parallel processing

To setup run_recipe parallelism, you can use the traditional parsessions and parelements parameters.

* `--parsessions`

  ... An optional parameter specifying how many sessions to run in parallel.

* `--parelements`

  ... An optional parameter specifying how many elements to run in parallel within each of the jobs (e.g. how many bolds when bold processing).

* `--scheduler`

  ... An optional scheduler settings description string. If provided, each `run_recipe` invocation will be scheduled to run on a separate cluster node.

If these parameters are provided, the processing of the sessions will be split so that `parsessions` sessions will be processed by each separate `run_recipe` invocation. If `scheduler` is specified, each `run_recipe` invocation will be scheduled as a separate job on a cluster, and every job logs in the run's log folder.

A `scheduler` stated in the recipe file for a command submits that command to the scheduler: `run_recipe` does not wait for its jobs, goes on to the next command while they run, and says so with a warning. To run the commands of a recipe in order on a cluster, schedule the `run_recipe` call itself.
