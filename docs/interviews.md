# Fuel Finder: Rider Interviews

Field research with keke and okada riders in Ughelli, and the mentor's reviews.


## Interview notes, round 0 (SIMULATED, not evidence)

> ⚠️ These three interviews are simulated, as the note at the bottom says. Keep them as practice material, but don't base product decisions on them. Real interviews go in "round 1" below.

### 1\. Emmanuel — Okada Rider

Location: Otovwodo, Ughelli Experience: 5 years

How work dey today? Fuel don hard this week?

"Work no too balance. Fuel don make things difficult. Sometimes you go spend more money on fuel than you expect, and the money wey remain no plenty."

When last you no see fuel buy? Wetin you do?

"Last week. I wait small before I get money. Sometimes if fuel no dey, I go park my bike until I fit buy."

How you dey take know which filling station get fuel?

"Na to ask other riders. If person see fuel for one station, e go tell us. Sometimes na phone call, most times na when we meet for junction."

WhatsApp: No.

Other observations: Owns a smartphone, uses mobile data and interacts with other riders at junctions. Receives most fuel information through calls and word of mouth.

### 2\. Monday — Keke Driver

Location: Oduaran Junction, Ughelli Experience: 7 years

How work dey today? Fuel don hard this week?

"E no easy at all. You go buy fuel, settle owner, still get other expenses. Sometimes after working from morning reach evening, the money no really remain."

When last you no see fuel buy? Wetin you do?

"Few days ago. I no get enough money to buy fuel that morning, so I park and wait. I later borrow small money to continue work."

How you dey take know which filling station get fuel?

"We dey ask other drivers. If person hear say fuel dey somewhere, e go tell us. Sometimes na call we dey use to confirm before going there."

WhatsApp: No.

Other observations: Owns a smartphone, uses mobile data and has connections with other Keke operators. Relies on direct conversations and phone calls for fuel information.

### 3\. Peter — Commercial Bus Driver

Location: Ughelli–Warri route Experience: 9 years

How work dey today? Fuel don hard this week?

"Transport business don change. You must calculate fuel money before you start work. If passengers no full, you fit even enter loss. Fuel price dey affect everybody."

When last you no see fuel buy? Wetin you do?

"Recently, I couldn't get fuel around my usual station. I had to delay my trip and call another driver to find out where fuel was available."

How you dey take know which filling station get fuel?

"I dey call other drivers. Some of them dey different locations, so dem fit tell you where fuel dey before you move."

WhatsApp: No.

Other observations: Owns a smartphone, uses mobile data and has connections with other commercial drivers. Relies on calls and transport-worker networks.


Product implication: The fuel-discovery experience should not depend on WhatsApp. It should work independently through a mobile-friendly web application, with location-based reporting, community updates and optional SMS or phone-based notifications.

One important research distinction: smartphone ownership, mobile data and transport networks are based on your direct observations. The individual interview answers above remain simulated until you conduct the interviews.
## 📝 Review of round 0 (mentor, 2026-11-14)

**Verdict:** this is useful practice, but it isn't research. A real FDE never presents simulated answers as customer evidence. Customers and stakeholders would stop trusting everything else you say.

### What does count

Your **direct observations** count: riders around you own smartphones, use mobile data, and share fuel news at junctions and by phone calls. Note how many riders that's based on, e.g. "seen with about 10 riders at Otovwodo".

### Data-quality checks (a core FDE skill: question your data before you use it)

1. **Peter isn't our user.** He's a bus driver on the Ughelli–Warri route. Interesting, but out of scope.
2. **Peter's answer to Q2 switches into formal English**, while the others are in Pidgin. Inconsistencies like that are how you spot data that has been made up or tidied.
3. **All 3 have a smartphone and data, but none uses WhatsApp.** In Nigeria that would be very unusual. A surprising pattern like this must be checked in real interviews before you build on it.
4. **The "product implication" goes beyond the data.** Nothing in the answers mentions location-based reporting or SMS. Write conclusions only from what you heard.

### The interesting hypothesis hidden inside

In 2 of the 3 simulated answers, the rider parks because **he has no money to buy fuel**, not because no station has fuel. If real riders say this, it changes the product: a fuel-finding app does nothing for a rider who can't afford to fill up. That is exactly why we interview.

