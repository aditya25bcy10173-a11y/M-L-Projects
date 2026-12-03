# Machine Learning & AI Project Portfolio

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
    D --> D1[AI Early Detector]
    D --> D2[DarshanSetu]
    D --> D3[Your Guard]
    D --> D4[Posture Pal]
    E --> E1[Temple Crowd & Income Forecast]
    E --> E2[Traffic Predictor]
```

## Projects

| Project directory | Area | Entry point |
|---|---|---|
| [Final-SVH-2026-project](./Final-SVH-2026-project/) | Temple income classification, crowd/weather forecasting, Streamlit dashboard | [Project README](./Final-SVH-2026-project/README.md) |
| [Traffic-Predictor-project](./Traffic-Predictor-project/) | Traffic intelligence dashboard and predictive modeling | [Project README](./Traffic-Predictor-project/README.md) |
| [AI Early Detector main](./AI%20Early%20Detector%20main/) | Applied AI / early-detection application | [Source directory](./AI%20Early%20Detector%20main/) |
| [DarshanSetu-main](./DarshanSetu-main/) | Multi-component application with an ML engine | [Source directory](./DarshanSetu-main/) |
| [Heart-prediction](./Heart-prediction/) | Classification experiment | [Source directory](./Heart-prediction/) |
| [Titanic-ml--3-project](./Titanic-ml--3-project/) | Tabular ML notebook | [Notebook directory](./Titanic-ml--3-project/) |
| [Grish-search-](./Grish-search-/) | Grid-search experiment | [Notebook directory](./Grish-search-/) |
| [M-L-practice-project-1](./M-L-practice-project-1/) | ML practice notebook | [Notebook directory](./M-L-practice-project-1/) |
| [ML-project-2-](./ML-project-2-/) | ML practice notebook | [Notebook directory](./ML-project-2-/) |
| [SMS](./SMS/) | SMS text-classification experiment | [Project directory](./SMS/) |
| [URL_Detector](./URL_Detector/) | URL classification / detection experiment | [Project directory](./URL_Detector/) |
| [Your-Guard](./Your-Guard/) | Applied AI web application | [Project README](./Your-Guard/README.md) |
| [posture-pal](./posture-pal/) | Posture-focused application | [Project README](./posture-pal/README.md) |
| [SVH-final-dashboard](./SVH-final-dashboard/) | Dashboard frontend | [Project directory](./SVH-final-dashboard/) |

## Suggested exploration order

1. Start with **Final-SVH-2026-project** for an end-to-end ML/DL application with model artifacts, metrics, and a dashboard.
2. Explore **Traffic-Predictor-project** for a Streamlit application combining model inference and recommendation workflows.
3. Review the smaller notebook projects to understand preprocessing, training, and evaluation fundamentals.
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