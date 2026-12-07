# MGDSA-U-Net

Code for the paper:

> L. S. Ashour, S. T. A. Albasrawi, A. A. Mohammed, D. G. Honi and L. Szathmary,
> "MGDSA-U-Net: Merge-Guided Dual-Stream Attention with Multi-Scale Feature Fusion for Liver Tumor
> Segmentation in CT Images" (under review).

The study evaluates MGDSA-U-Net on the LiTS 2017 training set (131 CT volumes) with a split by
patient (80 training, 13 validation, 38 test patients). It measures how much a random slice-level
split inflates the tumor Dice, compares the original and a refined MGDSA-U-Net with U-Net,
Attention U-Net and UNet 3+, tests the Merge Block and the attention by ablation, and applies
the same liver-first post-processing to every model.

## Repository contents

| Folder | Contents |
|---|---|
| `notebooks/` | The notebooks that produced all results, tables and figures of the paper. |
| `initial_evaluation/` | The notebooks of the initial evaluation (random slice-level split). Notebook 01 uses them only to rebuild that split and to measure leakage. |
| `splits_configs_records/` | Patient split files with SHA-256 checksums, configuration files, the decision log and the run records (the same files as Additional file 2 of the paper, without the per-slice metrics). |

### Notebooks

| Notebook | What it does |
|---|---|
| `01_round1_leakage_test_and_patient_level_comparison.ipynb` | Rebuilds the random slice split and runs the leakage test; creates the split by patient; trains and evaluates the original MGDSA-U-Net, its three ablations, U-Net, Attention U-Net and UNet 3+; round-one statistics. |
| `02_round2_refined_model_and_postprocessing.ipynb` | Liver model and liver-first post-processing; the refined MGDSA-U-Net (R1, R2) and its two ablations; repeated runs with three seeds; all primary and secondary statistics; figures. Reads the round-one results without changing them. |
| `03_round2_figures.ipynb` | Redraws two round-two figures (failure gallery and training curves). No training and no evaluation. |

The notebooks are saved with their outputs, so the results of each run can be read without
running anything.

## Running the code

The notebooks were run in Google Colab (GPU: NVIDIA A100, L4 or T4) with Python 3.13,
TensorFlow 2.21 and Keras 3.13. The versions of every package are in `requirements.txt` and in
the environment records in `splits_configs_records/run_records/`.

1. Download the LiTS 2017 training data from the LiTS Challenge:
   https://competitions.codalab.org/competitions/17094
2. Put the data in a Google Drive folder and set `PROJECT_ROOT` in cell 0.2 of each notebook
   (or the environment variable `LAMIA_PROJECT_ROOT`). The expected sub-folders are listed in
   that cell.
3. Run notebook 01, then notebook 02, then notebook 03. Each step saves its result and is
   skipped when the result already exists, so after a disconnect you can reconnect and click
   *Run all* again.
4. `SMOKE_TEST = True` (cell 0.2) runs the whole pipeline on a small subset, to check the set-up
   before using GPU time.

The leakage test in notebook 01 also needs the trained weights of the initial evaluation.

## Data and weights

The CT data are not included; they are available from the LiTS Challenge. Trained weights are
not included and are available from the corresponding author on reasonable request.

## Citation

Please cite the paper if you use this code. The full reference will be added after publication.

## Contact

Dhafer G. Honi (corresponding author): dhafer.honi@inf.unideb.hu

## License

MIT License (see `LICENSE`).
