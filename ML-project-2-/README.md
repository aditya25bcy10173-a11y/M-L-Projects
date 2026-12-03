# Used Car Price Analysis — Ford Dataset

A Jupyter notebook exploring used-car prices with pandas, Seaborn, and scikit-learn. The analysis examines vehicle attributes such as model, year, mileage, tax, fuel type, transmission, MPG, and engine size, then prepares features for Linear Regression.

## Workflow

```mermaid
flowchart TD
    A[Load ford.csv] --> B[Inspect schema and missing values]
    B --> C[Explore price distributions and feature relationships]
    C --> D[Encode categorical features]
    D --> E[Scale numeric features]
    E --> F[Train/test split]
    F --> G[Linear Regression]
    G --> H[R² and adjusted R²]
```

## Run locally

```bash
git clone https://github.com/aditya25bcy10173-a11y/M-L-Projects.git
cd "M-L-Projects/ML-project-2-"
python -m venv .venv
```

Activate the environment, then install:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook "mlp 2.ipynb"
```

## Dataset

The notebook expects `ford.csv` in the working directory. Verify the dataset source and usage terms before redistribution.

## Evaluation notes

The notebook explores one-hot and label-encoded feature representations and evaluates Linear Regression using R² and adjusted R². For reproducible evaluation, fit encoders and scalers on training data only, then transform the test set with those fitted objects.

## License

No project-specific license file was identified.