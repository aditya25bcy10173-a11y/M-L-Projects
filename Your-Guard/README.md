<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=YourGuard%20%7C%20Posture%20Monitor&fontSize=34&fontColor=FFFFFF&fontAlignY=38" width="100%" alt="YourGuard posture monitor">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black&style=for-the-badge">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/TensorFlow.js-FF6F00?logo=tensorflow&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/MoveNet-pose%20estimation-7C3AED?style=for-the-badge">
  <img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=Portfolio%20stars&color=F59E0B">
</p>

# YourGuard — Browser-Based Posture Monitor

YourGuard is a React application that uses a webcam and TensorFlow.js MoveNet pose landmarks to estimate head/shoulder alignment against a user-calibrated baseline. It includes a monitoring interface, break timer, history, and coaching UI.

## Features implemented in the repository

- Webcam capture through the browser MediaDevices API.
- MoveNet single-person pose estimation using TensorFlow.js.
- WebGL backend selection with CPU fallback.
- Baseline calibration using nose-to-shoulder geometry.
- Posture states such as initializing, no-person, good, and slouching.
- Break timer, session history, and statistics components.
- Supabase client/functions are present as integration points.

## Processing flow

```mermaid
flowchart TD
  A[User grants camera permission] --> B[Browser video stream]
  B --> C[TensorFlow.js MoveNet detector]
  C --> D[Extract nose, ear and shoulder landmarks]
  D --> E[Compare geometry with calibrated baseline]
  E --> F[Posture state and confidence]
  F --> G[Visual feedback / session UI]
  G --> H[History and break timer]
```

## Technology

- React 18, TypeScript, Vite
- TensorFlow.js and TensorFlow pose-detection
- Tailwind CSS, Radix UI, Lucide React
- Recharts, React Router
- Supabase client and edge-function scaffolding

## Project structure

```text
Your-Guard/
├── public/                 # Static images and assets
├── src/
│   ├── components/         # Monitor, coach, history, stats and timer
│   ├── contexts/           # Authentication context
│   ├── hooks/              # Pose detection, history and timer logic
│   ├── integrations/       # Supabase / Lovable integrations
│   ├── pages/              # Home, monitor and fallback pages
│   └── App.tsx
├── supabase/               # Config, migrations and edge functions
├── package.json
└── vite.config.ts
```

## Run locally

**Prerequisites:** Node.js 18+ and npm.

```bash
cd Your-Guard
Install the dependencies declared in `package.json`:

```bash
npm install
```

This frontend uses `package.json` rather than a Python `requirements.txt` file.
npm run dev
```

Build and lint:

```bash
npm run build
npm run lint
```

Allow camera access when prompted. Camera use requires a secure context (HTTPS or localhost) in supported browsers.

## Privacy and limitations

The pose-detection hook processes frames in the browser using TensorFlow.js; this README does not claim that every feature or integration is fully offline. Review Supabase configuration and network calls before making a complete privacy guarantee. Landmark-based posture heuristics are not medical assessments and can be affected by camera angle, lighting, clothing, and occlusion.

## License

No project-specific license file was identified.
