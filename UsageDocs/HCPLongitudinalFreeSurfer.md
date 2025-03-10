# HCP Longitudinal FreeSurfer

For all HCP pipeline steps please refer to [Running the HCP pipeline](../UsageDocs/RunningPreprocessHCP). For an overview on how to prepare data and run the HCP preprocessing steps, see [Overview of steps for running the HCP pipeline](../UsageDocs/HCPPreprocessing).

HCP Longitudinal FreeSurfer pipeline is implemented into QuNex via the [`hcp_long_freesurfer`](../../api/gmri/hcp_long_freesurfer.rst) and the [`hcp_long_post_freesurfer`](../../api/gmri/hcp_long_post_freesurfer.rst) commands. The command expects the first three HCP preprocessing steps ([`hcp_pre_freesurfer`](../../api/gmri/hcp_pre_freesurfer.rst), [`hcp_freesurfer`](../../api/gmri/hcp_freesurfer.rst) and [`hcp_post_freesurfer`](../../api/gmri/hcp_post_freesurfer.rst)) to have been run and finished successfully.
