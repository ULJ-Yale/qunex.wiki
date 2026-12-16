# Fixel-based analysis with FSL WHIM

````{admonition} Prerequisites
* [HCP Diffusion](UsageDocs-HCPDiffusion)
* [HCP MMORF](UsageDocs-HCPMMORF)
````

In most of white matter, fibres of two or three tracts cross within a single voxel. A voxel-wise comparison of measures such as fractional anisotropy mixes them up. A fixel is one fibre population within a voxel, and a fixel-based analysis compares each of them on its own.

[WHIM](https://git.fmrib.ox.ac.uk/fsl/whim) is the FSL tool for it. It first builds a template that says how many fibres cross in each voxel and where they point. It then fits the same fibres to every session, so that fibre 1 of a voxel is the same tract in all of them, and their metrics can be compared. The method is described in [the WHIM paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC12319999/).

Within QuNex the analysis has three commands:

* [`fsl_whim_template`](../../api/gmri/fsl_whim_template.rst) builds the template, once per study,
* [`fsl_whim_metrics`](../../api/gmri/fsl_whim_metrics.rst) fits the template to each session,
* [`fsl_whim_glm`](../../api/gmri/fsl_whim_glm.rst) compares the sessions.

## The whole analysis

State the group of each session in the batch file, along with any covariates, if they are not there yet:

```
---
session: S01
subject: S01
group: patient
age: 34
hcp: hcp
```

The [`add_batch_labels`](../../api/gmri/add_batch_labels.rst) command can add them for you, from the command line or from a table (see [Batch files](Overview-FileBatch)).

Then run these commands. Relative paths are taken from the study folder.

```bash
# 1. map the diffusion data and the MMORF warps
qunex map_hcp_data \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --mappings="diffusion,mmorf_xfms"

# 2. build the template
qunex fsl_whim_template \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --whim_ncores=32

# 3. fit it to the sessions
qunex fsl_whim_metrics \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --whim_template="analysis/whim_template/template" \
    --whim_ncores=8 \
    --parsessions=4

# 4. list the sessions, with their groups and covariates
qunex create_list \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --info="group,age" \
    --results="diffusion/whim" \
    --listfile="processing/lists/whim.list"

# 5. compare the groups
qunex fsl_whim_glm \
    --studyfolder="/data/my_study" \
    --batchfile="processing/lists/whim.list" \
    --whim_covariates="age" \
    --whim_contrasts="patient>control,control>patient"
```

The last command also prints the [`run_palm`](../../api/gmri/run_palm.rst) call that gives corrected p values. Each step is described below. Add `--test` to any of them to see what it would do.

## Building the template

`fsl_whim_template` fits one, two and three fibres to all the given sessions together, and takes the number that fits best in each voxel. The results are in `analysis/whim_template`, or in the folder set with `--whim_outdir`, and the template itself is in its `template` subfolder.

**Which sessions to use.** Use all the sessions of the study, or a selection of 20 or more with the groups equally represented, given with `--sessions`. Compare only sessions that were fitted with the same template.

**Which voxels to use.** When `--whim_mask` is not given, the command makes a 2 mm white matter mask with FAST, from the T1w template that HCP MMORF registers to. It has about 63,000 voxels. A mask of your own also sets the resolution of the template. It has to be in the space that the sessions are registered to, and only voxels of 1 or more are used.

**How long it takes.** This is a long computation. One CPU core fits about 50 voxels per second, so with the default mask a template from 20 sessions takes in the order of 130 core hours. Set `--whim_ncores` to as many cores as there are. If the run is stopped, run the same command again and it goes on from the last image it completed.

### Using an existing template

A template can be used in any study whose sessions are registered to the same space, so one that was built in an earlier study with HCP MMORF data can be given to `fsl_whim_metrics` directly.

The template that the authors of WHIM provide is in the OMM-1 space. This is **not** the space of HCP MMORF: the two differ by about 4 mm, and the fibres of the template then point in the wrong direction in many voxels. Use it only with data that was registered to OMM-1, in which case set `--whim_xfm` to the warp of that registration, as a path in the `images` folder of a session.

## Fitting the template to the sessions

`fsl_whim_metrics` writes the metrics of each session to `images/diffusion/whim`. Set another name with `--whim_name` to keep the results of more than one template or model. Each metric is there in the space of the diffusion data (`_native`) and of the template (`_std`):

| Metric | Meaning | Model |
|---|---|---|
| `f_1`, `f_2`, `f_3` | signal fraction of each fibre | both |
| `d_per_1`, `d_per_2`, `d_per_3` | diffusivity across each fibre | `bas_dperp` |
| `d_a`, `d_iso` | diffusivity along the fibres, and outside of them | `bas_dperp` |
| `d` | the single diffusivity of the model | `bas` |
| `dyads_1`, `dyads_2`, `dyads_3` | direction of each fibre | both |

A fibre that the template does not have in a voxel has no value (nan) there.

Choose the model with `--whim_model`. The default one, `bas_dperp`, needs data with two or more shells. Use `bas` with data that has a single shell.

````{admonition} Values of the bas_dperp model are off in the current version of WHIM
:class: warning

WHIM does not multiply the diffusivity across a fibre (`d_per`) by the b-value, which makes the model wrong. In simulated data with the values in the first row, it gives those in the second one. When only `d_per` is raised, `f` falls as well:

| | `f_1` | `d_per_1` | `d_a` |
|---|---|---|---|
| simulated | 0.60 | 0.20 | 1.70 |
| estimated | 0.52 | 0.46 | 2.30 |
| simulated | 0.60 | 0.40 | 1.70 |
| estimated | 0.39 | 0.55 | 2.46 |

Do not read the values as physical units, and take a difference in `f` as one in `f` or in `d_per`. The `bas` model does not have this error, but it has no `d_per`, so a difference in it shows up in `f` there too.
````

## Comparing the sessions

`fsl_whim_glm` takes the [list file](Overview-FileList), makes the design from it, and writes the results to `analysis/whim`. Use `--whim_outdir` to keep the results of more than one comparison. A batch file can be used in place of the list file. The metrics are then read from `images/diffusion/<whim_name>`.

### Groups and covariates

The design has a column for each group. Name the covariates to add with `--whim_covariates`. They have to be numbers, and are demeaned over all the sessions. The command prints the design, with the session of each row, and stops if a session has no group or no value of a covariate.

Contrasts are stated by name in `--whim_contrasts`, separated by commas:

| Contrast | Tests whether |
|---|---|
| `patient>control` | patients have higher values than controls |
| `age` | values go up with age |
| `-age` | values go down with age |

When no contrasts are given, all the pairs of groups are compared, each both ways. To relate the metrics to a covariate in a single group, select it with `--filter`:

```bash
qunex fsl_whim_glm \
    --studyfolder="/data/my_study" \
    --batchfile="processing/lists/whim.list" \
    --filter="group:patient" \
    --whim_covariates="age" \
    --whim_outdir="analysis/whim_age"
```

For any other design, such as a paired one, prepare the design and the contrasts yourself and give them with `--whim_design` and `--whim_contrast_file`. They can be FSL `design.mat` and `design.con` files, or csv files with numbers only. The rows of the design have to be in the order in which the sessions are listed.

### Results

| File | Content |
|---|---|
| `<metric>_cope.nii.gz` | the effect, with a volume for each contrast |
| `<metric>_tstat.nii.gz` | its t value, with a volume for each contrast |
| `design.mat`, `design.con` | the design and the contrasts |
| `sessions.txt` | the session and the folder of each row of the design |
| `palm` | the input for PALM |
| `whim` | the output of `whim glm`, as it is |

A voxel is tested when all the sessions have a value there. The log lists how many there are for each metric.

````{admonition} Do not use the zscore images of WHIM
:class: warning

The `whim` folder also holds `<metric>_zscore.nii.gz` images. They are effects divided by their variance and not by their standard error, so they are not z values, and their size depends on the units of the metric. In simulated data without any difference between the groups, more than 90% of voxels were above 1.96. Use the `_tstat` images.
````

### Corrected p values

The t values are not corrected for multiple comparisons. To correct them, run [PALM](UsageDocs-GroupLevelStats) on the files in the `palm` folder. `fsl_whim_glm` prints the call for one of the metrics at its end:

```bash
qunex run_palm \
    --studyfolder="/data/my_study" \
    --image="analysis/whim/palm/f_1.nii.gz" \
    --mask="analysis/whim/palm/f_1_mask.nii.gz" \
    --design="name:analysis/whim/palm/design|d:d|t:t|f:none|eb:none" \
    --palm_args="n:5000|zstat|T" \
    --root="analysis/whim/palm/results/f_1"
```

Keep `--root` in a folder of its own, as `run_palm --overwrite=yes` removes all the images that start with it.

Each metric of each fibre is a test of its own, so also account for the number of those you run. The `T` argument turns on TFCE, which strengthens the effects that extend over neighbouring voxels. Here it looks for neighbours within the image of one fibre only. Where a tract is fibre 1 in one voxel and fibre 2 in the next, it is cut in two, and the test is less sensitive there than the fixel-based TFCE described in the WHIM paper, which is not part of the WHIM command line tool.

## Limits

* The comparison is a general linear model with one value per session. Repeated sessions of one participant are not independent, so they need a design of your own and exchangeability blocks in PALM.
* Template building runs on one machine, and does not submit jobs to a cluster itself. Use [`--scheduler`](UsageDocs-Scheduling) to run the command as a job.
* The commands take a template, mask or set of sessions that has changed since the results were made as an error, unless `--overwrite=yes` is given. Run `fsl_whim_metrics` again after the template is rebuilt, and `fsl_whim_glm` after that.
