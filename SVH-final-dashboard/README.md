<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=SVH%20Operations%20Dashboard&fontSize=36&fontColor=FFFFFF&fontAlignY=38" width="100%" alt="SVH operations dashboard">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black&style=for-the-badge">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/Recharts-visualization-22A699?style=for-the-badge">
  <img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=Portfolio%20stars&color=F59E0B">
</p>

# SVH Final Dashboard

A React-based dashboard interface for the SVH / temple-operations project. The current frontend is composed of overview panels, map and alert components, metric visualizations, and language strings.

## Features present in the frontend

- Dashboard header and navigation components.
- Situation overview and metric/chart panels.
- Interactive map component.
- Live-alert presentation component.
- Module navigation and translated UI strings.
- Responsive React interface built with Vite.

> This repository path contains the dashboard frontend. It does not itself include the ML training pipeline or model inference service; see the sibling project folders in the parent repository for those components.

## UI flow

```mermaid
flowchart TD
  A[Browser] --> B[React application]
  B --> C[Header and module navigation]
  B --> D[Situation overview]
  B --> E[Metrics and charts]
  B --> F[Interactive map]
  B --> G[Alert panel]
  B --> H[Translation strings]
```

## Stack

- React 19 and React DOM
- Vite with React plugin
- Recharts for charts
- Lucide React for icons
- Oxlint for linting

## Project structure

```text
SVH-final-dashboard/
├── public/                 # Static public assets
├── src/
│   ├── assets/             # Images and static assets
│   ├── components/         # Dashboard UI components
│   ├── utils/
│   │   └── translations.js # UI translation dictionary
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── package.json
└── vite.config.js
```

## Run locally

**Prerequisites:** Node.js and npm.

```bash
cd SVH-final-dashboard
Install the dependencies declared in `package.json`:

```bash
npm install
```

This frontend uses `package.json` rather than a Python `requirements.txt` file.
npm run dev
```

Production build and preview:

```bash
npm run build
npm run preview
```

Lint:

```bash
npm run lint
```

## Integration notes

The dashboard components currently present visualizations and interface states. Connect them to a verified backend/API before describing any values as live operational telemetry. Do not present sample/static data as real-time government or transport data.

## License

No project-specific license file was identified.
