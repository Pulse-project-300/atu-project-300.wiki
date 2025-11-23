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

## OpenAI API 

OpenAI API Dashboard for Pulse

<img width="1600" height="700" alt="Screenshot 2025-11-23 at 06 42 42" src="https://github.com/user-attachments/assets/549ba38a-4af8-42e9-b50d-9b4fa40520a9" />[OpenAI API Docs](https://openai.com/api/)

----
## Langflow 

**How Langflow Fits Into Pulse**

For Pulse, we needed an AI layer that could generate workout plans, adapt them over time, and stay flexible without rewriting backend code every time we wanted to tweak a prompt. We didn’t want hard-coded prompts inside the API because that would slow down iteration. So after some research, we found out that Langflow solved that problem.

Langflow acts as the “AI brain” of the system. It’s essentially a visual orchestration layer that sits over LangChain (LLM Framework). Inside Langflow we build flows that define how workout plans are generated and how they are later adapted. Instead of writing a long prompt inside the codebase, we can structure the logic inside Langflow using nodes: Input ->  Prompt Template -> LLM -> JSON parser -> Output. Each flow becomes a self-contained AI pipeline that is called from the backend.

For Pulse, we built two main flows:

1. **Generate Plan Flow**
This takes the user’s onboarding profile (goal, experience level, equipment, height, weight, lifestyle) and produces a structured plan in JSON. Langflow allows us to create a repeatable prompt template that guides the model to return consistent days, exercises, sets, reps, and intensities. We also can run the model output through a JSON parser node so the backend receives clean structured data every time.

2. **Adapt Plan Flow**
This flow is what makes Pulse adaptive. It takes the current plan, recent workout logs, perceived exertion scores, and any feedback from the user. Langflow uses this context to adjust volume and intensity automatically—progressing a user when things feel easy, and scaling back when logs indicate fatigue or missed sessions.

Both flows run as HTTP endpoints inside the Langflow runtime. Our FastAPI orchestrator communicates with Langflow by calling these endpoints using POST requests. This means the backend never needs to understand the prompt details. It just forwards structured JSON to Langflow, gets structured JSON back, and then stores the final plan in Supabase.

The big advantage of using Langflow in our stack is that updating the AI behaviour doesn’t require touching the Express API or the orchestrator. If I want to modify progression logic, add safety constraints, or change how injuries are handled in workouts, we can do it visually in Langflow. Once the flow is saved, Pulse immediately uses the new behaviour without a deploy.

**How Langflow Is Used in Pulse**
1. Purpose

Pulse uses Langflow to:

Generate personalised workout plans (based on user profile data)

Adapt those plans later (based on recent workout logs and user feedback)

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

### Flow Structure (inside Langflow UI)

Each Langflow flow is essentially a JSON graph of nodes, so each node performs a specific task.
For Pulse, we will build two main flows:

#### **Flow 1: Generate Plan**

**Input**: user profile (goal, experience, equipment, weight, height, lifestyle, etc.)

**Steps** (Langflow nodes):
1. **Input Node**: receives the user profile JSON.

2. **Prompt Template Node**:  injects profile details into a structured prompt:

```bash
Create a 3-day workout plan for a {experience} user whose goal is {goal}.
Available equipment: {equipment}. Output in JSON format:
{"days": [{"day": "Mon", "workout": [{"name": "Squat", "sets": 3, "reps": 10}]}]}

```

3. **LLM Node**: calls GPT-4-turbo or Claude to generate the plan.

4. **JSON Parser Node**: converts model output into clean structured JSON.

5. **Output Node**: returns { plan: {...}, version: 1 }.

Langflow automatically exposes this as an API endpoint, for example:

```bash
POST http://localhost:7860/api/v1/run/<GENERATE_FLOW_ID>

```

#### **Flow 2: Adapt Plan**

**Input**: user profile & current plan & recent logs & feedback.

**Steps**:

1. **Input Node**: receives profile, currentPlan, recentLogs, and feedback.

2. **Prompt Template Node**:  e.g.:

```bash
Based on the current plan and these recent logs, adapt the workout difficulty.
Increase or decrease sets/reps accordingly, keeping recovery balanced.
Output updated plan JSON only.

```

3. **LLM Node**:  calls GPT model for reasoning.

4. **JSON Parser Node**:  extracts the structured plan.

5. **Output Node**:  returns { plan: {...}, version: currentVersion+1 }.

Same API pattern:

```bash
POST http://localhost:7860/api/v1/run/<ADAPT_FLOW_ID>
```

Langflow resources: 

[Langflow Docs](https://docs.langflow.org/)


----
## FastAPI 

[FastAPI](https://fastapi.tiangolo.com/)

## Docker 


Resources: 
[Docker compose docs](https://docs.docker.com/compose/)

[Docker Compose Tutorial](https://www.youtube.com/watch?v=HG6yIjZapSA)

[What is Docker?](https://www.youtube.com/watch?v=k29FmUcihSA&list=PLlrv2-wV8WA1eFpbPSIcLLYqJxZSPrISZ&index=1)

[What is Docker Compose?](https://www.youtube.com/watch?v=BTXfR76WmCw&list=PLlrv2-wV8WA1eFpbPSIcLLYqJxZSPrISZ&index=2)

### add more here 