1) routines = the workout plan (template)

A routine is something a user creates ahead of time, like:

“Push Day”

“Leg Day”

“Upper/Lower Split”

“Beginner Full Body”

It’s not a workout you did yet — it’s the structure you intend to follow.

Key traits:

reusable

editable anytime

doesn’t store what you actually lifted that day

belongs to a user (user_id)

2) routine_exercises = the exercise list inside the routine

This is the list of exercises that make up the routine.

Example routine: Push Day
Routine exercises might be:

Bench Press — 3 sets of 8

Incline Dumbbell Press — 3 sets of 10

Tricep Pushdown — 4 sets of 12

This table stores the targets and the order.

Key fields:

routine_id → links back to the routine template

exercise_name / exercise_library_id → what exercise

target_sets, target_reps, target_weight_kg → planned goals

order_index → exercise order in the routine

So:

Routine = “what exercises should I do?”
Routine exercises = “and how many sets/reps for each?”

3) workouts = a real workout session (an instance)

A workout is created when the user actually starts training.

It’s a log entry for a specific date/time.

Example:

“Push Day” workout on Jan 28th at 6:10pm

It may be based on a routine, but it’s not the routine itself.

Key traits:

happens once (one session)

has status (in_progress, completed, cancelled)

has timestamps (started_at, completed_at)

can optionally reference a routine (routine_id)

So:

Routine = template
Workout = “I did this today”

4) workout_sets = the actual sets performed in that workout

This is the most granular “what actually happened” table.

Each row is one set performed by the user.

Example workout: Push Day
Workout sets might be:

Bench Press set 1: 60kg x 8

Bench Press set 2: 60kg x 7

Bench Press set 3: 57.5kg x 8

Tricep Pushdown set 1: 25kg x 12
etc

Key fields:

workout_id → links to the workout session

exercise_name / exercise_library_id

set_index → which set number (1,2,3…)

weight_kg, reps, rpe, set_type

completed, completed_at

So:

routine_exercises = planned targets
workout_sets = actual performance

The simplest way to remember it
Planning side (template)

routines = “My program”

routine_exercises = “What’s inside the program”

Logging side (real life)

workouts = “Today’s session”

workout_sets = “What I actually did set-by-set”

Example flow in your app
User creates a routine:

Routine: “Leg Day”

Adds routine exercises:

Squat: 3 sets x 5 reps

RDL: 3 sets x 8 reps

User starts a workout:

Workout: “Leg Day - Jan 28”

App generates sets to track:

Workout sets:

Squat set 1

Squat set 2

Squat set 3

RDL set 1

RDL set 2

RDL set 3

Then the user fills in weight/reps as they go.