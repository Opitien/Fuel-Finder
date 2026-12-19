# Fuel Finder: MVP Spec

**Status:** v0.2 (2026-11-28). Exercise 3 decisions by you; the 6 review fixes were completed by the mentor at your request (bonus round).
**Owner:** you. **Reviewer:** mentor.

---

## 1. Problem

Keke and okada riders in Ughelli, Delta State, find fuel by word of mouth: asking other riders, phone calls, and asking anyone carrying a jerrycan. When their usual station is dry, they waste trips to other stations, burning fuel and losing passengers. When every station is dry, they fall back on roadside black-market sellers at a higher price.

**Evidence:** 2 real keke rider interviews (2026-11-18), plus your own observations from living in Ughelli. Small sample, so treat it as a strong hint, not proof.

## 2. Users and scope

| | |
|---|---|
| **Primary user** | Keke and okada riders in Ughelli |
| **Who reports** | The same riders, especially right after buying fuel |
| **Admin** | You (one person) |
| **Area** | Ughelli, about 20–30 filling stations |
| **Fuel type** | PMS (petrol) only |

## 3. What's in the MVP

| # | Feature | Why (evidence) |
|---|---|---|
| F1 | **Station list** for the rider's area, stations with fresh "fuel dey" reports first | Riders waste trips to dry stations (Rider 1, Rider 2) |
| F2 | **Report in a few taps** (no typing) | Riders have one hand and seconds to spare (Exercise 2) |
| F3 | **Confirm or dispute** an existing report | A wrong report must be easy to correct (moment of truth) |
| F4 | **Every report shows its age** ("25 mins ago") | Lets riders judge for themselves before riding over |
| F5 | **Minimal admin:** add/edit stations, hide bad reports (never erase) | Bad data must stop misleading people, with an audit trail |

## 4. What's NOT in the MVP

- Map view (a list is lighter on cheap phones and data)
- SMS or WhatsApp alerts (test by hand first: concierge MVP)
- Station owner accounts
- Analytics dashboards
- AI features
- Other fuel types (diesel, kerosene, gas)
- Payments

## 5. User stories

### S1: Finding a station with fuel

> **As a** keke rider in Ughelli who needs fuel,
> **I want to** see which stations were recently reported as having fuel,
> **so that** I don't waste trips to dry stations.

**Acceptance criteria:**

1. **Given** I open Fuel Finder, **when** the list loads, **then** stations reported "fuel dey" within the last 3 hours (D1) appear at the top.
2. Each station shows: availability, **how long ago** it was reported, and how many riders confirmed it.
3. A station with no report in the last 3 hours shows **"No recent info"**, never "No fuel".
4. The list loads in under 3 seconds on a slow mobile connection.

### S2: Reporting after buying fuel

> **As a** keke rider in Ughelli who has just bought fuel,
> **I want to** report the station's fuel availability, queue and price,
> **so that** other riders know what to expect before going there.

**Acceptance criteria:**

1. **Given** I'm at a station and tap **Report**, **when** my location is available, **then** the app suggests the nearest station, and I can confirm it with one tap or pick another from a list (D4).
2. **Given** the station is chosen, **when** I tap "Fuel dey" or "No fuel" (required), plus optional queue and price, **then** the report is sent in **at most 4 taps, with no typing** (D2).
3. **Given** I'm not signed in, **when** I tap Report, **then** I'm asked to sign in first, and my choices are kept, so I don't have to start again (D3).
4. **Given** there's no network at the pump, **when** I submit, **then** the report is saved on my phone and sent automatically when the network returns, keeping the time I actually reported it.

### S3: Correcting a wrong report at a dry station

> **As a** keke rider who arrives at a station recently reported as having fuel, but finds it dry,
> **I want to** mark that the station has no fuel,
> **so that** other riders don't waste trips to the same station.

**Acceptance criteria:**

