# NetSentinel AI — Network Operations Copilot

A network operations dashboard that analyses cell-site KPIs and logs, detects
anomalies with threshold-based triage, summarises incidents, and suggests
probable root causes with remediation steps using generative AI.

> **Honest status:** portfolio project running on sample KPI data
> (`data/sample-network-kpis.csv`, `server/sampleData.ts`). It is not connected
> to a live carrier network. AWS Lambda / Serverless configuration is included
> under `backend/lambda/` and `infrastructure/` as deployment scaffolding.

## What it does
- REST API (`server.ts`, Express): `/api/health`, `/api/kpis`, `/api/incidents`, `/api/analyze`
- Threshold-based KPI triage (normal / warning / critical) over latency, throughput, packet loss and availability
- AI incident analysis (`server/services/aiAnalyzer.ts`, Google Gemini via `@google/genai`): incident summary, probable root cause, remediation suggestions
- React dashboard (`src/`) visualising KPIs, incidents and system architecture

## Tech stack
- Frontend: React 19, TypeScript, Vite, Tailwind CSS
- Backend: Node.js, Express, TypeScript (`tsx`)
- AI: Google Gemini (`@google/genai`)
- Data: sample CSV / in-memory sample state
- Deployment scaffolding: AWS Lambda + Serverless Framework (`infrastructure/serverless.yml`)

## Run locally
```bash
npm install
cp .env.example .env   # add your GEMINI_API_KEY if required by your setup
npm run dev            # Express API + Vite frontend
npm run lint           # tsc --noEmit
npm run build          # production frontend build
```

## Project structure
```
server.ts               Express API entry point
server/services/        network state, KPI triage, AI analyser
src/                    React dashboard (components, services, types)
data/                   sample network KPI dataset
backend/lambda/         AWS Lambda handlers (scaffolding)
infrastructure/         Serverless Framework configuration
```

## Limitations
- Sample/synthetic KPI data only; thresholds are illustrative, not carrier-tuned.
- AI root-cause suggestions are probabilistic and need human verification.
- No authentication, persistence layer, or automated test suite yet.
