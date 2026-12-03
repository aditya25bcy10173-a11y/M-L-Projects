# Hyperparameter Search — Iris Classification

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Hyperparameter+Search+%E2%80%94+Iris+Classification&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Hyperparameter Search — Iris Classification banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


A Jupyter notebook exploring model selection and hyperparameter tuning on the Iris dataset. The notebook compares classifiers and uses grid-search and randomized-search workflows for an SVM model.

## Workflow

```mermaid
flowchart TD
    A[Load Iris dataset from Seaborn] --> B[Train/test split]
    B --> C[Fit baseline classifiers]
    C --> D[Evaluate baseline scores]
    D --> E[Define SVM parameter grid]
    E --> F[GridSearchCV with cross-validation]
    F --> G[Inspect cv_results_]
    E --> H[RandomizedSearchCV]
    H --> I[Compare candidate configurations]
```

## Tools

- pandas and NumPy for tabular data
- Matplotlib and Seaborn for exploration
- scikit-learn for train/test splitting, classifiers, and hyperparameter search

## Run locally

```bash
git clone https://github.com/aditya25bcy10173-a11y/M-L-Projects.git
cd "M-L-Projects/Grish-search-"
python -m venv .venv
```

Activate the environment, then run:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook "grid search.ipynb"
```

## Learning goals

- Understand why a baseline score is useful before tuning.
- Explore the effect of SVM parameters such as `C` and `kernel`.
- Compare exhaustive grid search with randomized search.
- Inspect cross-validation results rather than selecting a model from a single test score.

## Reproducibility

The notebook uses Seaborn's built-in Iris dataset, so no separate CSV is required for that dataset-loading step. Keep the test set separate from hyperparameter selection to avoid optimistic evaluation.

## License

No project-specific license file was identified.