# Fuel Finder: Lesson Notes

Read the lesson before doing its exercise in [QUESTIONS.md](QUESTIONS.md).


## Lesson 1: Understanding the Business Problem and Thinking Like an FDE

> **Rule:** nobody writes code until we can say who we're helping, with what, and how we'll know it worked.

### 1.1 What an FDE actually does

A Forward Deployed Engineer sits between a customer's messy reality and a working system. Most engineers get a ticket that says *"build a price list page."* An FDE gets *"our drivers keep wasting time looking for fuel"* and has to work out what to build.

The core skill is **separating the stated problem from the real problem.**

| What people say | What might actually be true |
|---|---|
| "I want to find cheap fuel" | "I want to avoid queuing for 2 hours" |
| "Prices are too high" | "I don't know if this price is fair, so I feel cheated" |
| "I need fuel near me" | "I need fuel *on my route*, and I'm already low" |
| "Show me which stations have fuel" | "Show me which stations will sell to me *in a jerrycan*" |

Each row leads to a different product. Pick the wrong row and you can build a great app nobody needs.

**Why it matters:** FDE projects rarely fail because the code was bad. They fail because the team built the wrong thing well. The cheapest bug to fix is one found before any code exists.

### 1.2 Discovery: taking the problem statement apart

> *Fuel consumers struggle to find nearby filling stations with competitive prices and reliable availability.*

Every word hides an assumption:

- **"Fuel consumers":** Who exactly? A car owner in Lekki, a keke rider in Onitsha, a danfo driver, a Bolt driver, a household buying petrol for a generator, and a logistics fleet manager all buy fuel. Their needs differ a lot.
- **"Fuel":** PMS (petrol)? AGO (diesel)? DPK (kerosene)? CNG? Each has different buyers, stations and price behaviour.
- **"Nearby":** Near where they are, or near where they're going? With half a tank, 5 km is fine. On reserve, 5 km might be too far.
- **"Competitive prices":** How much does the price gap between stations actually matter? If two stations 2 km apart differ by ₦30/litre, a 40-litre fill-up saves ₦1,200. Is that worth a detour? For a car owner, maybe not. For a fleet of 50 trucks, absolutely.
- **"Reliable availability":** In normal times most stations have fuel. In a scarcity, availability is the only thing that matters and price comes second. **So the core pain may change with market conditions.** The product must be useful in both states, or it'll be abandoned in one of them.
- **"Struggle to identify":** What do people do today? Ask friends, check WhatsApp groups, drive around, follow the queue, go to "their" station. **Your real competitor is the current workaround, not another app.**

#### Nigerian context to account for

Prices have moved repeatedly since the subsidy removal in May 2023, and supply changes as new refining capacity and import patterns shift. That means:

1. **Prices go stale fast.** A report that's 6 hours old may be wrong. A 3-day-old one is almost certainly wrong. *Freshness isn't optional. It's the product.*
2. **Prices differ by brand and area.** NNPC retail, major marketers and independents often price differently, even on the same street.
3. **Trust is low.** People suspect pump under-dispensing, surprise price hikes and "no fuel" stations that sell to black-market buyers. The platform is entering a low-trust environment.
4. **Devices and networks are constrained.** Many users have mid-range Android phones, expensive data and patchy connectivity. A heavy map-first web app may fail exactly when it's needed.
5. **Addresses are weak.** People navigate by landmarks ("after the Total by the second roundabout"). Google's station data in Nigeria may be incomplete or wrong.

### 1.3 Who are the users?

There are at least three sides to this system. New builders usually only see the first.

