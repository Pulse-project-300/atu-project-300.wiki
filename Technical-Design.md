# Architecture
- display architecture diagrams here 



# ERD

## Entities 

## 1) User (maps to Supabase auth.users)

`id` (uuid, PK)

`email` (text, unique)

`created_at` (timestamptz)

## 2) Profile (Single User)

`user_id` (uuid, PK & FK => User.id)

`goal` (text) – e.g., fat loss, strength, general fitness

`experience` (text) – beginner / intermediate / advanced

`height_cm` (int), weight_kg (float)

`equipment` (text[]) – e.g., ["dumbbells", "barbell"]

`lifestyle` (text) – injuries, constraints, schedule notes

`updated_at` (timestamptz)

## 3) Plan

`id` (uuid, PK)

`user_id` (uuid, FK => User.id)

`version` (int) – unique per user

`active` (bool, default true)

`created_at` (timestamptz)

## 4) Workout

`id` (uuid, PK)

`user_id` (uuid, FK => User.id)

`workout_date` (date)

`items` (jsonb) – array of {exercise, sets, reps, weight, notes}

`perceived_exertion` (int, optional)

`started_at` (timestamptz)

`finished_at` (timestamptz, nullable)

`notes` (text, optional)

`created_at` (timestamptz)


## 5) Badge

`id` (uuid, PK)

`code` (text, unique) – e.g., STREAK_7, HYDRATION_30

`name` (text)

`created_at` (timestamptz)

## 6) UserBadge (awards earned)

`id` (uuid, PK)

`user_id` (uuid, FK => User.id)

`badge_id` (uuid, FK => Badge.id)

`awarded_at` (timestamptz)

## 7) Streak

`id` (uuid, PK)

`user_id` (uuid, FK => User.id, unique)

`current_days` (int)

`longest_days` (int)

`last_active_date` (date)

`updated_at` (timestamptz)

## 8) HydrationLog

`id` (uuid, PK)

`user_id` (uuid, FK => User.id)

`log_date` (date)

`ml (int)

`created_at` (timestamptz)

## 9) WeightLog

`id` (uuid, PK)

`user_id` (uuid, FK => User.id)

`log_date` (date)

`weight_kg` (float)

`created_at` (timestamptz)


----
### Workouts vs Sessions 
A workout is basically a record of what exercises are being done, for example, a chest workout with sets, reps, and rest times. It shows what the user is supposed to do or has done. It’s more of a structured outline or log of training activities.

A session is the actual training event, and is when the user hits start and begins the workout in real time. It tracks when they trained, how long it lasted, and can include live data like heart rate, effort level, or AI feedback.

**Why We Need Sessions**

We need sessions because workouts alone don’t tell the full story. A workout just describes the exercises, but a session shows how that workout was actually performed.

**For example:**
- You might use the same workout plan multiple times, but each time becomes its own session.
- Sessions record performance, duration, and exertion, which helps the AI adjust future recommendations.
- They also let us handle activities that don’t come from a pre-set workout, like a stretching routine.
- And they make it possible to sync real-time data from wearables or sensors (for the future) 

- display erd's here 




# Class Diagrams
- display class diagrams here 