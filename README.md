# Ember — Email Outreach Agent

An automated email outreach agent: a deterministic pipeline executor with LLM calls embedded only in the specific tools where judgment is needed — drafting, personalization, reply classification — so runs are repeatable, auditable, and cheap.

## What it does

- **End-to-end outreach pipeline**: lead ingestion, enrichment, drafting, scheduling, sending, and reply handling as explicit pipeline stages rather than one opaque agent loop
- **Deterministic executor**: the pipeline is code; the LLM is a tool inside it. Every step's inputs and outputs are persisted, so any run can be inspected and replayed
- **Reply lifecycle handling**: classifies inbound replies and routes them (interested, not now, unsubscribe, bounce) with the right follow-up behavior
- **Operator dashboard**: a React dashboard for monitoring campaigns, reviewing drafts before send, and inspecting every pipeline run

## How it's built

- **Backend**: TypeScript on **Hono**, with **Supabase** (Postgres) for state and **pg-boss** for job queueing
- **Dashboard**: React 19 + Vite + Tailwind
- **Deployment**: separate Railway services (pipeline API, dashboard, landing), each with its own Dockerfile
- ~200 accumulated "lessons learned" rules encoded into the planning docs that steer how the agent writes and sends

*The source code is private. This repo is a project showcase.*
