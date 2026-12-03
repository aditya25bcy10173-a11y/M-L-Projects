<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=210&section=header&text=AI%20Early%20Detector&fontSize=38&fontColor=FFFFFF&fontAlignY=38" width="100%" alt="AI Early Detector">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black&style=for-the-badge">
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white&style=for-the-badge">
  <img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/M-L-Projects?style=for-the-badge&logo=github&label=Portfolio%20stars&color=F59E0B">
</p>

# AI Early Detector — Health Screening Prototype

A React and TypeScript web application that presents symptom questionnaires, locally calculated screening scores, health-information pages, report generation, and a conversational assistant interface.

> [!IMPORTANT]
> **Educational prototype only — not a medical device.** The scoring code contains manually specified weights and biases; the repository does not establish that these are trained, clinically validated, calibrated, or suitable for diagnosis. Do not use outputs to diagnose, rule out, or treat any condition. Seek qualified medical care for health concerns.

## What the application contains

- Condition-oriented questionnaire pages that share a reusable `HealthChecker` component.
- A TypeScript inference module in `src/lib/mlModel.ts` with fixed model parameters and prediction helpers.
- Risk-factor explanations and downloadable PDF report generation.
- A chatbot-style assistant interface and text-to-speech helpers.
- Language context and localized interface content.
- Browser geolocation and OpenStreetMap Overpass queries for nearby hospital listings.
- Supabase client/functions and database migration assets in the repository.

## Application flow

```mermaid
flowchart TD
  A[User opens screening page] --> B[Answer symptom questionnaire]
  B --> C[Encode answers using question weights]
  C --> D[Local TypeScript scoring / MLP helpers]
  D --> E[Display illustrative risk category and factors]
  E --> F[Generate PDF report]
  E --> G[Store report summary in browser localStorage]
  H[Optional nearby-hospital lookup] --> I[Browser geolocation]
  I --> J[OpenStreetMap Overpass query]
  J --> K[Render nearby facilities]
```

## Technology

| Area | Technologies |
|---|---|
| UI | React 18, TypeScript, React Router |
| Build | Vite, SWC |
| Styling | Tailwind CSS, Radix UI, shadcn-style components |
| Charts / reports | Recharts, jsPDF |
| State / forms | React Query, React Hook Form, Zod |
| Backend integrations present | Supabase client, Supabase Edge Functions |
| Maps data lookup | OpenStreetMap Overpass API |

## Repository map

```text
AI Early Detector main/
├── public/                 # Illustrations and static assets
├── src/
│   ├── components/         # Questionnaire, chatbot, navigation and UI
│   ├── contexts/           # Language and authentication contexts
│   ├── hooks/              # Reusable React hooks
│   ├── integrations/       # External service clients
│   ├── lib/
│   │   ├── mlModel.ts      # Fixed-weight scoring / MLP inference helpers
│   │   ├── fancyReport.ts  # PDF report construction
│   │   └── speech.ts       # Speech utilities
│   └── pages/              # Condition and application pages
├── supabase/               # Functions, config and migrations
├── package.json
└── vite.config.ts
```

## Run locally

**Prerequisites:** Node.js (18+ recommended) and npm.

```bash
cd "AI Early Detector main"
Install the dependencies declared in the project's `package.json`:

```bash
npm install
```

This project uses `package.json` (and its lockfile, if present) rather than a Python `requirements.txt` file.
npm run dev
```

Create a production build with:

```bash
npm run build
npm run preview
```

Useful scripts: `npm run lint`, `npm test`.

## Configuration and privacy notes

- A root `.env` file exists in this project. **Never publish real credentials.** Use placeholders in documentation and rotate any credential that has already been exposed in a public commit.
- The application uses browser `localStorage` for report summaries and requests location permission for nearby-hospital lookup.
- The codebase includes Supabase integration files; do not assume all data flows are local or that no data can leave the browser without reviewing the active configuration and function calls.

## Validation before real-world use

The current fixed-weight scoring implementation should be treated as a prototype. A production health product would require documented training data, independent clinical validation, bias and safety assessment, calibration, privacy/security review, and regulatory review where applicable.

## License

No project-specific license file was identified.
