# Week 3 — October 20th - October 26th 

## Overview
 
> This week we focused on setting up Supabase auth, connecting the Express API to the frontend, and writing initial Playwright tests.

---

## Work Completed

| Area | Description | PR / Commit | Member |
|------|--------------|--------------|-----------|
| Frontend (Next.js) | Integrated Supabase email auth | commit |
| Backend (Express) | Added `/api/plans/generate` route | commit |
| Tests | Added Playwright E2E tests for plan generation | commit |
| Docs | Updated root `README.md` with setup guide | commit |
| User Stories | Added alternative user stories | no commit | Calvin |

---

## Technical Decisions

- We Decided to use **Supabase** for authentication instead of custom JWT.
- Split the backend into `/services/api` and `/services/ai-orchestrator`.
---

## Refactoring / Improvements

- Restructured folder layout for clarity.
- Added `.env.example` for environment variables.


---

## Issues / Blockers

| Issue | Description | Status |
|--------|--------------|---------|
| Supabase redirect URI | Auth callback failed locally | Fixed |
| Playwright test timeout | E2E flakiness on slow network | Investigating |

---

## Next Week’s Focus
Outline planned goals or milestones for the coming week.

- [ ] Finish linking Express API to frontend calls.
- [ ] Create ERD diagrams for shaping the data 

---

## Learning / Notes

- [Onboarding Research](https://amalgama.co/the-psychology-behind-fitness-apps-onboarding/)
- [Supabase Auth Docs](https://supabase.com/docs/guides/auth)
- [Express Routing Best Practices](https://expressjs.com/en/guide/routing.html)
- [Playwright Testing Guide](https://playwright.dev/docs/test-intro)

---

## Reflections / Takeaways  
> The integration between Next.js and Express went smoothly after resolving CORS issues. Next week, focus will shift to adding better error handling and improving test coverage.
