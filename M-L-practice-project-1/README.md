# Medical Insurance Charges — EDA & Linear Regression

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Medical+Insurance+Charges+Analysis&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Medical Insurance Charges Analysis banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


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