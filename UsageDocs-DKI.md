# Diffusion kurtosis imaging (DKI)

````{admonition} Prerequisites
* [HCP PreFreeSurfer](UsageDocs-HCPPreFreeSurfer)
* DWI data with two or more shells (non-zero b-values)
````

The diffusion tensor model takes the diffusion of water as Gaussian. In tissue it is not, as membranes and other structures hinder it. Diffusion kurtosis imaging (DKI) extends the model with the kurtosis, which measures how far the diffusion is from Gaussian, and which is sensitive to the complexity of the tissue.

The kurtosis is estimated from the signal at high b-values. That signal is weak, so noise and imaging artefacts affect the kurtosis more than the measures of the tensor model. The pipeline therefore treats them before and after the HCP Diffusion pipeline:

| Step | Command | What it does | Tool |
|---|---|---|---|
| 1 | [`dwi_pre_dki`](../../api/gmri/dwi_pre_dki.rst) | denoising and removal of Gibbs ringing | MRtrix3 |
| 2 | [`hcp_diffusion`](../../api/gmri/hcp_diffusion.rst) with `--hcp_dwi_denoised` | correction of distortions, eddy currents and motion, registration to the T1w image | HCP Pipelines |
| 3 | [`dwi_dki`](../../api/gmri/dwi_dki.rst) | Rician noise correction and the fit of the model | FSL, DIPY |

## The whole analysis

Run these commands. Relative paths are taken from the study folder. Add `--test` to any of them to see what it would do.

```bash
# 1. denoise the images and remove Gibbs ringing
qunex dwi_pre_dki \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt"

# 2. run the HCP Diffusion pipeline on the denoised images
qunex hcp_diffusion \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --hcp_dwi_denoised

# 3. correct the Rician noise and fit the model
qunex dwi_dki \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt"
```

The other options of `hcp_diffusion` are the ones you would use without denoising, see [HCP Diffusion pipeline](UsageDocs-HCPDiffusion).

## Denoising and Gibbs ringing

`dwi_pre_dki` denoises every unprocessed DWI image with `dwidenoise` and then removes Gibbs ringing from it with `mrdegibbs`. Both have to come before any other processing, so the command runs before `hcp_diffusion`. The unprocessed images stay as they are. The new ones are written next to them, into `unprocessed/Diffusion_denoised`, under the same names. The noise level of each image is there as well (`<image>_noise.nii.gz`), as step 3 needs it.

**Partial Fourier data.** `mrdegibbs` is made for images with full k-space coverage. MRtrix3 warns that with partial Fourier acquisition, which is common in diffusion imaging, the results may be suboptimal or biased. Inspect the images, and set `--dwi_degibbs="no"` to only denoise them.

**Threads.** Set the number of threads with `--omp_threads`.

````{admonition} The licence of dwidenoise
:class: warning

`dwidenoise` may only be used for non-commercial research. Its terms, and the papers to cite, are printed by `dwidenoise -help`.
````

## DKI beside other diffusion analyses

`hcp_diffusion` uses the unprocessed images unless `--hcp_dwi_denoised` is set, also when there are denoised ones. To run DKI beside analyses of the data that is not denoised, such as `dwi_dtifit` and `dwi_bedpostx_gpu`, run `hcp_diffusion` twice and name the second run with `--hcp_dwi_name`:

| | Default branch | DKI branch |
|---|---|---|
| Before | | `dwi_pre_dki` |
| Preprocessing | `hcp_diffusion` | `hcp_diffusion --hcp_dwi_denoised --hcp_dwi_name="Diffusion_dki"` |
| Models | `dwi_dtifit`, `dwi_bedpostx_gpu`, ... | `dwi_dki --hcp_dwi_name="Diffusion_dki"` |
| Results | `T1w/Diffusion`, `T1w/Diffusion.bedpostX` | `T1w/Diffusion_dki`, `T1w/Diffusion_dki.DKI` |

In a [recipe](UsageDocs-RunningQuNexRecipes):

