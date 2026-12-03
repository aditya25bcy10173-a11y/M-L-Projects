# Medical Insurance Charges — EDA & Linear Regression

A notebook-based machine-learning exercise that explores an insurance dataset, performs exploratory analysis and feature preparation, and fits a Linear Regression baseline to estimate insurance charges.

## Workflow

```mermaid
flowchart TD
    A[Load insurance.csv] --> B[EDA and data quality checks]
    B --> C[Remove duplicate records]
    C --> D[Feature engineering and categorical encoding]
    D --> E[Chi-square feature analysis]
    E --> F[Train/test split]
    F --> G[Linear Regression]
    G --> H[R² and adjusted R²]
```

## Run locally

```bash
git clone https://github.com/aditya25bcy10173-a11y/M-L-Projects.git
cd "M-L-Projects/M-L-practice-project-1"
python -m venv .venv
```

Activate the environment, then install:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
jupyter notebook "Proj1 (1).ipynb"
```

## Dataset

The notebook expects `insurance.csv` in the working directory. Add the dataset source and license details before redistributing it.

## Evaluation notes

The notebook reports R² and adjusted R² for a Linear Regression baseline. Re-run the notebook from a clean kernel and verify all preprocessing is performed using training data only before treating the metrics as generalization estimates.

## License

No project-specific license file was identified.