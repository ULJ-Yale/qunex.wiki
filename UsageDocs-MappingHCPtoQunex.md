# Mapping HCP pipeline results to QuNex file hierarchy organization

````{admonition} Prerequisites
* [Running the HCP pipeline](UsageDocs-RunningPreprocessHCP)
````

For an overview on how to prepare data and run the HCP preprocessing steps, see [Overview of steps for running the HCP pipeline](UsageDocs-HCPPreprocessing).

Once images are preprocessed using HCP pipelines, the results need to be mapped from the HCP folder of each session to its [`images` folder](Overview-FilesFoldersOrganization), which is where the QuNex analysis commands read them from. This is done with the [`map_hcp_data`](../../api/gmri/map_hcp_data.rst) command:

```bash
qunex map_hcp_data \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt"
```

Files are hard linked where possible, so mapping them takes no additional space, and copied otherwise. Files that are already there are kept, unless `--overwrite=yes` is given.

## What gets mapped

What to map is described in a configuration file, as a number of named mappings. QuNex ships with these:

| Mapping | Mapped by default | What it maps | To |
|---|---|---|---|
| `structural` | yes | the high resolution T1w image | `structural` |
| `segmentation` | yes | the FreeSurfer aparc+aseg segmentation, in high resolution and resampled to the resolution of the BOLD images | `segmentation/freesurfer/mri` |
| `surface` | yes | the 32k surface files, with an updated `.spec` file | `segmentation/hcp/fsaverage_LR32k` |
| `functional` | yes | the volume and grayordinate (CIFTI) BOLD images, and their movement parameters in the QuNex format | `functional` |
| `diffusion` | no | the diffusion data, b-values, directions and brain mask from [HCP Diffusion](UsageDocs-HCPDiffusion) | `diffusion` |
| `mmorf_xfms` | no | the warps from the T1w (acpc_dc) to the [MMORF](UsageDocs-HCPMMORF) space and back | `mmorf/xfms` |
| `mmorf_structural` | no | the T1w and T2w images in MMORF space | `mmorf/structural` |
| `mmorf_diffusion` | no | the tensor images in MMORF space | `mmorf/diffusion` |
| `mmorf_surface` | no | the 32k surface files in MMORF space | `mmorf/segmentation/hcp/fsaverage_LR32k` |

Use `--mappings` to choose the ones you want. The default ones are then mapped only if you name them too:

```bash
# only the diffusion data and the MMORF warps
qunex map_hcp_data \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --mappings="diffusion,mmorf_xfms"

# everything the sessions have
qunex map_hcp_data \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --mappings="all"
```

A session that misses a file of a default mapping, or of one you name, is reported as failed. With `--mappings=all`, a mapping that a session has no data for is skipped.

The parameters that set the names and the variants of the files, such as `--hcp_nifti_tail` and `--hcp_bold_variant`, and the exact files of each mapping, are described in the online reference of [`map_hcp_data`](../../api/gmri/map_hcp_data.rst). The parameters can be set in the command line or in the `batch.txt` file.

## Adding your own mappings

To map something else, describe it in a YAML file and name the file with `--mapping_config`. Your mappings are added to the ones above, so the file holds only what is new. A mapping with the name of a shipped one replaces it.

For example, this file adds two mappings:

```yaml
mappings:

  # the warps to MNI space, once per session
  mni_xfms:
    files:
      - source: MNINonLinear/xfms/acpc_dc2standard.nii.gz
        target: mni/xfms/acpc_dc2standard.nii.gz
      - source: MNINonLinear/xfms/standard2acpc_dc.nii.gz
        target: mni/xfms/standard2acpc_dc.nii.gz

  # the single-band reference, once per BOLD
  sbref:
    default: true
    per: bold
    files:
      - source: MNINonLinear/Results/{hcp_bold}/{hcp_bold}_SBRef.nii.gz
        target: functional/{bold}_SBRef.nii.gz
        required: false
```

```bash
qunex map_hcp_data \
    --studyfolder="/data/my_study" \
    --batchfile="processing/batch.txt" \
    --mapping_config="processing/my_mappings.yaml" \
    --mappings="mni_xfms,sbref"
```

A `source` is relative to the HCP folder of the session, `<sessionsfolder>/<session id>/hcp/<session id><hcp_suffix>`, and a `target` to its images folder, `<sessionsfolder>/<session id>/images<img_suffix>`.

A mapping can have these keys:

| Key | Meaning |
|---|---|
| `files` | the list of files to map, required |
| `default` | `true` to map it also when `--mappings` is not given |
| `per` | `bold` to map the files once for each BOLD image that `--bolds` selects |

And each of the files these:

| Key | Meaning |
|---|---|
| `source` | the file to map, required. It can have wildcards (`*`, `?`, `[abc]`), and it can be a list of files, in which case the first one that exists is mapped |
| `target` | where to map it, required. A target that ends with `/` is a folder, and the file keeps its name. It has to be one when the source has wildcards |
| `required` | `false` if a session can be without the file |
| `strip_prefix` | `true` to remove the part of the file name up to the first dot, which in HCP surface files is the session id. It is removed from the names listed in a `.spec` file as well |
| `action` | what to do with the file: `link` (default), `resample_to_bold`, which resamples a segmentation to the resolution of the BOLD images, or `movement`, which converts HCP movement regressors to the QuNex format |
| `reference` | for `resample_to_bold` only, and required there: the image that sets the space and the extent of the resampled one |

Sources and targets can include `{session}`, the parameters of the command that name the files (`{hcp_suffix}`, `{hcp_bold_variant}`, `{bold_variant}`, `{hcp_nifti_tail}`, `{qx_nifti_tail}`, `{hcp_cifti_tail}`, `{qx_cifti_tail}`), `{hcp_movement_tail}`, which is `hcp_nifti_tail` without `_Atlas`, and in a `per: bold` mapping also `{hcp_bold}` and `{bold}`, which are the names of the BOLD image in the HCP and in the images folder.

The whole file is checked before anything is mapped, and all the problems that are found are reported together. To see what would be mapped, add `--test`. For a longer example see the [configuration that ships with QuNex](https://github.com/ULJ-Yale/qunex/blob/master/python/qx_utilities/templates/map_hcp_data.yaml).
