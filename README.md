# Machine Learning & AI Project Portfolio

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Machine+Learning+%26+AI+Portfolio&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Machine Learning & AI Portfolio banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


A collection of machine-learning, deep-learning, data-analysis, and applied AI experiments. Each project is kept in its own directory so its notebooks, application code, models, and assets remain together.

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Machine%20Learning%20%7C%20Deep%20Learning-2563EB" alt="Focus">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Format-Notebooks%20%7C%20Apps-6B7280" alt="Formats">
</p>

## Portfolio map

```mermaid
flowchart TD
    A[ML & AI Portfolio] --> B[Classical ML]
    A --> C[Deep Learning]
    A --> D[Applied AI Systems]
    A --> E[Analytics & Dashboards]
    B --> B1[Heart Prediction]
    B --> B2[Titanic ML]
    B --> B3[Grid Search]
    C --> C1[ANN / Iris]
    C --> C2[Deep Learning Basics]
    D --> D1[EarlyDetect prototype]
    D --> D2[DarshanSetu]
    D --> D3[Your Guard]
    D --> D4[Posture Pal]
    E --> E1[Temple Crowd & Income Forecast]
    E --> E2[Traffic Predictor]
```

## Project catalogue

| Project | Focus | Documentation |
|---|---|---|
| [Final-SVH-2026-project](./Final-SVH-2026-project/) | Temple income classification, crowd/weather forecasting, Streamlit dashboard | [README](./Final-SVH-2026-project/README.md) |
| [Traffic-Predictor-project](./Traffic-Predictor-project/) | Traffic intelligence dashboard and predictive modeling | [README](./Traffic-Predictor-project/README.md) |
| [Heart-prediction](./Heart-prediction/heart%20pridiction/) | KNN-based tabular inference demo | [README](./Heart-prediction/heart%20pridiction/README.md) |
| [Titanic-ml--3-project](./Titanic-ml--3-project/) | Titanic survival classification and model comparison | [README](./Titanic-ml--3-project/README.md) |
| [Grish-search-](./Grish-search-/) | Iris model selection and hyperparameter search | [README](./Grish-search-/README.md) |
| [M-L-practice-project-1](./M-L-practice-project-1/) | Insurance charges EDA and linear regression | [README](./M-L-practice-project-1/README.md) |
| [ML-project-2-](./ML-project-2-/) | Ford used-car price analysis and regression | [README](./ML-project-2-/README.md) |
| [SMS](./SMS/) | SMS scam/spam text-classification experiments | [README](./SMS/README.md) |
| [URL_Detector](./URL_Detector/) | Random Forest phishing URL classification | [README](./URL_Detector/README.md) |
| [AI Early Detector main](./AI%20Early%20Detector%20main/) | Applied early-detection web prototype | [Source directory](./AI%20Early%20Detector%20main/) |
| [DarshanSetu-main](./DarshanSetu-main/) | Multi-component application with an ML engine | [Source directory](./DarshanSetu-main/) |
| [Your-Guard](./Your-Guard/) | Applied AI web application | [README](./Your-Guard/README.md) |
| [posture-pal](./posture-pal/) | Posture-focused application | [README](./posture-pal/README.md) |
| [SVH-final-dashboard](./SVH-final-dashboard/) | Dashboard frontend | [Source directory](./SVH-final-dashboard/) |

## Suggested exploration order

1. Start with **Final-SVH-2026-project** for an end-to-end ML/DL application with model artifacts, evaluation assets, and a dashboard.
2. Explore **Traffic-Predictor-project** for a Streamlit application combining model inference and recommendation workflows.
3. Review the smaller notebooks to understand preprocessing, feature engineering, model selection, and evaluation.
4. Explore the applied application folders for full-stack integration patterns.

## Working with notebooks

Most notebook-based experiments require their own data files and Python dependencies. Open the notebook in Jupyter or VS Code, inspect its first cells for dataset paths, and install only the dependencies needed by that experiment. Dataset files are not assumed to be included unless listed in the relevant project folder.

## Repository organization

- Keep each project's source, notebook, assets, and documentation in its own directory.
- Prefer a project-level `README.md` with setup instructions, dataset provenance, model details, and reproducible evaluation.
- Store screenshots and architecture diagrams in a dedicated `assets/` or `docs/` folder.
- Never commit API keys, local virtual environments, caches, or private datasets.

## Note

This is a learning and portfolio collection. Results and deployment claims should be checked against the corresponding notebook, dataset, and evaluation code before being treated as production-ready.