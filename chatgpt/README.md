# Diabetes assignment notebook

## Reproducing the report

Use Python 3.12.16 in a fresh environment. From this folder, run `python -m pip install -r requirements.txt` before running the analysis. This installs the library versions used to reproduce the report, including XGBoost 3.1.2.

1. From this folder, install dependencies: `python -m pip install -r requirements.txt`.
2. Launch Jupyter in this folder and open `ml_assignment.ipynb`.
3. Keep the workbook at `../data/MLNN_assignment_data_2026A.xlsx`. Figures are saved to `charts/` at 300 DPI, and model results to `results_summary.json` in this folder.

Run all cells in order. Group-aware searches and tree/round score curves can take several minutes. Exact duplicates are retained.