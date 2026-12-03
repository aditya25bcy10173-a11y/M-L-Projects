<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Posture%20Pal&fontSize=36&fontColor=FFFFFF&fontAlignY=38" width="100%" alt="Posture Pal">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black&style=for-the-badge">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/TensorFlow.js-FF6F00?logo=tensorflow&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/MoveNet-pose%20estimation-7C3AED?style=for-the-badge">
  <img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=Portfolio%20stars&color=F59E0B">
</p>

# Posture Pal — Webcam Posture Feedback

Posture Pal is a browser-based posture-monitoring interface. It uses TensorFlow.js MoveNet to detect body landmarks from a webcam stream and compares head/shoulder geometry with a calibrated baseline. The repository also includes break-timer, session-history, statistics, and coaching components.

## Main capabilities

- Start webcam capture after browser permission.
- Run MoveNet single-person pose estimation in TensorFlow.js.
- Calibrate a reference posture and compare later frames against it.
- Display posture states and confidence information.
- Track monitoring history and provide break reminders.
- Present posture guidance through the coach component.

## Processing architecture

```mermaid
flowchart TD
  A[Webcam permission] --> B[Video frames]
  B --> C[MoveNet pose detector]
  C --> D[Landmark extraction]
  D --> E[Baseline comparison]
  E --> F[Posture status]
  F --> G[Monitor UI and session statistics]
  G --> H[Break timer / history / coach]
```

## Technology stack

React 18 · TypeScript · Vite · TensorFlow.js · MoveNet · Tailwind CSS · Radix UI · Recharts · Supabase integration scaffolding.

## Repository structure

```text
posture-pal/
├── public/                 # Static assets
├── src/
│   ├── components/         # Posture monitor, coach, history, stats, timer
│   ├── contexts/           # Auth context
│   ├── hooks/              # Pose detection and session hooks
│   ├── integrations/       # Supabase / Lovable clients
│   ├── pages/              # Home and monitor pages
│   └── App.tsx
├── supabase/               # Config, migrations and edge functions
├── package.json
└── vite.config.ts
```

## Installation

**Prerequisites:** Node.js 18+ and npm.

```bash
cd posture-pal
Install the dependencies declared in `package.json`:

```bash
npm install
```

This frontend uses `package.json` rather than a Python `requirements.txt` file.
npm run dev
```

For a production build:

```bash
npm run build
npm run preview
```

## Important notes

- Allow camera access to use posture monitoring. Use localhost or HTTPS for camera APIs.
- Pose-based posture feedback is heuristic guidance, not a medical diagnosis or ergonomic certification.
- Accuracy depends on camera position, lighting, visibility of landmarks, and calibration.
- Supabase-related files exist; inspect active configuration before claiming that the whole application is offline or that no data can be transmitted.

## License

No project-specific license file was identified.