```text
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

**The uncomfortable truth:** seekers and contributors are often the same person, but their motives differ. Everyone wants to *read* fresh prices. Almost nobody wants to *write* them. This is the **cold-start problem**, and it's the biggest risk to this product, bigger than any technical risk.

#### Candidate primary users (pick ONE for the MVP)

| User | Pain intensity | How often they buy | Would they report? | Reachability |
|---|---|---|---|---|
| Private car owner | Medium | Weekly | Low | Hard (scattered) |
| Ride-hailing driver (Bolt/Uber/inDrive) | **High**: fuel is their main cost | Daily | **Medium-high**, since drivers share info already | **Easy**: driver WhatsApp groups and hubs |
| Okada/keke rider | High | Daily | Medium | Medium (via unions/parks) |
| Fleet/logistics manager | High, and they pay | Daily, at volume | They'd *pay* for data | B2B sales cycle |
| Generator household | Medium, spikes in scarcity | Weekly | Low | Hard |

**Mentor's hypothesis (argue with it in Exercise 1):** ride-hailing drivers in one city area are the best first user. They feel the pain daily, already share fuel information informally, are reachable through existing groups, and are in a position to report as they drive.

### 1.4 Assumptions we must test

An assumption is something the product needs to be true that we haven't checked. FDEs write these down and rank them by **risk × uncertainty**.

| # | Assumption | If it's wrong… | How to test it cheaply |
|---|---|---|---|
| A1 | Price differences between nearby stations are big enough to change behaviour | Price comparison is pointless; pivot to availability/queues | Visit or call 10 stations in one area on the same day and record prices |
| A2 | Enough people will report prices for free | Data goes stale and the app dies | Post in one driver WhatsApp group and count how many replies you get |
| A3 | Users will trust crowd-sourced data | They'll ignore it | Ask 5 drivers: "Would you drive to a station because a stranger said it had fuel?" |
| A4 | A list of stations with locations exists or can be built | No base data to attach reports to | Check OpenStreetMap / Google Places coverage for the chosen area |
| A5 | Users want a web app rather than a WhatsApp bot or USSD | Wrong channel, low adoption | Ask users how they get fuel info today |
| A6 | Stations won't game the system with fake low prices | Bad data destroys trust | Design for it: verification, reputation, freshness decay |

**About A5:** a real FDE must be willing to say *"maybe this shouldn't be a web app."* We'll still build one, since it's the learning vehicle and a web app's backend can later sit behind a WhatsApp bot. Just know the trade-off you're making.

### 1.5 Draft MVP (a hypothesis, not a decision)

An MVP is **the smallest thing that tests your riskiest assumption with real users.** It is not "version 1 with fewer features."

**In scope:**

- One pilot area (one city zone with ~30–80 stations)
- One fuel type (PMS/petrol)
- Map/list of nearby stations, sorted by distance
- Each station shows its latest reported price and availability, **with "reported X mins ago by Y"**
- Signed-in users can submit a report (price, available yes/no, queue length)
- Other users can **confirm** or **dispute** a report
- Reports fade with age: fresh, then ageing, then stale/hidden
- Minimal admin: view and remove bad reports, add or edit stations

**Out of scope for the MVP:** notifications, station-owner accounts, analytics dashboards, multiple fuel types, AI features, payments, route planning.

#### Draft success criteria (measurable)

| Metric | Why it matters | Draft target (4-week pilot) |
|---|---|---|
| **Coverage**: % of pilot stations with a report less than 6h old during 7am–9pm | Is the data fresh enough to be useful? | ≥ 50% |
| **Weekly active contributors** | Is the cold-start problem being solved? | ≥ 30 |
| **Report accuracy**: % of reports confirmed rather than disputed | Can people trust it? | ≥ 80% |
| **Return usage**: % of week-1 users active in week 3 | Is it actually useful? | ≥ 25% |

These numbers are guesses. Part of an FDE's job is to say *"this is a guess, and here's how we'll learn the real number."*

### 1.6 How an experienced FDE approaches this (the mindset)

1. **Go to the problem.** Ten minutes at a filling station during rush hour beats ten hours of reading.
2. **Ask about the past, not the future.** "When did you last struggle to find fuel? What did you do?" gives real data. "Would you use an app that…?" gives polite lies.
3. **Find the workaround.** If people already solve this with a WhatsApp group, that group is your competitor, your distribution channel and your research subject.
4. **Name the riskiest assumption and test it first.** Here that's probably A2 (will anyone report?), not "can I build a map?"
5. **Write it down.** Decisions, reasons and open questions all go in writing. Customers forget what they asked for, and so do engineers.

### Key takeaways

- The stated problem is rarely the real problem. Dig until you find the actual job the user is trying to do.
- In this product, **freshness and trust are the product**, not the map.
- The cold-start problem (who reports?) is the biggest risk, not the tech.
- An MVP tests your riskiest assumption. It isn't a smaller version 1.
- Every target is a guess until real users prove it.




## Lesson 2: User Journeys, Seeing the Problem Through the Rider's Day

### 2.1 What a user journey is

A user journey is a step-by-step story of how a specific user gets a job done, in their real world: what they **do**, what they **think and feel**, and **where it hurts** at each step. There are two versions:

- **As-is:** how it happens today, without our product.
- **To-be:** how it would happen with our product.

### 2.2 Why FDEs use them

- **They bridge interviews and specs.** Each step of the to-be journey becomes a screen, an API call or a piece of data in Lesson 3.
- **They show context.** Where is the user? What's in their hands? How much time and network do they have? A rider on a moving keke can't fill in a long form.
- **They find the "moment of truth":** the single step where the product wins or loses the user.
- **They give you a shared language** with non-technical stakeholders. Anyone can read a journey.

### 2.3 The format

| Stage | What they do | What they think/feel | Pain | Opportunity |
|---|---|---|---|---|

### 2.4 Worked example: Rider 1's as-is journey (from your real interview)

| Stage | What they do | Think/feel | Pain | Opportunity |
|---|---|---|---|---|
| 1. Tank low *(inferred)* | Checks the gauge between passengers | "I need fuel before the next trip" | — | — |
| 2. First station | Goes to a station | Hopeful | Station is dry | Know before going |
| 3. Second station | Goes to another station | Frustrated, burning the little fuel left | Dry too: two wasted trips | See which stations have fuel *now* |
| 4. Ask around | Asks keke riders; someone calls him | Depends on who he reaches | Information is slow and patchy | Fresh reports shared by riders |
| 5. Fallback | Buys from a roadside black-market seller | "I no get choice" | High price, unknown quality | Show the nearest real station, even if far |
| 6. Back to work *(inferred)* | Lost time and money | Annoyed | Lost trips and earnings | — |

Steps 2–5 come from his words. Steps 1 and 6 are my inference, and they're **marked as inferred**. A good FDE always shows which is which.

### 2.5 The three journeys this product needs

1. **Seeker:** "I need fuel now."
2. **Contributor:** "I just bought fuel." Rider 2 gave us the key insight here: he asks anyone carrying a jerrycan. **The person who just left the pump knows the freshest truth**, so the best moment to capture a report is right after buying fuel.
3. **Admin:** checks and fixes bad data. We'll do this one later.

### 2.6 Common mistakes

- **Writing the journey around the app** ("user opens app, taps search"). The as-is journey has no app. Even the to-be journey should start in the rider's world ("tank is low"), not on a screen.
- **Only the happy path.** What if the station marked "fuel dey" is dry when he arrives? That's where trust is won or lost.
- **Inventing steps without marking them** as inferred.
- **Ignoring context:** one hand on the handlebar, sun on the screen, weak network, 30 seconds between passengers.

### Key takeaways

- A journey describes the user's world first, and the product second.
- The unhappy path tells you more than the happy path.
- The contributor's moment (right after buying fuel) matters as much as the seeker's moment.
- Every step must trace back to evidence, or be marked as a guess.

## Lesson 3: From Research to an MVP Spec

### 3.1 What a spec is, and why FDEs write one

A **spec** (specification) is a short document that says **what we'll build, for whom, what we won't build, and how we'll know it worked**. It's a contract between the customer, the product and the engineers.

FDEs write specs because:

- **The customer agrees before you build.** Changing a sentence is free; changing code costs days.
- **It stops scope creep.** When someone asks "can we add a map?", the "not in the MVP" list answers for you.
- **It makes "done" testable.** Without acceptance criteria, "done" is an opinion.

Our spec lives in [docs/mvp-spec.md](docs/mvp-spec.md).

### 3.2 The parts of a lean spec

| Part | Question it answers |
|---|---|
| Problem | What hurts, for whom, and what's the evidence? |
| Users and scope | Who exactly, where, which fuel? |
| In / not in the MVP | What we build now, and what we deliberately leave out |
| User stories + acceptance criteria | What the user can do, and how we check it works |
| Decisions | The trade-offs we made, and why |
| Non-functional requirements | How *well* it must work (speed, devices, network) |
| Success metrics | How we'll know it worked, in numbers |
| Risks | What could kill it, and what we'll do about it |

### 3.3 User stories and acceptance criteria

A **user story** describes a need from the user's side:

> **As a** [specific user], **I want to** [action], **so that** [benefit].

**Acceptance criteria** say exactly when the story is done, often in **Given / When / Then** form:

> **Given** [the situation], **when** [the user does something], **then** [what must happen].

Good criteria are **testable**: someone else could check them and agree on pass or fail.

| ❌ Vague | ✅ Testable |
|---|---|
| "The list is fast" | "The list loads in under 3 seconds on a slow mobile connection" |
| "Reports are recent" | "Reports older than D1 hours show as *No recent info*" |
| "Easy to report" | "A report takes at most 3 taps and no typing" |

See story **S1** in the spec for a full worked example.

### 3.4 Functional vs non-functional requirements

- **Functional:** *what* the product does ("a rider can report fuel availability").
- **Non-functional:** *how well* it does it ("works on a slow connection", "loads in 3 seconds", "reporters are pseudonymous").

New engineers forget the second kind. In Ughelli, non-functional requirements (cheap phones, patchy network, sunlight, one hand) may decide whether riders use the product at all.

### 3.5 Decisions are trade-offs

Every decision gives something up. FDEs write down the choice **and the reason**, so that later nobody asks "why did we do it this way?".

Example: *"Must riders sign in to view stations?"*

- **Yes:** we know who's using it, but every extra step loses riders.
- **No:** easy to start, but we can't measure return use as well.

There's no perfect answer, only a reasoned one.

### 3.6 From spec to software (preview of Phase 2)

- **Nouns become data:** Station, Report, Rider, Confirmation become database tables.
- **Actions become API endpoints:** "list stations" or "create a report" become requests the app sends to the server.
- **Acceptance criteria become tests:** each Given/When/Then becomes an automated check.

That's why the spec comes first. It's the blueprint for everything in Phases 2–4.

### 3.7 Common mistakes

- **Vague criteria** ("fast", "user-friendly", "secure").
- **No "not in the MVP" list**, so everything creeps in.
- **Metrics you can't actually measure.**
- **Writing the solution instead of the need** ("I want a map" instead of "I want to know which stations have fuel").
- **Decisions without reasons.**

### Key takeaways

- A spec turns research into a contract that everyone can check.
- User stories describe needs; acceptance criteria make them testable.
- Non-functional requirements matter as much as features, especially in Ughelli.
- Every decision is a trade-off: write down the reason.

## Lesson 4: How the Pieces Talk: Client, Server and Database

*Phase 2: System Architecture begins.*

### 4.1 The three layers

As a React developer you've built the first layer many times. Fuel Finder needs three:

```text
┌──────────────────────┐   HTTPS request    ┌──────────────────────┐   SQL query   ┌──────────────────────┐
│  1. CLIENT           │ ─────────────────▶ │  2. SERVER (API)     │ ────────────▶ │  3. DATABASE         │
│  Rider's phone       │                    │  Next.js route       │               │  PostgreSQL          │
│  (React / Next.js    │ ◀───────────────── │  handlers            │ ◀──────────── │  (on Supabase)       │
│   pages in browser)  │   JSON response    │  /api/...            │   rows        │                      │
└──────────────────────┘                    └──────────┬───────────┘               └──────────────────────┘
                                                       │ checks "who is this?"
                                                       ▼
                                            ┌──────────────────────┐
                                            │  4. AUTH             │
                                            │  Supabase Auth       │
                                            └──────────────────────┘
