# Titanic Survival Prediction — Model Comparison

A Jupyter notebook exploring survival classification on Seaborn's Titanic dataset. The notebook performs data cleaning, handles missing values, encodes categorical features, scales inputs for KNN, and compares K-nearest neighbors with Gaussian Naive Bayes.

## Workflow

```mermaid
flowchart TD
    A[Load Titanic dataset] --> B[Inspect columns and missing values]
    B --> C[Drop unused / redundant columns]
    C --> D[Impute age and handle missing embarkation]
    D --> E[Encode categorical variables]
    E --> F[Prepare train/test features]
    F --> G[Scale features for KNN]
    G --> H[KNN classifier]
    F --> I[Gaussian Naive Bayes]
    H --> J[Accuracy and classification report]
    I --> J
```

## Run locally

```bash
git clone https://github.com/aditya25bcy10173-a11y/M-L-Projects.git
cd "M-L-Projects/Titanic-ml--3-project"
python -m venv .venv
```

Activate the environment, then install:

```bash
pip install numpy pandas seaborn matplotlib scikit-learn jupyter
jupyter notebook "ml 3.ipynb"
```

## Notes

- The notebook uses `sns.load_dataset("titanic")`, which may download the dataset on first use.
- The notebook compares multiple models; inspect the reported metrics and preprocessing choices before drawing conclusions.
- Keep preprocessing fit only on training data when evaluating models to avoid leakage.

## License

No project-specific license file was identified.