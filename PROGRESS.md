# Fuel Finder: Learning and Project Progress

This file tracks where we are. Update it at the end of each lesson.

## Where things are

| File | What's in it |
|---|---|
| **[PROGRESS.md](PROGRESS.md)** (this file) | Where you are, the roadmap, decisions and your scores |
| **[QUESTIONS.md](QUESTIONS.md)** | Your exercises: **the current one at the top**, finished ones (with reviews) below |
| **[LESSONS.md](LESSONS.md)** | The lesson notes, to read before each exercise |
| **[docs/interviews.md](docs/interviews.md)** | Your rider interviews and their reviews |
| **[docs/mvp-spec.md](docs/mvp-spec.md)** | The MVP spec |
| **[docs/data-model.md](docs/data-model.md)** | The database design: tables, columns and how they connect |
| **[docs/api.md](docs/api.md)** | The API contract: every request, who can send it, and every reply |

---

## Current position

- **Phase:** 2. System Architecture
- **Lesson:** 7. Sign-in and Permissions (Authentication and Authorization)
- **Status:** Exercise 6 reviewed (9/10). Data model and API docs assembled; Week 6 diagram made. Lesson 7 delivered (2026-12-18). **Next (you):** Exercise 7 in [QUESTIONS.md](QUESTIONS.md), then the Phase 2 assessment.
- **Small fix, when you have a minute:** 1b-1 should name keke and okada riders in Ughelli, and label the "6 out of 10" figure as a guess or drop it.
- **Code written so far:** none (on purpose)

---

## Roadmap

| # | Phase | Lessons | What you hand in |
|---|-------|---------|------------------|
| 1 | Discovery and product thinking | 1–3 | Discovery brief, user journeys, final MVP spec and metrics |
| 2 | System architecture | 4–7 | Architecture diagram, data model, REST API contract, auth design |
| 3 | Foundations build | 8–11 | Next.js + Supabase setup, schema migrations, seeded stations, first endpoints |
| 4 | Core MVP features | 12–17 | Nearby search (PostGIS), station profiles, reporting, confirm/dispute, freshness |
| 5 | Integrations | 18–21 | Maps and geolocation, handling API failures, rate limits, bulk station import |
| 6 | Trust and admin | 22–25 | Verification rules, reputation, moderation queue, abuse handling |
| 7 | AI where it earns its place | 26–29 | e.g. reading a photo of a price board into structured data, plus evals |
| 8 | Production engineering | 30–34 | Tests, logging, error tracking, CI/CD, deployment, monitoring |
| 9 | FDE simulation | 35+ | Live customer incidents, changing requirements, final interview and case study |

**Next up:** Lesson 2 maps user journeys from your chosen user's point of view. Lesson 3 turns them into a technical spec.

---

---

## Open questions

- ~~Which city and which area is the pilot?~~ **Ughelli, Delta State** (provisional)
- ~~Which single user do we build for first?~~ **Keke and okada riders** (provisional)
- Which fuel type(s) are in scope for the MVP? (Likely PMS/petrol only, since kekes and bikes run on it. Confirm in interviews.)
- ~~Is the core pain price, availability, or queue time?~~ **Availability first, then queue, then quality** (to confirm in interviews)
- Where does the first data come from (cold start)? Could a park chairman or a rider at each junction be the reporter?
- Do riders want fuel updates on WhatsApp? (2 of 2 use WhatsApp, but wanting updates there is untested; the concierge MVP would test it)

---

## Decisions log

