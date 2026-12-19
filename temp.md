Welcome. I'm going to be your senior FDE for this project. My first rule: **nobody writes code until we can say who we're helping, with what, and how we'll know it worked.** That's what this session is for.

I've created [PROGRESS.md](PROGRESS.md) as our running record: where we are, decisions made, open questions and assessments. I'll update it after every lesson.

---

# Lesson 1: Understanding the Business Problem and Thinking Like an FDE

## 1.1 What an FDE actually does

A Forward Deployed Engineer sits between a customer's messy reality and a working system. Most engineers get a ticket that says *"build a price list page."* An FDE gets *"our drivers keep wasting time looking for fuel"* and has to work out what to build.

The core skill is **separating the stated problem from the real problem.**

| What people say | What might actually be true |
|---|---|
| "I want to find cheap fuel" | "I want to avoid queuing for 2 hours" |
| "Prices are too high" | "I don't know if this price is fair, so I feel cheated" |
| "I need fuel near me" | "I need fuel *on my route*, and I'm already low" |
| "Show me which stations have fuel" | "Show me which stations will sell to me *in a jerrycan*" |

Each row leads to a different product. Pick the wrong row and you can build a great app nobody needs.

**Why this matters in real jobs:** FDE projects rarely fail because the code was bad. They fail because the team built the wrong thing well. The cheapest bug to fix is one found before any code exists.

---

## 1.2 Discovery session: the problem as stated

> *Fuel consumers struggle to find nearby filling stations with competitive prices and reliable availability.*

Let me take this sentence apart the way I would in a customer meeting. Every word is hiding an assumption.

- **"Fuel consumers"**: Who exactly? A car owner in Lekki, a keke rider in Onitsha, a danfo driver, a Bolt driver, a household buying petrol for a generator, and a logistics fleet manager all buy fuel. Their needs differ a lot.
- **"Fuel"**: PMS (petrol)? AGO (diesel)? DPK (kerosene)? CNG? Each has different buyers, stations and price behaviour.
- **"Nearby"**: Near where they are, or near where they're going? With half a tank, 5 km is fine. On reserve, 5 km might be too far.
- **"Competitive prices"**: How much does the price gap between stations actually matter? If two stations 2 km apart differ by ₦30/litre, a 40-litre fill-up saves ₦1,200. Is that worth a detour? For a car owner, maybe not. For a fleet of 50 trucks, absolutely.
- **"Reliable availability"**: In normal times most stations have fuel. In a scarcity, availability is the only thing that matters and price comes second. **So the core pain may change with market conditions.** That's a big design insight: the product must be useful in both states, or it'll be abandoned in one of them.
- **"Struggle to identify"**: What do people do today? Ask friends, check WhatsApp groups, drive around, follow the queue, go to "their" station. **Your real competitor is the current workaround, not another app.**

### Nigerian context you must account for

Prices have moved repeatedly since the subsidy removal in May 2023, and supply changes as new refining capacity and import patterns shift. That means:

1. **Prices go stale fast.** A report that's 6 hours old may be wrong. A 3-day-old one is almost certainly wrong. *Freshness isn't optional. It's the product.*
2. **Prices differ by brand and area.** NNPC retail, major marketers and independents often price differently, even on the same street.
3. **Trust is low.** People suspect pump under-dispensing, surprise price hikes and "no fuel" stations that sell to black-market buyers. Your platform is entering a low-trust environment.
4. **Devices and networks are constrained.** Many users have mid-range Android phones, expensive data and patchy connectivity. A heavy map-first web app may fail exactly when it's needed.
5. **Addresses are weak.** People navigate by landmarks ("after the Total by the second roundabout"). Google's station data in Nigeria may be incomplete or wrong.

---

## 1.3 Who are the users?

There are at least three sides to this system, and new builders usually only see the first.

