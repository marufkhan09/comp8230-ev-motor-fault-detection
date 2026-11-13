# EV Motor Fault Detection

Predictive-maintenance analysis of EV motor faults from vibration and acoustic recordings (COMP8230).

## Data

- 24 recordings in `data/`: six conditions (H, BF, BOW, BROKEN, MISAL, UNBAL) at four motor speeds (5, 10, 20 and 30 Hz).
- Each recording holds time, three vibration axes (x, y, z) and sound.
- Recordings are cut into windows of 10,000 samples, giving 384 labelled windows (64 per condition).

## Method

1. Extract features for each vibration axis: RMS, standard deviation, kurtosis, skewness, peak-to-peak, peak absolute value, dominant FFT frequency and amplitude, and spectral energy.
2. Compare an RBF-kernel SVM, a Random Forest and Extra Trees using 4-fold stratified group cross-validation, grouped by recording, so windows from one recording never appear in both training and test folds.
3. Inspect the final SVM's per-class results and the Random Forest's feature importances.

## Results

| Model | Mean accuracy | Mean macro F1 |
|---|---:|---:|
| RBF SVM | 0.409 | 0.348 |
| Random Forest | 0.336 | 0.308 |
| Extra Trees | 0.318 | 0.294 |

- With six balanced classes, chance accuracy is 0.167. All three models beat chance, but accuracy is modest and varies widely between folds (SVM accuracy SD 0.17).
- The SVM separates BF best (F1 0.71) and UNBAL worst (F1 0.26).
- The most important Random Forest features are z-axis spectral energy, z-axis standard deviation and y-axis kurtosis.
- With only 24 recordings, each fold holds out whole recordings, so these results are noisy.

## Files

- `report_analysis.ipynb`: feature extraction, model comparison and figures
- `figure3_grouped_model_comparison.png`, `figure5_svm_confusion_matrix.png`, `rms_vs_kurtosis_scatter.png`: figures used in the report

## Run it

Open `report_analysis.ipynb` from the repository root so that `data/` resolves. It needs pandas, numpy, scikit-learn, matplotlib and seaborn.
