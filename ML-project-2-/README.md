# Used Car Price Analysis — Ford Dataset

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Used+Car+Price+Analysis&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Used Car Price Analysis banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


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