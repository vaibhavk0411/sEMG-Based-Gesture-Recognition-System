# DIL Lab — Gesture & Elbow Data Analysis

This repository contains data, notebooks, and code for EMG/IMU-based gesture and elbow-angle analysis collected and processed by the DIL Lab.

## Project Structure

- Elbow/
  - Elbow - Data/: Raw and processed elbow datasets and CSV exports.
  - Elbow Code/: Notebooks and scripts for elbow angle analysis (e.g., `Elbow Angle.ipynb`).
- Hand/
  - Hand Gesture - Code/: Notebooks and model outputs for hand gesture classification (XGBoost, reports, feature importances).
  - Hand gesture -Data/: Raw and cleaned sEMG recordings and processed feature CSVs under `DATA/`.
- Integration/
  - Integration.ipynb: Notebook for combining or comparing datasets and models.

## Key Files

- [Elbow/Elbow - Data/Elbow_combined_raw.csv](Elbow/Elbow%20-%20Data/Elbow_combined_raw.csv): combined raw elbow recordings.
- [Hand/Hand gesture -Data/DATA/semg_features.csv](Hand/Hand%20gesture%20-%20Data/DATA/semg_features.csv): extracted sEMG features for gestures.
- [Integration/Integration.ipynb](Integration/Integration.ipynb): integration and comparison notebook.

## Purpose

- Explore and analyze elbow-angle data and hand-gesture sEMG signals.
- Extract features, train classifiers (e.g., XGBoost), and produce evaluation reports and confusion matrices.

## Getting Started

1. Install Python 3.8+ and create a virtual environment:

```bash
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

2. Install common dependencies:

```bash
pip install jupyterlab numpy pandas scikit-learn matplotlib seaborn xgboost
```

3. Launch Jupyter and open the notebooks:

```bash
jupyter lab
```

4. Open and run notebooks in the folders `Elbow/Elbow Code/`, `Hand/Hand Gesture - Code/`, and `Integration/`.

## Notes

- Many raw exports include both `.txt` and `_Export_clean.csv` variants. Use the cleaned CSVs (ending in `_clean.csv` or `_filtered.csv`) for reproducible analysis unless reprocessing is required.
- Model outputs and reports are stored alongside code (e.g., `classification_report_XGBoost.txt`, feature importance CSVs).

## Contributing

- If you add new data, place raw files in the appropriate `... - Data/` folder and add processed CSVs under `DATA/`.
- Update this README with any new dependencies or instructions.

## Contact

For questions about the data or analysis, contact the project owner or DIL Lab maintainers.
