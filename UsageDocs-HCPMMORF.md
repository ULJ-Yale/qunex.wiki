# HCP MMORF pipeline

````{admonition} Prerequisites
* [HCP PostFreeSurfer](UsageDocs-HCPPostFreeSurfer)
* [HCP Diffusion](UsageDocs-HCPDiffusion)
* [HCP MSMAll](UsageDocs-HCPMSMAll)
````

For all HCP pipeline steps please refer to [Running the HCP pipeline](UsageDocs-RunningPreprocessHCP). For an overview on how to prepare data and run the HCP preprocessing steps, see [Overview of steps for running the HCP pipeline](UsageDocs-HCPPreprocessing).

The MMORF chain registers a session's T1w, T2w and diffusion tensor images to MMORF space with FSL's multimodal registration. It runs after the FreeSurfer chain and does not replace it: it only replaces the volume registration to atlas space, and reuses the existing surface registrations. Its results are written to the `MMORFNonLinear` folder, beside `MNINonLinear`. BOLD data is not resampled to MMORF space.

Within QuNex the pipeline is run as three consecutive commands:

* [`hcp_pre_mmorf`](../../api/gmri/hcp_pre_mmorf.rst) fits a tensor to the lowest diffusion shell and runs the linear registration to the template,
* [`hcp_mmorf`](../../api/gmri/hcp_mmorf.rst) runs the nonlinear registration, on a GPU when one is available,
* [`hcp_post_mmorf`](../../api/gmri/hcp_post_mmorf.rst) resamples the images and surfaces to MMORF space and creates the diffusion mesh.

The chain is run in this order after the steps it depends on:

```
hcp_pre_freesurfer → hcp_freesurfer → hcp_post_freesurfer
    ├─ hcp_diffusion
    └─ hcp_fmri_volume → hcp_fmri_surface → hcp_icafix → hcp_msmall
         → hcp_pre_mmorf → hcp_mmorf → hcp_post_mmorf
```

````{warning}
At the time of writing `hcp_post_mmorf` can not finish on sessions processed with the current HCP Pipelines. `PostMMORF_generateSurfaceFiles.sh` stops on any file it expects and does not find, which includes the `BA` labels that `hcp_post_freesurfer` does not produce and the `MSMAll` versions of `MRcorrThickness`. QuNex can not work around this, so a real run stops partway and reports a failure until the HCP script is changed. `hcp_pre_mmorf` and `hcp_mmorf` are not affected, and neither is a `--test` run of `hcp_post_mmorf`.
````

## Parameters

QuNex sets up the mandatory parameters of the pipeline by itself, and a parameter you set replaces what it would have used:

* `--hcp_mmorf_lowest_shell_threshold` is detected from `T1w/Diffusion/bvals`, as the lowest shell rounded to 100 plus 200,
* `--hcp_mmorf_gradnonlin` is on when `T1w/Diffusion/grad_dev.nii.gz` exists,
* the templates are the `MMORF_*` images in the HCP Pipelines templates folder.

The optional flags of `hcp_post_mmorf` are passed only when their parameter asks for something other than HCP's default, so HCP's own defaults apply otherwise. `--hcp_hiresmesh`, `--hcp_lowresmesh` and `--hcp_inflatescale` are the parameters `hcp_post_freesurfer` reads, as this command uses the meshes it built, so a study set up with more low resolution meshes than 32k processes them here as well. `--hcp_mmorf_diffusionmesh`, `--hcp_mmorf_regname` and `--hcp_mmorf_regnameorig` belong to this command, and `hcp_regname` is not read.

The full list of each command's parameters along with example calls can be found at [`hcp_pre_mmorf`](../../api/gmri/hcp_pre_mmorf.rst), [`hcp_mmorf`](../../api/gmri/hcp_mmorf.rst) and [`hcp_post_mmorf`](../../api/gmri/hcp_post_mmorf.rst).

## Running on a GPU

MMORF runs on an NVIDIA GPU when it can find one, and otherwise falls back to its much slower CPU version without saying so. Look for `[GPU]` or `[CPU]` at the top of the comlog of `hcp_mmorf`, which also warns when it finds no `nvidia-smi`. When running in a container, give it access to the GPU with the `--cuda` flag of [`qunex_container`](UsageDocs-Running-Containerized-QuNex-with-qunex_container), or the older `--nv`. QuNex does not assign GPUs to sessions, so run one session per GPU.

The registration settings are fixed in the HCP script, so neither the version used nor the GPU memory it takes can be changed from QuNex.

## Limits

* A T2w image is required.
* Only human data is supported.
* There is no longitudinal path.
* Diffusion data has to be in `T1w/Diffusion`, so `hcp_dwi_name` has to be left at its default.
* Sessions without `MSMAll` are not supported by default.

Besides `MMORFNonLinear`, `hcp_pre_mmorf` writes the tensor fit into `T1w/Diffusion` as `data_tensor.nii.gz` and other `data_*` images, leaving the diffusion data as it is, and `hcp_post_mmorf` writes into a new `MNINonLinear/fsaverage_LR79k` folder.

With `--overwrite=yes`, `hcp_pre_mmorf` removes the whole `MMORFNonLinear` folder, and `hcp_mmorf` its `mov_to_ref_mm_*` files, so the later steps have to be run again. Without `--overwrite=yes`, `hcp_post_mmorf` stops if its last output is older than the warp, rather than reporting itself as finished. Rerunning FreeSurfer, PostFreeSurfer or `hcp_diffusion` does not flag MMORF results as out of date, so rerun the chain with `--overwrite=yes` from `hcp_pre_mmorf` afterwards.