| Date | Decision | Why |
|------|----------|-----|
| 2026-11-04 | No code until the MVP is defined and measurable | An FDE's first job is to understand the problem, not to type |
| 2026-11-06 | Pilot in Ughelli, Delta State (provisional) | Your local knowledge; a small town means a small station count, which a few contributors can cover |
| 2026-11-06 | Primary user: keke and okada riders (provisional) | Pain is daily, they're physically reachable at junctions and parks, unlike driver groups that may not exist locally |
| 2026-11-06 | Availability and queue come before price | Riders pass price rises on to passengers; running dry stops their income |
| 2026-11-06 | Pilot scope is about 20–30 stations in Ughelli | Your estimate; small enough for a few contributors to keep fresh |
| 2026-11-06 | Reporters are pseudonymous to other users but known to the system (proposed) | Protects riders from station retaliation while keeping abuse traceable |
| 2026-11-06 | Bad reports are hidden (soft delete with audit trail), never erased (proposed) | Nothing vanishes silently, but bad data stops misleading people |
| 2026-11-08 | MVP discovery is a list, not a map (proposed) | Lighter on cheap phones and data; riders already know their town. Location by chosen junction/area, not only GPS |
| 2026-11-08 | Alerts (SMS/WhatsApp) are a candidate feature, tested by hand first (proposed) | Proves riders want alerts before paying for SMS and building it (concierge MVP) |
| 2026-11-18 | First real interviews recorded (2 keke riders); simulated round 0 set aside | Real evidence replaces guesses, and it already contradicted round 0 on WhatsApp |
| 2026-11-18 | Fuel quality stays in scope as a signal (proposed) | Raised unprompted by a real rider |
| 2026-11-18 | MVP priority: availability, then quality, then price (proposed) | From both interviews and Exercise 2; quality still a one-rider signal |
| 2026-11-18 | Reports take a few taps, right after buying fuel or finding a station dry; every report shows its age (proposed) | Riders have one hand and seconds to spare; the moment of truth is arriving at the station |
| 2026-11-30 | Architecture: Next.js API routes between the app and Supabase (Postgres + Auth), with RLS on as a second defence | Business rules in one tested place; teaches backend; the same API can serve WhatsApp/SMS later |

---

## Assessments

### Phase 1 assessment: Problem Discovery and Product Thinking (mentor, 2026-11-20)

**Overall: 6/10. Pass, with clear areas to work on.** You turned a vague idea into a scoped MVP backed by real riders. Your strongest moments came from local knowledge and from finally talking to riders; your weakest from rushing, from contradictions, and from avoiding the uncomfortable parts.

| Area | Score | Evidence |
|---|---|---|
| Problem understanding | 7/10 | Switched the user to keke/okada riders with local evidence; spotted artificial scarcity before price rises, reliable stations far from town, and the jerrycan insight. Early problem statements were vague. |
| Business awareness | 7/10 | Saw that riders pass price rises to passengers (so availability beats price); identified the black-market cost. |
| Customer research | 5/10 | Real interviews in Pidgin are a big win. But only 2 riders, a week's delay, and simulated answers handed in first. |
| Communication | 5/10 | Improved a lot, but swings between rough drafts with typos and much more polished text. Several answers contradicted themselves (observation 3, S2 vs D2). |
| Independent problem-solving | 5/10 | Strong pushback on the first-user choice. But "nothing" when asked to challenge the plan, tasks deferred, and some reliance on tools for polish. |
| System design | 4/10 | Promising instincts: pseudonymous reporting, hide-not-erase, freshness reset by confirmation, "pending" on conflict. But you mixed up user input with system data, and chose GPS-only without fallbacks. |
| Technical implementation | Not yet assessed | Starts in Phase 3. |
| API integration | Not yet assessed | Phases 4–5. |
| Backend competence | Not yet assessed | Phases 2–4. |
| Database competence | Not yet assessed | Phase 2. |
| Debugging | Not yet assessed | Phases 4–8. |

#### Your three biggest weaknesses, and the practice for each

1. **Consistency.** Parts of your work contradict each other. *Practice:* before handing anything in, do a "consistency pass". Read it top to bottom once, asking only "does anything here disagree with something else?"
2. **Evidence discipline.** Numbers and claims appear without saying where they came from. *Practice:* every number gets a label: **(from interview)**, **(my observation)** or **(guess)**.
3. **Leaning into discomfort.** The interviews and "challenge the plan" were the hardest tasks, and the ones you delayed or skipped. These are the core of FDE work. *Practice:* interview 3 more riders over the next weeks, asking two new questions: *"How you find the second station?"* and *"How many times in a month you no see fuel?"*

#### What to carry into Phase 2

- Fix the 6 points in the Exercise 3 review. The spec becomes the blueprint for the database and API design.
- Keep your strength: you know Ughelli. That local knowledge is something no tool can give you.

---
