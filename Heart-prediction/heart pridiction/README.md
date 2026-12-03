# Heart Disease Risk Classifier — Streamlit Demo

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Heart+Disease+Risk+Classifier&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Heart Disease Risk Classifier banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/M-L-Projects/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


A small Streamlit application that loads a saved K-nearest-neighbors classifier, scaler, and expected feature-column list to demonstrate tabular prediction from user-entered health measurements.

## Application flow

```mermaid
flowchart TD
    A[User enters health-related features] --> B[Build input row]
    B --> C[Align to saved feature columns]
    C --> D[Apply saved scaler]
    D --> E[Load KNN classifier]
    E --> F[Predict class]
    F --> G[Display illustrative result]
```

## Files

- `app.py` — Streamlit user interface and inference flow.
- `knn_heart_model.pkl` — serialized KNN model.
- `heart_scaler.pkl` — fitted preprocessing scaler.
- `heart_columns.pkl` — expected model input columns.

## Run locally

```bash
cd "Heart-prediction/heart pridiction"
python -m venv .venv
```

Activate the environment, then install:

```bash
pip install streamlit pandas scikit-learn joblib
streamlit run app.py
```

## Medical safety notice

**This is an educational software demonstration, not a medical device or diagnostic tool.** The displayed “risk” labels are model outputs and must not be used to diagnose, rule out, or make treatment decisions about heart disease or stroke. Consult a qualified healthcare professional for medical concerns. The model's dataset, validation protocol, calibration, and clinical suitability must be independently established before any real-world use.

## License

No project-specific license file was identified.