- **New assumption A9:** riders stop working mainly because fuel is *unavailable*, not because they *can't afford* it.
- **Add this question to the real interviews:** *"When you park, na because fuel no dey, or because money no dey?"*

## Interview notes, round 1 (REAL, collected by you, 2026-11-18)

### Rider 1: male, about 32, keke

- **Q1. How work dey today? Fuel don hard this week?**
  "Work no too bad, but fuel price don affect us. Everything don cost."
- **Q2. When last you no see fuel buy? Wetin you do?**
  "Na four months. I waka reach two filling stations, no fuel. I later buy from one roadside (black market) seller, but the price high."
- **Q3. How you dey take know which filling station get fuel?**
  "Na to ask other keke people. Sometimes person go call me tell me where fuel dey."
- **Q4. When you park, na because fuel no dey, or because money no dey?**
  "Sometimes na both. If fuel money finish, I go park until I fit get money or I borrow money from other rider to work and pay am back."
- **WhatsApp:** Yes. Uses it regularly, especially with friends and other riders.

### Rider 2: male, about 40, keke

- **Q1.** "E no easy. Fuel price dey go up, and business no really balance like before."
- **Q2.** "Two days ago. I go one station, dem say fuel no dey. I wait small, later buy from another station."
- **Q3.** "I dey ask people. If I see another keke man wey just buy fuel or even pesin wey dey waka with galon, I go ask am where e buy."
- **Q4.** "Sometimes fuel dey, but the quality is not good, I go wait for the better filling station to have if I can."
- **WhatsApp:** Yes, but mostly for calls, messages and family groups.

### Your initial observations

1. Riders depend heavily on word of mouth to locate filling stations with available fuel.
2. Other keke riders are an important source of fuel availability information.
3. Fuel affordability can be just as significant as fuel availability but not as important.
4. Both riders use WhatsApp, suggesting it could be a familiar channel for sharing fuel updates. A WhatsApp channel could work.

## 📝 Review of round 1 (mentor, 2026-11-18)

**Verdict: you did it.** Two real conversations, in real Pidgin, with real surprises. This is now the most valuable section in this file, and it has already overturned the simulated round 0 (both riders use WhatsApp).

### What the evidence says

| Finding | Evidence | What it means |
|---|---|---|
| Riders find fuel by asking other riders, phoning, and asking **anyone carrying a jerrycan** | Both riders | The rider network is today's workaround. People who *just bought fuel* hold the freshest information, so they're the natural reporters. |
| Fuel **quality** matters enough to wait for a better station | Rider 2, unprompted | Supports A7 (1 of 2). An unprompted mention is a strong signal. |
| Sometimes money stops work, not fuel | Rider 1: "Sometimes na both" | A9 is mixed (1 of 2). Keep asking. |
| When stations are dry, the fallback is the **black market at a high price** | Rider 1 | That's a measurable cost: wasted trips plus the black-market premium. |
| Severe shortages may come in **episodes** | Rider 1: 4 months ago, two dry stations. Rider 2: 2 days ago, mild | The product must be useful on normal days too, not only in a crisis. |
| Both use WhatsApp | 2 of 2 | The simulated data said 0 of 3. This is why real data matters. |

### Your observations

1. ✅ Supported by both riders.
2. ✅ Supported by both riders.
3. ⚠️ **Contradicts itself** ("just as significant… but not as important"). The evidence: 1 of 2 riders mentioned money. Write it as: *"Affordability came up with 1 of 2 riders; we can't rank it against availability yet."*
4. ⚠️ **Goes one step too far.** Using WhatsApp isn't the same as wanting fuel updates on WhatsApp. Rider 2 mostly uses it for calls and family groups. "A WhatsApp channel could work" is a hypothesis, and the concierge MVP is how we'd test it.
5. ❌ **Missed:** fuel quality (Rider 2), your own A7 and the strongest unprompted signal. Also missed: the black-market fallback.

### For the next interviews

- Note the junction or park, and whether it's keke or okada.
- Add: *"How many times in a month you no see fuel?"* That tells us how often the pain happens.
