# AgentOps Observability Console

An observability console for autonomous AI systems, exported from Replit. The `agentops` web app traces agent reasoning chains, tool calls, costs, anomalies, and replayable runs via a React/TypeScript dashboard; an Express API server and a mockup preview sandbox ship alongside it.

## What's inside

- `artifacts/agentops/` — Vite + React + TypeScript dashboard (Radix/shadcn UI, TanStack Query, lucide icons). Views include a dashboard summary, run list, run detail with trace events, telemetry ingestion, an anomaly list, and run replay, all backed by generated API-client hooks (`@workspace/api-client-react`).
- `artifacts/api-server/` — Express API server with agentops and health routes.
- `artifacts/mockup-sandbox/` — mockup preview harness.

## Run

Each artifact is a pnpm workspace package with `dev`, `build`, and `serve` scripts; the artifact manifest wires `pnpm --filter @workspace/agentops run dev` for development and a static production build.

## Status

Early implementation — the UI is substantially built, but all data comes through the API server and integrations rather than being seeded in-repo.
