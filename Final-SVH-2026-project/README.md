<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=210&section=header&text=Temple%20Intelligence%20Suite&fontSize=38&fontColor=FFFFFF&fontAlignY=38" width="100%" alt="Temple Intelligence Suite">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=Portfolio%20stars&color=F59E0B">
</p>

# Temple Income Classification & Crowd Forecasting

This repository contains two related ML workstreams: temple income-category classification from temple metadata, and a multi-output neural network for estimating crowd footfall alongside temperature and rainfall. It includes notebooks, training scripts, saved model/preprocessing artifacts, and metric visualizations.

## Project modules

### 1. Temple income classification
- Reads the consolidated Tamil Nadu temple spreadsheet.
- Cleans categorical fields and derives a three-digit pincode prefix.
- Combines one-hot encoded categorical features with TF-IDF temple-name features.
- Compares LightGBM, XGBoost, and CatBoost classifiers; separate scripts train additional models.
- Saves fitted model/preprocessing artifacts and diagnostic plots.

### 2. Crowd and weather forecasting
- Uses temple, calendar, weekend/holiday, and festival-related inputs.
- Trains a PyTorch multi-task network with shared dense layers and separate output heads for footfall, temperature, and rainfall.
- Includes baseline and optimized training scripts plus saved weights and preprocessors.

## Architecture

```mermaid
flowchart TD
  A[Temple metadata spreadsheet] --> B[Cleaning and feature engineering]
  B --> C[One-hot + TF-IDF preprocessing]
  C --> D[Boosted classifier comparison]
  D --> E[Saved income model and diagnostics]
  F[Historical crowd CSV] --> G[Calendar / categorical preprocessing]
  G --> H[PyTorch shared representation]
  H --> I[Footfall head]
  H --> J[Temperature head]
  H --> K[Rainfall head]
  I --> L[Saved model, metrics and plots]
  J --> L
  K --> L
```

## Repository structure

```text
Final-SVH-2026-project/
├── app.py                         # Dashboard entry point
├── data/
│   ├── historical_crowd_data.csv
│   └── tn_temples_consolidated.xlsx
├── temple_income/                 # Classification training and inspection scripts
├── crowd_forecast/                # Multi-task neural-network training scripts
├── notebooks/                     # Experiment and training notebooks
├── models/                         # Serialized model and preprocessing artifacts
└── metrics/                        # Evaluation text files and plots
```

## Setup

**Prerequisites:** Python 3.10+ recommended. Create and activate a virtual environment:

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate
```

This repository currently does not include a `requirements.txt` or `pyproject.toml`. Install the libraries used by the notebooks and training scripts directly:

```bash
pip install pandas numpy openpyxl scikit-learn torch joblib matplotlib seaborn lightgbm xgboost catboost streamlit
```

Open a notebook:

```bash
jupyter notebook
```

Run a training script from the repository root after placing the corresponding dataset at the expected path:

```bash
python temple_income/train_boosted.py
python crowd_forecast/train_dl_optimized.py
```

> **Path note:** Some training scripts currently contain machine-specific absolute Windows paths for their input and output directories. Update those paths to local relative paths before running them on another machine. The README does not silently change the scripts.

## Data and evaluation

- The project expects `tn_temples_consolidated.xlsx` and `historical_crowd_data.csv` under `data/` for a portable root-based workflow; verify each script's configured path before execution.
- Evaluation artifacts are available under `metrics/`. Re-run experiments from a clean environment before quoting results.
- The baseline crowd script fits preprocessing and target scalers before its train/test split; this can leak test-set information. Prefer splitting first and fitting every transformer on training data only.
- The crowd training baseline uses a random split. For forecasting use cases, a chronological holdout is generally more representative.

## Responsible use

Crowd estimates and income categories are model outputs, not authoritative operational or financial decisions. Validate on current, representative data before deployment.

## License

No project-specific license file was identified.
