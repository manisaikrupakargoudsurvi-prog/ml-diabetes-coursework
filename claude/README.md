# MLNN: Diabetes Workbook Classification

## Reproducing the report

Use Python 3.12.16 in a fresh environment. From this folder, run `python -m pip install -r requirements.txt` before running the analysis. This installs the library versions used to reproduce the report, including XGBoost 3.1.2.

Group-aware modelling of the `MLNN_assignment_data_2026A.xlsx` diabetes workbook:
recover a deliberately messy Excel export, tag identical records, and fit
Random Forest and XGBoost under two group-disjoint splits.

## Layout
```
project/
├── data/
│   └── MLNN_assignment_data_2026A.xlsx   # read as ../data/ from this folder
└── notebooks/                            # ← this folder
    ├── README.md
    ├── requirements.txt
    ├── ml_assignment.ipynb               # cleaning + EDA + modelling
    ├── charts/                           # all figures (300 dpi, quiet-blue)
    └── results_summary.json              # 8 outer-test rows, 11 metrics each
```
The notebook reads `../data/MLNN_assignment_data_2026A.xlsx` and writes everything
beside itself (`charts/`, `results_summary.json`).

## Run
```bash
# from this folder
pip install -r requirements.txt
jupyter notebook ml_assignment.ipynb      # run top to bottom
```

## Pipeline
1. **Shape fix**: drop the blank row and the embedded header row (776 records).
2. **Recovery**: one `clean_cell()` per cell: quoted numbers, unit tags
   (`mg/dL`, `mmHg`, `kg/m2`, `mu U/ml`), decimal commas, the word `zero`, and
   outcome words/digits are recovered; `?`, `N/A`, `missing`, `null`, `None`,
   `-999` become `NaN`. Asserts **722 recovered / 157 missing**.
3. **Grouping**: identical records share a `group_id` (**768 groups**, 8 pairs);
   all 776 records are kept.
4. **Modelling**: in-pipeline `DomainMask` (zeros to NaN in five clinical fields,
   Age 18 to 100) followed by `KNNImputer(k=9, distance)`, `RobustScaler`, and estimator, so all
   fitting is train-only. Two group splits (**71/29**, **61/39**, seed **479**);
   no group is shared across the outer test, the inner holdout, or the five
   `StratifiedGroupKFold` folds. RF and XGBoost run at defaults and with a 25-draw
   `RandomizedSearchCV` (single-threaded; XGBoost `nthread=1`, log-loss).

## Outputs
- `charts/fig1-fig4_*.png`: class balance, KDE panels, lower-triangle Spearman,
  positive-rate bars.
- `charts/curves_*.png`: RF (by trees) and XGB (by boosting rounds, with the
  dotted log-loss line) on the inner holdout.
- `charts/confusion_*`, `charts/importance_*`: per split and model.
- `results_summary.json`: ROC-AUC, PR-AUC, balanced accuracy, accuracy,
  precision, recall, specificity, F1, MCC, log loss, and the confusion matrix for
  all eight outer-test fits.

## Reproducibility
Seed `479` throughout. Fits are single-threaded (`n_jobs=1`) for determinism.