<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=DarshanSetu%20ML%20Engine&fontSize=36&fontColor=FFFFFF&fontAlignY=38" width="100%" alt="DarshanSetu ML engine">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/YOLOv8-111827?style=for-the-badge">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/MQTT-660066?logo=eclipsemosquitto&logoColor=white&style=for-the-badge">
</p>

# DarshanSetu — ML and Edge Analytics

This folder contains the Python modules for crowd forecasting, edge person counting, sensor fusion, and the separate traffic-prediction dashboard.

## Modules

- `pipelines/train_forecast.py` — trains per-site Random Forest regressors using historical footfall, weather, calendar, lunar-phase, and lag features.
- `pipelines/serve_forecast.py` — generates a 14-day forecast matrix from the saved model package and writes forecast hashes to Redis. Its current feature-generation code uses simulated weather and lag values.
- `pipelines/edge_yolo.py` — runs YOLO person detection when a camera is available, combines counts with a Kalman-style gate-flow estimate, and publishes telemetry to MQTT. It can use simulated counts if no camera is detected.
- `pipelines/kalman_fusion.py` — lightweight occupancy fusion implementation.
- `notebooks/` — crowd forecasting notebook.
- `traffic_predictor/` — independent Streamlit traffic intelligence and model-experiment module.

## Data flow

```mermaid
flowchart TD
  A[Historical crowd CSV] --> B[Feature engineering]
  B --> C[Per-site Random Forest training]
  C --> D[models/crowd_forecast_model.joblib]
  D --> E[Forecast serving script]
  E --> F[(Redis forecast keys)]
  G[ESP32 gate flow] --> H[MQTT broker]
  I[Camera / simulated count] --> J[YOLO person detector]
  J --> K[Kalman occupancy fusion]
  H --> K
  K --> L[MQTT crowd telemetry]
```

## Dependencies

The root `requirements.txt` lists Ultralytics, OpenCV, NumPy, Paho MQTT, and PyYAML. The forecast training/serving scripts also import pandas, scikit-learn, and joblib; the serving script imports Redis. Install the complete set used by those scripts:

```bash
cd DarshanSetu-main/ml-engine
python -m venv .venv
```

Activate the environment, then:

```bash
pip install -r requirements.txt pandas scikit-learn joblib redis
```

## Run

From the `ml-engine` directory, after placing the expected historical CSV in `data/`:

```bash
python pipelines/train_forecast.py
python pipelines/serve_forecast.py
```

Run the edge pipeline from its expected working directory after starting Mosquitto and configuring the site YAML:

```bash
python pipelines/edge_yolo.py
```

The edge pipeline downloads the YOLOv8 Nano weights on first use when they are not already available. A working camera is optional because the script includes a simulated-count fallback.

## Operational limitations

- The forecast serving script currently uses hard-coded example weather/lag values rather than a live weather and telemetry ingestion pipeline.
- The edge script currently selects the Dwarka site YAML directly and publishes a short demonstration run.
- The Kalman implementation is a simplified fusion prototype; tune and validate sensor noise assumptions with real sensor data.
- Do not treat simulated values or unvalidated forecasts as live crowd-safety information.

## Related guide

[DarshanSetu project overview](../README.md) · [Traffic predictor module](traffic_predictor/README.md)

## License

No project-specific license file was identified.