1. **Given** a station shows "Fuel dey", **when** I open it and tap **"No fuel here"**, **then** a new "no fuel" report is created in at most 2 taps (signed in).
2. **Given** my "no fuel" report is newer than the "fuel dey" report by more than 30 minutes, **then** the station shows **"No fuel · just now"**, and the older report is kept in the station's history, not deleted (D5).
3. **Given** the two opposite reports are less than 30 minutes apart, **then** the station shows **"Conflicting reports, check before going"** until another rider confirms one of them (D5).

## 6. Decisions

| # | Decision | Choice | Why |
|---|---|---|---|
| D1 | After how many hours does a "fuel dey" report count as old? | **3 hours.** A confirmation from another rider resets the clock. | Fuel can run out within hours during shortages. 3 hours is a starting **guess**, to be tuned with pilot data. |
| D2 | What does a report contain? (rider taps only) | **Availability** (required: Fuel dey / No fuel). **Queue** (optional: Short / Long). **Price** (optional: pre-filled with the last reported price; one tap to keep it, number pad to change it). | Ordered by what riders said matters most: availability, then queue, then price. Everything else (who, when, which station, confirmations) is **recorded by the system**, not tapped by the rider. |
| D3 | Must riders sign in to **view**? To **report**? | Sign in to **report**, not to view. | Keeps access open while making every report accountable. |
| D4 | How does a rider set their location? | **GPS first, with a fallback.** If location is refused or inaccurate, the rider picks a junction or area from a list. When reporting, GPS only *suggests* the nearest station; the rider confirms it. | GPS is fastest, but permission can be refused, signals can be poor, and stations can sit close together. Ughelli riders navigate by junctions and landmarks. |
| D5 | Two riders disagree ("fuel dey" vs "no fuel"). What does the list show? | **The newer report wins** if they're more than 30 minutes apart. If they're **less than 30 minutes apart**, show "Conflicting reports" until another rider confirms one. | Fuel status really changes during the day: a station can run out or restock. A later report is usually an update, not a disagreement. 30 minutes is a **guess**. |

## 7. Non-functional requirements (how well, not what)

- Works on low-end Android phones over a slow, patchy mobile connection.
- Main list loads in under 3 seconds; the page stays light on data.
- Usable one-handed; big tap targets; readable in sunlight.
- Labels in plain English, with Pidgin where it helps ("Fuel dey", "No fuel").
- Reporters are **pseudonymous** to other users ("Rider #482") but known to the system.
- Reports are **hidden, never erased**; every hide records who, when and why.

## 8. Success metrics (4-week pilot)

All targets are **guesses** until the pilot gives us real numbers.

| Metric | How we measure it | Target |
|---|---|---|
| **Freshness:** % of stations with a report less than 3 hours old, 7am–9pm | Database query | 60% (guess) |
| **Weekly active reporters** | Distinct riders who reported that week | 30 riders (guess, ambitious after 2 interviews) |
| **Accuracy:** % of reports confirmed rather than disputed | Confirmations vs disputes | More than 70% (guess) |
| **Return use:** % of week-1 riders still active in week 3 | Sign-in / visit records | 30% (guess) |

## 9. Risks and open questions

| Risk | Assumption | What we'll do |
|---|---|---|
| Nobody reports, so data goes stale | A2 | Seed early reporters in person at junctions; watch the weekly-reporters metric |
| Fake or wrong reports | A6 | Confirm/dispute, report age, pseudonymous accounts, admin hide |
| Riders can't afford fuel, so finding it doesn't help | A9 | Keep asking in interviews; it's out of MVP scope |
| Fuel quality is a one-rider signal | A7 | Interview more riders before building a quality feature |
| Riders may want updates on WhatsApp rather than a web app | A5 | Concierge test after the MVP |

## 10. How this becomes software (preview of Phase 2)

- **Nouns become data (database tables):** Station, Report, Rider, Confirmation.
- **Actions become API endpoints:** list stations, create a report, confirm or dispute a report, hide a report.
- **Acceptance criteria become tests:** each "Given / when / then" is something we'll check automatically.