```yaml
recipes:
    dwi:
        commands:
            - hcp_diffusion
            - dwi_dtifit
            - dwi_bedpostx_gpu
    dki:
        commands:
            - dwi_pre_dki
            - hcp_diffusion:
                hcp_dwi_denoised: "yes"
                hcp_dwi_name    : "Diffusion_dki"
            - dwi_dki:
                hcp_dwi_name    : "Diffusion_dki"
```

The branches have folders of their own, so neither overwrites the results of the other, and they can be run as separate jobs. The one file they share is the T1w image in the resolution of the diffusion data (`T1w/T1w_acpc_dc_restore_<resolution>.nii.gz`). Both `hcp_diffusion` runs write it, with the same content, in their last stage. Do not start them for the same session so that they reach that stage together. If one fails there, run it again.

To replace the results of an earlier run instead of keeping both, run `hcp_diffusion` with `--hcp_dwi_denoised` and `--overwrite=yes`, without a name.

## Rician noise correction

In magnitude images noise is never negative, so it does not average out. It adds a floor to the signal, which matters most where the signal is weak, at high b-values. Denoising lowers the variance of the signal but leaves the floor.

`dwi_dki` corrects the signal S to √|S² − σ²|, where σ is the noise level of the original images. It makes σ from the noise maps of `dwi_pre_dki`: it scales them the way `hcp_diffusion` scales the images, averages them, and brings them to the space of the data.

The correction is on by default, and the command stops when there are no noise maps. You can then:

* run `dwi_pre_dki` and `hcp_diffusion` with `--hcp_dwi_denoised`,
* name a noise map of your own with `--dki_noise`, on the grid of the data and in its units,
* turn the correction off with `--dki_rician="no"`.

Turn it off for data whose noise floor was already removed, such as data that was denoised with its phase images.

The correction reduces the bias, but does not remove it where the signal is as low as the noise. In a simulation with b-values of 1500 and 3000 s/mm² and a signal to noise ratio of 18, the mean kurtosis was 0.60 without noise, 0.83 after denoising, and 0.78 after the correction.

## Choosing the data

As with the other DWI commands, the diffusion folder is set with `--diffusion_folder`, and the files in it with `--diffdata`, `--mask`, `--bvals` and `--bvecs`. The DKI model holds up to b-values of around 2500 to 3000 s/mm². For data with higher ones, prepare files without them and fit those:

```bash
qunex dwi_dki \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --diffdata="data_2shells.nii.gz" \
    --bvals="bvals_2shells" \
    --bvecs="bvecs_2shells" \
    --dki_name="DKI_2shells"
```

`--dki_name` keeps the results of several data files or settings apart. They are written to `<diffusion_folder>.<dki_name>`.

## Results

By default the results are in the `T1w/Diffusion.DKI` folder of the session's hcp folder:

| File | Content |
|---|---|
| `mk`, `ak`, `rk` | mean, axial and radial kurtosis |
| `fa`, `md`, `ad`, `rd` | fractional anisotropy and mean, axial and radial diffusivity |
| `ga`, `mode`, `rgb` | geodesic anisotropy, tensor mode and the colour FA |
| `evecs`, `evals` | eigenvectors and eigenvalues of the diffusion tensor |
| `dti_tensors`, `dki_tensors` | the diffusion and the kurtosis tensor |
| `peaks.pam5` | the peaks, in the format of DIPY |
| `data_rician` | the corrected data that the model was fitted to |
| `noise`, `noise_native` | the noise level in the space of the data and of the unprocessed images |

Check the kurtosis maps before using them. In healthy white matter of adults the mean kurtosis is about 1. Kurtosis estimates that are too low to be plausible show as dark voxels in white matter, and come from noise, Gibbs ringing or misaligned volumes.

## Limits

* The noise maps are not corrected for head motion, eddy currents and susceptibility distortions. The noise level changes slowly over the brain, so this matters little in most places.
* Every image is denoised on its own. The noise level is less reliable for images with few volumes, and an image with a single volume is not denoised.