```

| Layer | Job | Trust level |
|---|---|---|
| **Client** (the rider's browser) | Show the list, collect taps, send requests | **Never trusted.** Anyone can change what their browser sends. |
| **Server** (Next.js API routes) | Check who's asking, validate input, apply business rules (3 hours, 30 minutes), talk to the database | Trusted. You control it. |
| **Database** (PostgreSQL) | Store stations, reports, riders and confirmations permanently | Trusted, and protected from direct public access |
| **Auth** (Supabase Auth) | Sign riders in and prove who they are on every request | Trusted service |

### 4.2 The most important rule: never trust the client

Everything the browser sends can be faked. A rider, or an attacker, can skip your nice buttons and send a request directly, for example with a tool like `curl`:

```text
POST /api/reports
{ "stationId": "st_12", "availability": "fuel_dey" }
```

So **every rule that matters must be checked on the server**: is this person signed in? Is "availability" one of the allowed values? Does the station exist? The client can check too, for a faster experience, but the server is the one that decides.

### 4.3 What a request and response actually look like

**Reading the list (S1):**

```text
GET /api/stations?area=otovwodo
```

```json
{
  "stations": [
    {
      "id": "st_12",
      "name": "Rainoil, Isoko Road",
      "status": "fuel_dey",
      "reportedAt": "2026-11-30T09:40:00Z",
      "minutesAgo": 25,
      "confirmations": 3
    },
    {
      "id": "st_07",
      "name": "NNPC, Market Road",
      "status": "no_recent_info",
      "reportedAt": null,
      "minutesAgo": null,
      "confirmations": 0
    }
  ]
}
```

**Sending a report (S2):**

```text
POST /api/reports
Authorization: Bearer <the rider's sign-in token>
{ "stationId": "st_12", "availability": "fuel_dey", "queue": "short" }
```

Possible answers, each with a **status code**:

| Code | Meaning | When |
|---|---|---|
| `201 Created` | Report saved | Everything was valid |
| `400 Bad Request` | Your input is wrong | e.g. availability = "maybe" |
| `401 Unauthorized` | We don't know who you are | Not signed in, or the token expired |
| `404 Not Found` | That station doesn't exist | Wrong stationId |
| `500 Internal Server Error` | Our fault | e.g. the database is down |

Notice what the rider **doesn't** send: who they are (the token proves it) and the time (the server records it). That's B-2 in action.

### 4.4 An architecture decision: why have our own API layer?

Supabase lets a browser talk to the database directly, protected by database rules called **Row Level Security (RLS)**. That's a real, popular option. We'll still put Next.js API routes in the middle, because:

- **Business rules in one place.** The 3-hour and 30-minute rules live in server code you can read and test.
- **Learning goal.** You're here to learn backend engineering; the API layer is where it happens.
- **Flexibility later.** A WhatsApp bot or SMS gateway could call the same API.

The trade-off: more code to write and maintain. We'll still turn on RLS as a second line of defence. FDEs write this kind of decision down, so that nobody asks later "why didn't you just call Supabase directly?"

### 4.5 What can go wrong, and where an FDE looks first

| Symptom | Likely layer | First place to look |
|---|---|---|
| Spinner never stops | Client or network | Browser DevTools → **Network** tab: did the request go out? What came back? |
| "401" on every report | Auth | Is the token sent? Has it expired? |
| "500" errors | Server or database | Server logs (Vercel logs), then database status |
| List shows "fuel dey" for a dry station | Business rules or data | The stored reports and their timestamps |

**The FDE habit:** follow the request layer by layer, client → server → database, and find the first layer where it goes wrong. Don't guess, and don't rewrite code before you know which layer is broken.

### Key takeaways

- Three layers: client (untrusted), server (decides), database (remembers), plus auth (who are you?).
- Never trust the client. Every important rule is checked on the server.
- Requests and responses are just structured text (JSON) with status codes.
- Debug by following the request layer by layer.

---

## Lesson 5: Designing the Database

### 5.1 What a data model is

A **data model** decides how information is stored: which **tables** exist, which **columns** each table has, and how tables **connect**. It's the hardest part of a system to change later. Once real riders have sent thousands of reports, reshaping the tables is slow and risky. That's why we design it on paper first.

Remember from the spec: **nouns become tables**. Fuel Finder's nouns are Station, Rider, Report and Confirmation.

### 5.2 Tables, rows and columns

A table is like a spreadsheet:

- **Columns** say what we store (name, area, time…).
- **Rows** are the actual things (one row per station).
- Each column has a **type**, which says what kind of value is allowed.

The PostgreSQL types we'll use most:

| Type | Holds | Example |
|---|---|---|
| `uuid` | A long unique id | `3f2a9c1e-…` |
| `text` | Words | `Rainoil, Isoko Road` |
| `integer` / `numeric` | Numbers (numeric for money) | `950` |
| `boolean` | Yes / no | `true` |
| `timestamptz` | A moment in time, with time zone | `2026-12-08 09:40:00+00` |
| `double precision` | Decimal numbers | `5.4921` (latitude) |

**Always store times in UTC** (`timestamptz`) and convert to Nigerian time (WAT, UTC+1) only when showing them. Mixing time zones is one of the most common bugs in real systems, and our whole product depends on time.

### 5.3 Worked example: the `stations` table

| Column | Type | Required? | Why |
|---|---|---|---|
| id | uuid | yes | Unique id for each station (the **primary key**) |
| name | text | yes | "Rainoil, Isoko Road" |
| brand | text | no | NNPC, Rainoil, independent… |
| area | text | yes | Junction or area, for riders without GPS (D4) |
| landmark | text | no | "After the second roundabout", how Ughelli gives directions |
| latitude | double precision | yes | GPS position |
| longitude | double precision | yes | GPS position |
| is_active | boolean | yes | Lets us switch off a station that closes for good, without deleting it |
| created_at | timestamptz | yes | When it was added |

Here's the same table written in SQL, the language databases understand. **You don't need to write SQL yet**; just read how each line matches the table above:

```sql
create table stations (
  id          uuid primary key default gen_random_uuid(),
  name        text not null,
  brand       text,
  area        text not null,
  landmark    text,
  latitude    double precision not null,
  longitude   double precision not null,
  is_active   boolean not null default true,
  created_at  timestamptz not null default now()
);
```

- `primary key`: this column uniquely identifies each row. No two stations can share an id.
- `default gen_random_uuid()`: the database creates the id itself.
- `not null`: this column is required.
- `default now()`: if nobody gives a time, use the current time. **The database records the time, not the phone.**

### 5.4 How tables connect: keys and relationships

Tables point to each other using **foreign keys**: a column that holds another table's id.

```text
 riders ──1────────*── reports ──*────────1── stations
   │                     │
   1                     1
   │                     │
   *                     *
   └──── confirmations ──┘