```
              ┌──────────────────────┐
              │   SEEKERS            │  "Where should I buy fuel right now?"
              │   (consume data)     │
              └─────────┬────────────┘
                        │ read
                        ▼
┌──────────────┐   ┌──────────┐   ┌────────────────────┐
│ CONTRIBUTORS │──▶│ PLATFORM │◀──│ ADMINS/MODERATORS  │
│ (report data)│   │          │   │ (verify, fix,      │
└──────────────┘   └──────────┘   │  remove abuse)     │
       ▲                ▲         └────────────────────┘
       │                │
       │         ┌──────┴───────────┐
       └─────────│ STATION OWNERS   │  (later: claim profile,
                 │ (maybe, later)   │   post official prices)
                 └──────────────────┘
```

Here's the uncomfortable truth: **seekers and contributors are often the same person, but their motives differ.** Everyone wants to *read* fresh prices. Almost nobody wants to *write* them. This is the **cold-start problem**, and it's the biggest risk to this product. It's bigger than any technical risk.

### Candidate primary users (we'll pick ONE for the MVP)

| User | Pain intensity | How often they buy | Would they report? | Reachability |
|---|---|---|---|---|
| Private car owner | Medium | Weekly | Low | Hard (scattered) |
| Ride-hailing driver (Bolt/Uber/inDrive) | **High**: fuel is their main cost | Daily | **Medium-high**, since drivers share info already | **Easy**: driver WhatsApp groups and hubs |
| Okada/keke rider | High | Daily | Medium | Medium (via unions/parks) |
| Fleet/logistics manager | High, and they pay | Daily, at volume | They'd *pay* for data | B2B sales cycle |
| Generator household | Medium, spikes in scarcity | Weekly | Low | Hard |

I have a hypothesis, but I want you to argue with it in the exercise: **ride-hailing drivers in one city area are the best first user.** They feel the pain daily, already share fuel information informally, are reachable through existing groups, and are in a position to report as they drive.

---

## 1.4 Assumptions we must test

An assumption is something the product needs to be true that we haven't checked. FDEs write these down and rank them by **risk × uncertainty**.

| # | Assumption | If it's wrong… | How we could test it cheaply |
|---|---|---|---|
| A1 | Price differences between nearby stations are big enough to change behaviour | Price comparison is pointless; pivot to availability/queues | Visit or call 10 stations in one area on the same day and record prices |
| A2 | Enough people will report prices for free | Data goes stale and the app dies | Post in one driver WhatsApp group and count how many replies you get |
| A3 | Users will trust crowd-sourced data | They'll ignore it | Ask 5 drivers: "Would you drive to a station because a stranger said it had fuel?" |
| A4 | A list of stations with locations exists or can be built | No base data to attach reports to | Check OpenStreetMap / Google Places coverage for your chosen area |
| A5 | Users want a web app rather than a WhatsApp bot or USSD | Wrong channel, low adoption | Ask users how they get fuel info today |
| A6 | Stations won't game the system with fake low prices | Bad data destroys trust | Design for it: verification, reputation, freshness decay |

Look at A5. A real FDE has to be willing to say *"maybe this shouldn't be a web app."* We'll still build one, since that's the learning vehicle and a web app can later sit behind a WhatsApp bot, but you should know the trade-off you're making.

---

## 1.5 A draft MVP (a hypothesis, not a decision)

An MVP is **the smallest thing that tests your riskiest assumption with real users.** It is not "version 1 with fewer features."

**Draft MVP scope:**

- ✅ One pilot area (one city zone with ~30–80 stations)
- ✅ One fuel type (PMS/petrol)
- ✅ Map/list of nearby stations, sorted by distance
- ✅ Each station shows its latest reported price and availability, **with "reported X mins ago by Y"**
- ✅ Signed-in users can submit a report (price, available yes/no, queue length)
- ✅ Other users can **confirm** or **dispute** a report
- ✅ Reports fade with age: fresh, ageing, then stale/hidden
- ✅ Minimal admin: view and remove bad reports, add or edit stations

**Explicitly out of MVP:** notifications, station-owner accounts, analytics dashboards, multiple fuel types, AI features, payments, route planning.

### Draft success criteria (measurable)

