# Ember — Email Outreach Agent

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?logo=hono&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Postgres-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![React](https://img.shields.io/badge/React_19-087EA4?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?logo=railway&logoColor=white)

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