```

Read it like this:

- One **station** has many **reports** (1 → *).
- One **rider** makes many **reports**.
- One **report** can have many **confirmations**, each from one rider.

So a report row has a `station_id` column holding the station's id. The database can **refuse** a report for a station that doesn't exist. That's another line of defence after the server (Lesson 4).

### 5.5 Who are the riders? Supabase Auth plus our own table

Supabase Auth already stores sign-in details (phone or email, password) in its own protected table. We **don't copy** those. We keep a small `riders` table of our own:

| Column | Type | Why |
|---|---|---|
| id | uuid | The **same id** Supabase Auth gives the rider, so the two connect |
| handle | text | "Rider #482", the only thing other riders ever see (pseudonymous) |
| role | text | `rider` or `admin` |
| created_at | timestamptz | When they joined |

For `role`, we can make the database itself reject wrong values with a **check**:

```sql
role text not null default 'rider' check (role in ('rider', 'admin'))
```

If the server ever has a bug and tries to save `role = 'superuser'`, the database says no.

### 5.6 Store it, or work it out?

Some information can be **worked out** from other data instead of stored. Example: "how many reports has Rider #482 made?" We could store a `report_count` column on `riders`, or we could just **count** their rows in `reports` when needed.

| Store it | Work it out |
|---|---|
| Fast to read | Always correct |
| Can go **out of sync** (a bug forgets to update it, and now it's wrong forever) | A bit slower (with 30 stations, you'd never notice) |

**Rule of thumb:** work it out, unless it becomes too slow. Then store it on purpose, and keep it in sync carefully. Keep this in mind for Exercise 5.

### 5.7 Common mistakes

- **One giant table** with everything in it.
- **Storing worked-out numbers** that drift out of sync.
- **Times stored as text** ("9:40am"), or in local time without a time zone.
- **No constraints**, so bad values like "plenty" get in when the server has a bug.
- **Deleting rows** that should be kept for history (we hide, never erase).

### Key takeaways

- Nouns become tables; each table has typed columns and a primary key.
- Foreign keys connect tables, and the database can enforce them.
- Store times in UTC; show them in Nigerian time.
- Prefer working things out over storing copies that can drift.
- The database is the last line of defence: constraints catch what the server misses.

## Lesson 6: Designing the API

### 6.1 What an API contract is

The **API** is the list of requests the app can send to the server, and what the server sends back. An **API contract** writes this down exactly: the address, what to send, what comes back, and what errors are possible.

Why FDEs care: the contract is an agreement between the people building the app (frontend) and the people building the server (backend). With a clear contract, both sides can work at the same time. And when a customer later wants a WhatsApp bot or a partner integration, you hand them the contract.

### 6.2 REST: nouns in the address, verbs in the method

We use a common style called **REST**. Two simple ideas:

1. **The address (URL) names a thing, a noun:** `/api/stations`, `/api/reports`.
2. **The method says what to do with it, a verb:**

| Method | Means | Example |
|---|---|---|
| `GET` | Read | `GET /api/stations`: give me the list |
| `POST` | Create something new | `POST /api/reports`: save a new report |
| `PATCH` | Change part of something | `PATCH /api/admin/reports/:id/hide`: mark a report hidden |
| `DELETE` | Remove | *We don't use this for reports: we hide, never erase* |

`:id` means "put the real id here", e.g. `/api/stations/st_12`.

### 6.3 The Fuel Finder MVP endpoints

Each endpoint traces back to a user story or feature in the spec:

| Method + address | What it does | Who can call it | From the spec |
|---|---|---|---|
| `GET /api/stations?area=…` | List stations with their current status | Anyone | S1, F1, F4 |
| `GET /api/stations/:id` | One station, with its recent report history | Anyone | F4 |
| `POST /api/reports` | Send a new report ("fuel dey" or "no fuel") | Signed-in riders | S2, S3, F2 |
| `POST /api/reports/:id/confirmations` | Confirm someone else's report | Signed-in riders | F3 |
| `PATCH /api/admin/reports/:id/hide` | Hide a bad report | Admins only | F5 |
| `POST /api/admin/stations` | Add a station | Admins only | F5 |
| `PATCH /api/admin/stations/:id` | Edit a station | Admins only | F5 |

Notice: there's **no "dispute" endpoint**. A dispute is just a new report with the opposite answer (story S3 and rule D5). Fewer endpoints means fewer things to build, test and secure.

### 6.4 Worked example: the full contract for `POST /api/reports`

**Who can call it:** signed-in riders only.

**What the app sends:**

```json
{
  "clientReportId": "9b1c7e2a-5d4f-4a8e-b3f1-2c6d8e0a1f3b",
  "stationId": "st_12",
  "availability": "no_fuel",
  "queue": null,
  "price": null,
  "reportedAt": "2026-12-12T10:42:00Z"
}
```

| Field | Required? | Rules |
|---|---|---|
| clientReportId | yes | A new unique id made by the phone (see 6.6) |
| stationId | yes | Must be an existing, active station |
| availability | yes | `fuel_dey` or `no_fuel` |
| queue | no | `short`, `long` or empty |
| price | no | A number above 0, or empty |
| reportedAt | yes | When the rider tapped. Not in the future, and not more than 6 hours ago |

**Not sent:** who the rider is (the sign-in token proves it) and the official saved time (the server records it). That's B-2 and Lesson 4 again.

**What comes back:**

| Code | When | Body |
|---|---|---|
| `201 Created` | Saved | The new report, e.g. `{ "report": { "id": "rp_881", "status": "no_fuel", … } }` |
| `400 Bad Request` | A field breaks a rule | An error (see 6.5) |
| `401 Unauthorized` | Not signed in, or sign-in expired | An error |
| `404 Not Found` | The station doesn't exist | An error |

### 6.5 Errors everyone can understand

Every error uses **the same shape**, so the app can handle all of them the same way:

```json
{
  "error": {
    "code": "invalid_input",
    "message": "Some fields are not valid.",
    "fields": { "availability": "Must be fuel_dey or no_fuel." }
  }
}
```

Two more status codes you'll need:

| Code | Meaning | Example |
|---|---|---|
| `403 Forbidden` | We know who you are, but **you're not allowed** | A normal rider tries an admin action |
| `409 Conflict` | The request clashes with what's already saved | Something that's only allowed once has already happened |

**401 vs 403:** 401 means "I don't know who you are". 403 means "I know who you are, and the answer is no".

### 6.6 The double-send problem (idempotency)

Remember story S2: a rider with no network taps "No fuel", and the phone sends the report later. Now imagine the network is weak: the phone sends the report, the server saves it, but the "saved!" reply gets lost. The phone thinks it failed and **sends it again**. Without protection, you now have two identical reports.

**The fix:** the phone creates a unique `clientReportId` the moment the rider taps. If the server receives the same `clientReportId` twice, it knows it's the same report and **doesn't save it again**.

The word for this is **idempotent**: sending the same request once or five times has the same result. On patchy Nigerian networks, this isn't a nice-to-have. It's what stops your data filling up with duplicates.

### 6.7 Common mistakes

- **Verbs in the address,** like `/api/createReport`. Use the method instead: `POST /api/reports`.
- **Different error shapes** for different endpoints.
- **Trusting fields the server should decide,** like `riderId` or the official time.
- **Returning 200 for everything,** even errors, so the app can't tell what happened.
- **No protection against double-sends** on unreliable networks.

### Key takeaways

- The contract is a written agreement: address, what goes in, what comes out, and every error.
- REST puts nouns in the address and verbs in the method.
- One error shape, and the right status code, for everything.
- On weak networks, design every "create" request so sending it twice is safe.

## Lesson 7: Sign-in and Permissions (Authentication and Authorization)

*The last lesson of Phase 2.*

### 7.1 Two different questions

| | Question | Fails with | Fuel Finder example |
|---|---|---|---|
| **Authentication** | *Who are you?* | `401` | A rider proves he owns his phone number |
| **Authorization** | *What are you allowed to do?* | `403` | Only admins can hide a report |

You already know this from Lesson 6 (401 vs 403). This lesson explains how each one actually works.

### 7.2 How a rider signs in

There are three common ways:

| Method | How it works | Good | Bad |
|---|---|---|---|
| **Phone + SMS code** | Rider types his number, gets a 6-digit code by SMS, types it in | No password to remember; every rider has a phone number | Each SMS costs money; SMS can be delayed or blocked by network rules (e.g. do-not-disturb) |
| **Email + password** | Classic sign-up form | Free | Many riders may not use email; passwords get forgotten |
| **Email link** ("magic link") | Rider clicks a link sent to his email | No password | Needs email on the phone |

Supabase Auth supports all three. With phone sign-in, Supabase sends the SMS through a provider you connect (such as Twilio), and you pay that provider per message.

### 7.3 What happens after sign-in: tokens

When sign-in succeeds, Supabase gives the app two things:

- An **access token**: a long string that proves "this is Rider X". It expires after a short time (Supabase's default is 1 hour).
- A **refresh token**: used to quietly get a new access token when the old one expires, so the rider doesn't have to sign in again.

The app sends the access token with every request that needs sign-in:

```text
POST /api/reports
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