| Metric | Why it matters | Draft target (4-week pilot) |
|---|---|---|
| **Coverage**: % of pilot stations with a report less than 6h old during 7am–9pm | Is the data fresh enough to be useful? | ≥ 50% |
| **Weekly active contributors** | Is the cold-start problem being solved? | ≥ 30 |
| **Report accuracy**: % of reports confirmed rather than disputed | Can people trust it? | ≥ 80% |
| **Return usage**: % of week-1 users active in week 3 | Is it actually useful? | ≥ 25% |

These numbers are guesses. Part of an FDE's job is to say *"this is a guess, and here's how we'll learn the real number."*

---

## 1.6 How an experienced FDE would approach this (the mindset)

1. **Go to the problem.** Ten minutes at a filling station during rush hour beats ten hours of reading.
2. **Ask about the past, not the future.** "When did you last struggle to find fuel? What did you do?" gives real data. "Would you use an app that…?" gives polite lies.
3. **Find the workaround.** If people already solve this with a WhatsApp group, that group is your competitor, your distribution channel and your research subject.
4. **Name the riskiest assumption and test it first.** Here that's probably A2 (will anyone report?), not "can I build a map?"
5. **Write it down.** Decisions, reasons and open questions all go in writing. Customers forget what they asked for, and so do engineers.

---

## 🛠 Exercise 1: Write a discovery brief

Reply with your answers (bullet points are fine). Don't aim for perfect; aim for honest and specific. I'll review it the way I'd review a junior FDE's first customer write-up.

**Part A: Your context**
1. Which city and area would you pilot in, and why there?
2. Do you personally buy fuel? Describe the last time finding fuel was annoying: what happened and what you did.

**Part B: Choose and defend**
3. Pick **one** primary user for the MVP. Do you agree with my ride-hailing driver hypothesis? If you disagree, make the case for your choice.
4. For that user, is the core pain **price**, **availability**, or **queue time**? Explain why.

**Part C: Problem statement**
5. Rewrite the problem statement in one or two sentences using this template:
   > *[Specific user] in [specific place] struggles to [specific job] because [root cause], which costs them [measurable cost]. Today they [current workaround], which fails because [reason].*

**Part D: Assumptions**
6. Which assumption from 1.4 is the riskiest, and why? Add **one new assumption** I missed.
7. Propose **one cheap real-world test** you could run this week without writing code.

**Part E: Challenge me**
8. Name one thing in my draft MVP you'd cut, or one thing you'd add, and justify it.

**Optional, but this is what a real FDE would do:** before you reply, ask 2–3 drivers or fuel buyers you know: *"When did you last struggle to find fuel, and what did you do?"* Bring their actual words back. Real quotes beat any amount of my theorising.

---

## The roadmap ahead

Here's the full plan, also saved in [PROGRESS.md](PROGRESS.md):

| Phase | Lessons | What you'll build or produce |
|---|---|---|
| 1. Discovery and product thinking | 1–3 | Discovery brief, user journeys, final MVP spec and metrics |
| 2. System architecture | 4–7 | Architecture diagram, data model, REST API contract, auth design |
| 3. Foundations build | 8–11 | Next.js + Supabase setup, schema migrations, seeded stations, first endpoints |
| 4. Core MVP features | 12–17 | Nearby search (PostGIS), station profiles, reporting, confirm/dispute, freshness |
| 5. Integrations | 18–21 | Maps and geolocation, handling API failures, rate limits, bulk station import |
| 6. Trust and admin | 22–25 | Verification rules, reputation, moderation queue, abuse handling |
| 7. AI where it earns its place | 26–29 | e.g. reading a photo of a price board into structured data, plus evals |
| 8. Production engineering | 30–34 | Tests, logging, error tracking, CI/CD, deployment, monitoring |
| 9. FDE simulation | 35+ | Live customer incidents, changing requirements, final interview and case study |

**What's next:** Lesson 2 maps user journeys from your chosen user's point of view, and Lesson 3 turns them into a technical spec. That's where your React instincts start meeting backend design. Send your Exercise 1 answers when you're ready.