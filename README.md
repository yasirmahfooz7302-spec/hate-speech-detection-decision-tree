# Head Detection Model (Pure Python)

A lightweight **Head Detection** model built in **pure Python** (standard library only—no `pip` or `scikit-learn` needed), designed to run in **Pydroid 3**.

## Features
- **Zero Dependencies:** Uses only built-in Python modules (`csv`, `json`, `re`, `threading`, `pathlib`).
- **Custom Decision Tree:** Built from scratch using Gini impurity.
- **CSV Data Loading:** Ingests custom datasets via `load_csv_dataset()`.
- **Background & Interactive Mode:** Runs continuously in Pydroid 3 with adjustable sensitivity and alert logging.

## Files
- `head_detector.py` — Main model and interactive runner
- `dataset.csv` — Input CSV data
- `requirements.txt` — Standard library note (no `pip` installs)
- `README.md` — Project overview

## Quick Start (Pydroid 3)
1. Save all files in the same folder.
2. Set your CSV path in `load_csv_dataset("dataset.csv")`.
3. Open `head_detector.py` in **Pydroid 3** and tap **Run**.