The access token is a **JWT** (JSON Web Token). Inside, it carries simple facts such as:

```json
{ "sub": "3f2a9c1e-…", "exp": 1765890000, "role": "authenticated" }
```

- `sub` = the rider's id (the same id as in our `riders` table)
- `exp` = when it expires

The server checks the token's **signature**: a seal that only Supabase can create. If anyone edits the token, the seal breaks and the server rejects it with `401`.

⚠️ A JWT is **readable by anyone**; it's sealed, not hidden. Never put secrets in it.

### 7.4 Permissions: who can do what

Authorization happens in **two places**, as a double lock:

**Lock 1: the server.** For admin endpoints, the server looks up the rider's `role` in the `riders` table. If it isn't `admin`, it returns `403`.

**Lock 2: the database (RLS).** Even if the server has a bug, the database refuses rows the user shouldn't touch. Example rule, in plain words: *"A rider can only add a report where `rider_id` is his own id."* In SQL:

```sql
create policy "riders add their own reports"
on reports for insert
to authenticated
with check (rider_id = auth.uid());
```

- `on reports for insert`: this rule is about adding rows to `reports`.
- `to authenticated`: it applies to signed-in users.
- `with check (rider_id = auth.uid())`: the new row is only allowed if its `rider_id` equals the signed-in user's id. `auth.uid()` is Supabase's way of saying "the id inside this request's token".

