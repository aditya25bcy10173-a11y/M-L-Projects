<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=210&section=header&text=DarshanSetu&fontSize=42&fontColor=FFFFFF&fontAlignY=38" width="100%" alt="DarshanSetu">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/ML-PyTorch%20%7C%20YOLO-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/Backend-Node.js%20%7C%20Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/IoT-ESP32%20%7C%20MQTT-00878F?style=for-the-badge">
  <img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=Portfolio%20stars&color=F59E0B">
</p>

# DarshanSetu — Temple Operations and Crowd Monitoring

DarshanSetu is a multi-component prototype for temple-site operations. The repository brings together a React dashboard, Node.js API, MQTT/ESP32 ingestion, site configuration, and Python computer-vision and forecasting modules.

## Project modules

| Module | Purpose | Main technologies |
|---|---|---|
| `frontend/` | Operator dashboard | React, Vite, Recharts, Socket.IO client |
| `backend/` | API, authentication, tickets, gates, incidents, analytics and socket events | Node.js, Express, TypeScript, Prisma, Socket.IO |
| `iot/esp32/` | Gate sensor firmware and simulator | ESP32 Arduino, Python simulator |
| `ml-engine/pipelines/` | Edge person detection, sensor fusion and crowd forecasting | YOLO, OpenCV, Kalman filter, pandas, scikit-learn |
| `ml-engine/traffic_predictor/` | Traffic command-center dashboard and model experiments | Streamlit, PyTorch, CatBoost |
| `config/sites/` | Per-site YAML configuration | YAML |
| `docker-compose.yml` | Local PostGIS, Redis and Mosquitto services | Docker Compose |

## System architecture

```mermaid
flowchart TD
  A[ESP32 gate sensor] -->|MQTT events| B[Mosquitto broker]
  C[Camera frames] --> D[YOLO person detection]
  D --> E[Kalman sensor fusion]
  B --> F[Backend MQTT ingestion]
  E --> F
  F --> G[Express API and Socket.IO]
  G --> H[React operator dashboard]
  I[Historical crowd data] --> J[Forecast training pipeline]
  J --> K[Saved forecasting model]
  K --> L[Forecast serving script / Redis]
  L --> G
  M[Site YAML configuration] --> D
```

## Repository layout

```text
DarshanSetu-main/
├── backend/                 # Express API, routes, services and Prisma schema
├── frontend/                # React dashboard
├── iot/esp32/               # ESP32 firmware and sensor simulator
├── ml-engine/
│   ├── data/                # Historical crowd data
│   ├── models/              # Serialized crowd forecast model
│   ├── notebooks/           # Forecast experiments
│   ├── pipelines/           # Training, serving, YOLO and Kalman fusion
│   └── traffic_predictor/   # Streamlit traffic analytics module
├── config/
│   ├── mosquitto.conf
│   └── sites/               # Ambaji, Dwarka, Pavagadh and Somnath configs
└── docker-compose.yml
```

## Local infrastructure

**Prerequisites:** Docker Desktop / Docker Engine, Node.js, Python 3.10+, and (for the edge camera module) a compatible camera.

Start the local supporting services from the repository root:

```bash
docker compose up -d
```

This compose file starts PostGIS, Redis, and Mosquitto. The backend and frontend are separate packages and must be installed and started independently.

### Backend

```bash
cd backend
npm install
npx prisma generate
npm run dev
```

The backend reads environment variables through dotenv. Start from `backend/.env.example`, create a local `.env`, and supply your own database, JWT, Redis/MQTT, and other required configuration. Never commit real secrets.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### ML engine

```bash
cd ml-engine
python -m venv .venv
```

Activate the environment and install the ML dependencies:

```bash
pip install -r ml-engine/requirements.txt
```

The traffic-predictor submodule has its own requirements file; see `ml-engine/traffic_predictor/README.md`.

## Important configuration and safety notes

- Review the Docker Compose development credentials before running beyond a local throwaway environment. Replace defaults with strong secrets and do not expose the services publicly.
- Some ML scripts assume particular working directories, model files, or local data. Read each script's paths before running it.
- The backend currently emits a periodic forecast-stream event using generated sample drift values. Treat this stream as demo telemetry, not a real forecast feed.
- The edge YOLO pipeline can fall back to simulated person counts when no camera is available. Clearly distinguish simulated data from camera-derived measurements.
- Crowd estimates are operational prototypes and must be validated before use in real crowd-safety decisions.

## Related module guides

- [Frontend dashboard](frontend/README.md)
- [Traffic predictor](ml-engine/traffic_predictor/README.md)

## License

No project-specific license file was identified.
