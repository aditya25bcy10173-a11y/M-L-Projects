<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=DarshanSetu%20Dashboard&fontSize=36&fontColor=FFFFFF&fontAlignY=38" width="100%" alt="DarshanSetu dashboard">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black&style=for-the-badge">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/Socket.IO-client-010101?logo=socketdotio&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=Portfolio%20stars&color=F59E0B">
</p>

# DarshanSetu — Frontend Dashboard

The React dashboard for the DarshanSetu temple-operations project. This package provides the browser interface and includes Socket.IO client support for communicating with a real-time backend.

## What it does

- Provides the dashboard shell and reusable React components.
- Uses Recharts for charts and Lucide React for icons.
- Includes a Socket.IO client dependency for real-time event integration.
- Is built and served with Vite.

The frontend README describes this package only; the parent repository contains separate backend, IoT, configuration, and ML-engine modules.

## Frontend flow

```mermaid
flowchart LR
  U[Operator] --> R[React application]
  R --> C[Dashboard components]
  C --> V[Charts and visual indicators]
  R <--> S[Socket.IO client]
  S <--> B[DarshanSetu backend]
```

## Stack

- React 19 and React DOM
- Vite and the React plugin
- Socket.IO client
- Recharts
- Lucide React
- Oxlint

## Run locally

**Prerequisites:** Node.js compatible with the installed Vite version and npm.

```bash
cd DarshanSetu-main/frontend
Install the frontend dependencies declared in `package.json`:

```bash
npm install
```
npm run dev
```

Create a production build:

```bash
npm run build
npm run preview
```

Run lint checks with:

```bash
npm run lint
```

## Backend connection

The package includes the Socket.IO client dependency. Configure the frontend's backend endpoint using the actual application configuration before connecting it to a running backend; do not assume a production endpoint is available by default.

## License

No project-specific license file was identified.
