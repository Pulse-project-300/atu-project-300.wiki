## Requirements




## Business Case




## User Stories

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


------------------------------------------------------------------------------------------------------------
# Alternative user stories

User story 1 - Rookie Fitness Enthusiast
As a new fitness enthusiast who’s unsure where to start,
I want Pulse to ask me about my goals, fitness level, and available equipment,
so that it can create a simple, personalised workout plan that matches my needs and helps me build confidence without feeling overwhelmed.

Acceptance Criteria:
•	During onboarding, I’m guided through easy questions about my fitness goals, experience, and equipment.
•	I receive a beginner friendly plan with clear instructions and progress tracking.
•	The app adapts my plan as I get stronger or change my schedule.
•	Gamified elements (badges) keep me motivated to continue.




User Story 2 — Anxious First Timer
As a first-time gym-goer who feels anxious about starting a fitness routine,
I want Pulse to guide me step-by-step with supportive, confidence-building workouts,
so that I can ease into exercising and stay consistent without feeling intimidated or lost.
Acceptance Criteria:
•	The onboarding questions feel friendly and non-judgmental.
•	Pulse provides clear visuals, demo videos, and explanations for each exercise.
•	I get adaptive feedback that celebrates small wins.
•	The AI adjusts my plan if I report pain, stress, or low motivation.


User story 3 – personal trainer
As a personal trainer managing multiple clients,
I want to view each client’s progress, workout history, and current plan within Pulse,
so that I can track their performance, identify areas for improvement, and adjust guidance accordingly.
Acceptance Criteria:
•	I can see client profiles with key stats (weight, goals, adherence rate, etc.).
•	I can view detailed workout logs and progress trends over time.
•	I get notified if a client misses sessions or reports an issue (injury, fatigue).
•	I can add notes or suggestions to a client’s plan.

