# HCP MSMAll pipeline

````{admonition} Prerequisites
* [HCP ICAFix](UsageDocs-HCPICAFix)
````

For all HCP pipeline steps please refer to [Running the HCP pipeline](UsageDocs-RunningPreprocessHCP). For an overview on how to prepare data and run the HCP preprocessing steps, see [Overview of steps for running the HCP pipeline](UsageDocs-HCPPreprocessing).

The integration of HCP MSMAll pipelines into the QuNex suite implements two commands:

* [`hcp_msmall`](../../api/gmri/hcp_msmall.rst)

    Runs the MSMAll step of HCP Pipelines. This step computes the MSMAll registration based on resting-state connectivity, resting-state topography, and myelin-map architecture.

* [`hcp_dedrift_and_resample`](../../api/gmri/hcp_dedrift_and_resample.rst)

    Runs the DeDriftAndResample step of HCP Pipelines. This step applies the MSMAll registration to a specified set of maps and fMRI runs.

Note that if the MSMAll step finishes successfully, the DeDriftAndResample step will execute automatically. To disable this automatic execution of DeDriftAndResample set the `--hcp_msmall_resample` parameter to `FALSE`.

MSMAll/DeDriftAndResample is intended for use with fMRI runs cleaned with hcp_icafix. Except for specialized/expert-user situations, the `--hcp_icafix_bolds` parameter should be identical to what was used in hcp_icafix. If `hcp_icafix_bolds` is not provided MSMAll/DeDriftAndResample will assume multi-run ICAFix was executed with all bolds bundled together in a single concatenation called `fMRI_CONCAT_ALL`. (This is the default behavior if `hcp_icafix_bolds` parameter is not provided in the case of hcp_icafix).

A key parameter in hcp_msmall is `hcp_msmall_bolds`, which controls the fMRI runs that enter into the computation of the MSMAll registration. Since MSMAll registration was designed to be computed from resting-state scans, this should be a list of the resting-state fMRI scans that you want to contribute to the computation of the MSMAll registration.

However, it is perfectly fine to apply the MSMAll registration to task fMRI scans in the DeDriftAndResample step. The fMRI scans to which the MSMAll registration is applied are controlled by the `--hcp_icafix_bolds` parameter, since typically one wants to apply the MSMAll registration to the same full set of fMRI scans that were cleaned using hcp_icafix.

Instead of full bold names, you can also use bold tags from the batch file. Assume that the text below is an excerpt from a `batch.txt` file:

``` bash
1: bold1:REST1         : rfMRI_REST1_PA ...
2: bold2:REST1         : rfMRI_REST1_AP ...
3: bold3:REST2         : rfMRI_REST2_PA ...
4: bold4:REST2         : rfMRI_REST2_AP ...
5: bold5:GUESSING      : tfMRI_GUESSING_PA ...
6: bold6:GUESSING      : tfMRI_GUESSING_AP ...
```

Using this batch file one might set `hcp_msmall_bolds=REST1,REST2` to conveniently specify all REST bolds for the `--hcp_msmall_bolds` parameter.

If `--hcp_icafix_bolds` names two or more multi-run ICAFix groups, `hcp_msmall` executes MSMAll once for every group, in the order in which the groups are listed, on the bolds of the group that `--hcp_msmall_bolds` selects (on all bolds of the group if it is not provided). All these runs write the same outputs, named by `--hcp_msmall_outfmriname` and `--hcp_msmall_outregname`, so each group replaces the outputs of the group before it, and the MSMAll registration that remains is the one computed from the last group. DeDriftAndResample then applies this registration to the bolds of every group. Keep `--parelements` at 1 for such a run: groups run in parallel write the same files at the same time.

`--hcp_msmall_bolds` is checked against every group, and the command stops with an error if one of its entries does not name a bold of a group, so with several groups it can only list bold tags that every group carries. For example, with `--hcp_icafix_bolds=CONCAT_REST2:REST2|CONCAT_GUESSING:GUESSING` (the multi-run example on the [HCP ICAFix](UsageDocs-HCPICAFix) page), `hcp_msmall` without `--hcp_msmall_bolds` ends with the registration computed from the `GUESSING` task bolds, and `--hcp_msmall_bolds=REST2` stops the command, as no bold of `CONCAT_GUESSING` is tagged `REST2`. To compute the registration from the bolds of one group only, run `hcp_msmall` with `--hcp_icafix_bolds` listing just that group, as it was given to `hcp_icafix`, and with `--hcp_msmall_resample=FALSE`, and then run `hcp_dedrift_and_resample` with all the groups:

``` bash
qunex hcp_msmall \
    --studyfolder="$study" \
    --batchfile="$study/processing/batch.txt" \
    --hcp_icafix_bolds="CONCAT_REST2:REST2" \
    --hcp_msmall_resample=FALSE

qunex hcp_dedrift_and_resample \
    --studyfolder="$study" \
    --batchfile="$study/processing/batch.txt" \
    --hcp_icafix_bolds="CONCAT_REST2:REST2|CONCAT_GUESSING:GUESSING"
```

## Specific parameters

Besides the shared parameters for HCP functions mentioned in the [General settings and information on HCP preprocessing pipeline Wiki](UsageDocs-HCPPreprocessGeneral) [`hcp_msmall`](../../api/gmri/hcp_msmall.rst) and [`hcp_dedrift_and_resample`](../../api/gmri/hcp_dedrift_and_resample.rst) use specific parameters that are listed in their online command reference.
