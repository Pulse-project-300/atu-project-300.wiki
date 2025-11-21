## Tech Stack

**Frontend**: Next.js (React), Tailwind, Recharts/Chart.js

**Backend API**: Node.js (Express + TypeScript)

**AI Orchestrator**: FastAPI (Python) with Langflow + OpenAI

**Database & Auth**: Supabase (Postgres + RLS, Auth, Storage, Realtime, Edge Functions)

**Shared**: pnpm workspaces, Prisma, Zod

**Infra**: Docker, GitHub Actions (CI/CD)

## Research into Tech Tools 

### NextJs 

### Supabase 

[Supabase Docs](https://supabase.com/docs)

### OpenAI API 

[OpenAI API Docs](https://openai.com/api/)


### Langflow 

[Langflow Docs](https://docs.langflow.org/)

How Langflow Is Used in Pulse
1. Purpose

Pulse uses Langflow to:

Generate personalised workout plans (based on user profile data)

Adapt those plans later (based on recent workout logs and user feedback)

Optionally explain the logic behind a plan for transparency and motivation.

Langflow handles prompt design, LLM calls, and data reasoning so the backend only needs to send structured inputs and parse structured outputs.

### Where Langflow sits in the stack: 

```bash
Next.js (frontend)
    |
Express API (/plans/generate, /plans/adapt)
    |
AI Orchestrator (FastAPI)
    |
Langflow (running locally or hosted)
    |
OpenAI / GPT-4-turbo-mini / Claude, etc.

```

### FastAPI 

[FastAPI](https://fastapi.tiangolo.com/)



### add more here 