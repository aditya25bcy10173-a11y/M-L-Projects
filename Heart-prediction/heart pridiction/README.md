# Heart Disease Risk Classifier — Streamlit Demo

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