You'll write rules like this yourself in Phase 3.

### 7.5 Keys and secrets: what goes where

Supabase gives your project two kinds of keys:

| Key | Newer name / older name | Where it can go | Power |
|---|---|---|---|
| **Public key** | publishable / anon | Inside the app, on the phone | Low: RLS rules still apply |
| **Secret key** | secret / service_role | **Only on the server**, never in the app | Total: **skips RLS completely** |

Keys live in **environment variables** (settings kept outside the code), for example in a `.env.local` file that is **never committed to Git**.

⚠️ **The Next.js trap:** any environment variable whose name starts with `NEXT_PUBLIC_` is copied into the code sent to every browser. A secret key with that prefix is a secret key published to the whole world.

### 7.6 Keeping riders pseudonymous

When a rider signs up, the server creates his row in `riders` with a handle like "Rider #482". His phone number stays inside Supabase Auth and is **never** returned by our API. Other riders see only the handle. That's how we keep the promise from the spec: pseudonymous to riders, known to the system.

### 7.7 What can go wrong

| Problem | What the rider sees | What to do |
|---|---|---|
| Access token expired | `401` on his next request | The app uses the refresh token to get a new one, then retries, without losing his report |
| SMS code never arrives | Stuck on the code screen | "Resend code" after 60 seconds; tell him codes can take a minute |
| Secret key leaked | Nothing, until someone wipes your data | Rotate (replace) the key immediately; check what was accessed |
| Rider changes his phone number | Can't sign in | An admin process to move his account |

### Key takeaways

- Authentication = who you are (401). Authorization = what you can do (403).
- After sign-in the app holds a short-lived access token and a refresh token.
- The server checks the token's seal; the database double-checks with RLS.
- The secret key never leaves the server, and never gets a `NEXT_PUBLIC_` name.
- Riders are known to the system, but only their handle is ever shown.
