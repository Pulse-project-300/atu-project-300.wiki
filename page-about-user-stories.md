# User Stories 

## User Story 1 – Personalised Onboarding & Plan Generation

**Story:**
As a new user,
I want to complete an onboarding form that collects my goals, experience, and available equipment,
so that Pulse can generate a personalised workout plan tailored to my fitness level and environment.

**Acceptance Criteria:**

 User can enter profile data including: goal, experience, height, weight, equipment, and lifestyle.

 On submission, the app sends profile data to the backend (/plans/generate).

 The AI Orchestrator returns a structured plan with daily workouts.

 The plan is saved automatically in Supabase and marked as the active plan.

 The user sees their new plan displayed on the dashboard within 5 seconds.

----
## User Story 2 – Adaptive Plan Updates Based on Progress

**Story:**
As a returning user,
I want to log my workouts and provide feedback,
so that Pulse can automatically adapt my workout plan to my current progress and energy levels.

**Acceptance Criteria:**

 User can record completed workouts (exercises, sets, reps, etc).

 System captures feedback such as “felt too easy” or “fatigued.”

 The app calls /plans/adapt with recent logs and feedback.

 The AI Orchestrator returns an updated plan (version +1).

 Old plan is archived (active=false), and new plan is stored in Supabase.

 Dashboard reflects the updated plan immediately.

----
## User Story 3 – Motivation and Progress Tracking

**Story:**
As a consistent user,
I want to see my progress and earn badges for hitting streaks and goals,
so that I stay motivated and can visually track my improvements over time.

**Acceptance Criteria:**

 Each completed workout updates user progress and streak counters.

 The system awards badges via Supabase Edge Functions (e.g., “7-Day Streak”).

 Dashboard displays active streaks, earned badges, and charts for key metrics (weight, volume, etc.).

 Badges and streaks are stored persistently in Supabase.

 If the user misses multiple days, streak resets and visual feedback reflects this.