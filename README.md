# Longitudinal MS lesion segmentation: Difference Weighting + loss changes 

VIPP project, AUB · Kassem Haidar

This repository holds one Google Colab notebook that:

1. **Rebuilds** the Difference Weighting (DW) model of Rokuss et al. (2024), *Longitudinal Segmentation of MS Lesions via Temporal Difference Weighting*, for finding new multiple sclerosis lesions between two FLAIR MRI scans. The network code is the authors' own ([MIC-DKFZ/Longitudinal-Difference-Weighting](https://github.com/MIC-DKFZ/Longitudinal-Difference-Weighting)), used unchanged.
2. **Adds three optional loss changes** aimed at using the model as a tool that points out lesions for clinicians, where a missed lesion is worse than a false alarm and exact outlines matter less:
   - **Lesion hit penalty:** penalises any true lesion whose most confident 30% of voxels are not marked.
   - **Max-pooled labels for deep supervision:** small lesions no longer vanish from the half-resolution labels.
   - **One-voxel don't-care band:** background voxels touching a lesion are left out of the loss.

   Each has its own on/off switch; with all three off the loss is exactly the paper's.

## The notebook

`KassemH_VIPP_MS_DifferenceWeighting.ipynb`

- **Part A: training (A1–A20).** Data checks, patient-level split, preprocessing (cached on Drive), training with early stopping, validation metrics and example slices. Every run is saved to its own new folder; nothing on Drive is ever overwritten.
- **Part B: inference (B1–B10).** Loads a saved run, predicts the held-back test scans (or validation scans), scores them with the same metrics as training (Dice, lesion F1, HD95, lesion sensitivity, found / missed / false-alarm lesions), saves slice images and compares decision thresholds.

Open it in Colab with a GPU runtime, set the data folder (A3), `OUTPUT_ROOT` and `SPLIT_FILE` (A2), and run Part A top to bottom. Part B can run in the same session or later in a fresh one.

## Data and patient privacy

No scans, labels, patient IDs or trained weights are in this repository. The train / validation / test split, which names patients, is read from a `split.json` file kept on Google Drive (see A2); `.gitignore` keeps any local copy out of the repository.

`split.json` format:

```json
{"train": ["ID", "..."], "validation": ["..."], "test": ["..."], "skip": ["..."]}
```

## Results (46 held-back test scans, 232 lesions)

| Model | Lesion sensitivity | Mean sensitivity per scan | False alarms per scan | Dice | Lesion F1 |
| --- | --- | --- | --- | --- | --- |
| Plain model, threshold 0.5 | 0.522 | 0.669 | 2.17 | 0.49 | 0.54 |
| Plain model, threshold 0.1 | 0.534 | 0.671 | 2.52 | 0.48 | 0.52 |
| Lesion hit penalty (weight 0.0145) | 0.530 | 0.680 | 3.67 | 0.44 | 0.46 |
| Max-pooled labels | 0.513 | 0.650 | 1.76 | 0.47 | 0.53 |
| Don't-care band | 0.470 | 0.617 | 1.24 | 0.46 | 0.59 |

One training run per model on a single split; differences of one or two lesions are within noise.

## Requirements

Google Colab with a GPU. The notebook installs `dynamic-network-architectures` (>=0.3.1, <0.4) and `nibabel`; PyTorch, NumPy, SciPy and Matplotlib come with Colab.

## References

- Rokuss, M., et al. (2024). Longitudinal Segmentation of MS Lesions via Temporal Difference Weighting.
- Isensee, F., et al. (2021). nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation. *Nature Methods* 18, 203–211.
