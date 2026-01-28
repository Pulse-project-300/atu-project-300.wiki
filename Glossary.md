# Workout Data Model Overview

This document explains the difference between **routines**, **routine_exercises**, **workouts**, and **workout_sets**.

---

## `routines` = The workout plan (template)

A **routine** is something a user creates ahead of time, like:

- Push Day
- Leg Day
- Upper/Lower Split
- Beginner Full Body

It’s **not** a workout the user has completed yet — it’s the structure they intend to follow.

### Key traits
- Reusable
- Editable anytime
- Does **not** store what the user actually lifted that day
- Belongs to a user (`user_id`)

---

## `routine_exercises` = The exercise list inside the routine

This table stores the exercises that make up a routine.

Example routine: **Push Day**  
Routine exercises might be:

- Bench Press — 3 sets of 8
- Incline Dumbbell Press — 3 sets of 10
- Tricep Pushdown — 4 sets of 12

This table stores the **targets** and the **order** of exercises.

### Key fields
- `routine_id` → links back to the routine template
- `exercise_name` / `exercise_library_id` → which exercise
- `target_sets`, `target_reps`, `target_weight_kg` → planned goals
- `order_index` → exercise order in the routine

**Summary:**
- Routine = *“what exercises should I do?”*
- Routine exercises = *“and how many sets/reps for each?”*

---

## `workouts` = A real workout session (an instance)

A **workout** is created when the user actually starts training.

It’s a log entry tied to a specific date/time.

Example:
- “Push Day” workout on Jan 28th at 6:10pm

A workout may be based on a routine, but it is **not** the routine itself.

### Key traits
- Happens once (one session)
- Has a status: `in_progress`, `completed`, `cancelled`
- Has timestamps: `started_at`, `completed_at`
- Can optionally reference a routine (`routine_id`)

**Summary:**
- Routine = template
- Workout = *“I did this today”*

---

## `workout_sets` = The actual sets performed in that workout

This is the most granular “what actually happened” table.

Each row represents **one set performed** by the user.

Example workout: **Push Day**  
Workout sets might be:

- Bench Press set 1: 60kg x 8
- Bench Press set 2: 60kg x 7
- Bench Press set 3: 57.5kg x 8
- Tricep Pushdown set 1: 25kg x 12  
  ...etc

### Key fields
- `workout_id` → links to the workout session
- `exercise_name` / `exercise_library_id`
- `set_index` → which set number (1, 2, 3…)
- `weight_kg`, `reps`, `rpe`, `set_type`
- `completed`, `completed_at`

**Summary:**
- `routine_exercises` = planned targets
- `workout_sets` = actual performance

---

## The simplest way to remember it

### Planning side (template)
- `routines` = “My program”
- `routine_exercises` = “What’s inside the program”

### Logging side (real life)
- `workouts` = “Today’s session”
- `workout_sets` = “What I actually did set-by-set”

---

## Example flow in the app

### 1) User creates a routine
**Routine:** “Leg Day”

### 2) User adds routine exercises
- Squat: 3 sets x 5 reps
- RDL: 3 sets x 8 reps

### 3) User starts a workout
**Workout:** “Leg Day - Jan 28”

### 4) App generates sets to track
**Workout sets:**
- Squat set 1
- Squat set 2
- Squat set 3
- RDL set 1
- RDL set 2
- RDL set 3

The user then fills in weight/reps as they go.
