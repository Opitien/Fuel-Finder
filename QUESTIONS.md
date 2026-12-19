# Fuel Finder: Questions and Exercises

Your exercises live here. **The current one is always at the top.** Write your answers under each `> _Your answer:_` line. Finished exercises, with the mentor's reviews, are further down.

Lesson notes are in [LESSONS.md](LESSONS.md). Your progress and scores are in [PROGRESS.md](PROGRESS.md).

---

# ▶ Current exercise

## 🛠 Exercise 7: Sign-in and permissions

Read Lesson 7 first (in [LESSONS.md](LESSONS.md)). Short answers are fine. Use your own words.

**7-1. Who are you, or what can you do?**
For each one, write **authentication** (who are you?) or **authorization** (what can you do?):

- a) A rider types the 6-digit code from his SMS.
- b) The server checks if the rider is an admin before hiding a report.
- c) The server checks that the token hasn't expired.
- d) The database stops a rider from adding a report with someone else's rider_id.

> _Your answer:_

**7-2. How should keke riders sign in?**
Pick one: phone + SMS code, email + password, or email link.
Say **why** it fits keke riders in Ughelli, and name **one problem** with your choice.

> _Your answer:_

**7-3. Which key goes where?**
- a) Which Supabase key can go inside the app on the phone, and which must stay on the server only?
- b) A developer names a setting `NEXT_PUBLIC_SUPABASE_SECRET_KEY`. What goes wrong?

> _Your answer:_

**7-4. The token runs out at the pump.**
A rider taps "Fuel dey", but his access token expired 2 minutes ago, so the server replies `401`. What should the app do next, so that he doesn't lose his report? Write 2–3 short steps.
Start like this: *"1. The app sees the 401 and…"*

> _Your answer:_

---

# ✅ Finished exercises (with reviews)

## 🛠 Exercise 1: Discovery brief (your answers go here)

Bullet points are fine. Aim for honest and specific, not perfect.

### Part A: Your context

**1. Which city and area would you pilot in, and why there?**

> _Your answer:_  Ughelli, Delta State. I lived here for 12 years and i knowmy way around a lot.

**2. Do you personally buy fuel? Describe the last time finding fuel was annoying: what happened and what you did.**

> _Your answer:_ Yes, i went to buy fuel but they ran out of fuel early and closed

### Part B: Choose and defend

**3. Pick one primary user for the MVP. Do you agree with the ride-hailing driver hypothesis? If you disagree, make the case for your choice.**

> _Your answer:_ I would say Okada/keke rider because in town here to actaully get access to a driver WhatsApp groups and hubs is not easy when you a not a driver and that is if one esxits. So keke an bikes that are at every junction can be easily reached and you can pust the education or smart phone owners in a whatsapp group.

**4. For that user, is the core pain price, availability, or queue time? Explain why.**

> _Your answer:_ Bike and keke fall under availabilty and queue time secondary, they need the fuel to work fast no matter thr price because they will increase their rates

### Part C: Problem statement

**5. Rewrite the problem statement in one or two sentences using this template:**

> *[Specific user] in [specific place] struggles to [specific job] because [root cause], which costs them [measurable cost]. Today they [current workaround], which fails because [reason].*

> _Your answer:_ Keke and bikes in ughelli struggles to work transportation because of the unaviablity of good fule and queue time, which costs them to increae their price unfailry and causing conflicts with passenger who may not agreee. Today they still use word of mouth , like i bought from here this morning or i had to go over to this new gas stsation they fuel meter is okay, which fails because word of mouth is standard but never predictable but human perepctive differ. Someone who has used their fuel for a longer time knows thr risk of buying from a station and another who just bought tofay see no risk yet.

### Part D: Assumptions

**6. Which assumption (A1–A6 below) is the riskiest, and why? Add one new assumption that was missed.**

> _Your answer:_ A5: diving straight into code when you dont know the imapct of your build , what if no one really needs the solution. A2: most people wont commit or see the value in the software for free 

**7. Propose one cheap real-world test you could run this week without writing code.**

> _Your answer:_ Take a note book to a few techy or no techy drivers and 10k cash , interview them for just 2 mins about how the fule price and unaviablity affects them and give them 500 ngn as thanks for answering 

### Part E: Challenge the mentor

**8. Name one thing in the draft MVP you'd cut, or one thing you'd add, and justify it.**

> _Your answer:_ Nothing i can think of 

### Optional field research (what a real FDE would do)

Ask 2–3 drivers or fuel buyers you know: *"When did you last struggle to find fuel, and what did you do?"* Write down their actual words.

> _Quote 1:_  N/A
>
> _Quote 2:_  N/A
>
> _Quote 3:_  N/A

---

## 📝 Exercise 1 review (mentor, 2026-11-06)

**Overall:** strong instincts and a real insight, but the writing is loose and you didn't follow your own findings through to the MVP. Your best moments came from local knowledge I don't have, which is exactly the edge an FDE brings.

| Q | Verdict | Notes |
|---|---------|-------|
| 1. Pilot area | ✅ Good, incomplete | Ughelli is a smart pick: a smaller town means fewer stations, so a few contributors can cover them all (that eases cold start). But "I know my way around" is a reason about *you*. Add a reason about *the problem*: roughly how many stations, how often they run dry. |
| 2. Your experience | ⚠️ Thin | "They ran out and closed" is a real data point, but what did you do next? How long did it cost you? The *workaround* is the valuable part. |
| 3. Primary user | ✅✅ Best answer | You overruled my hypothesis with ground truth: driver WhatsApp groups may not exist or be reachable in Ughelli, but keke and okada riders are at every junction. That's exactly the pushback an FDE should give. |
| 4. Core pain | ✅ Sharp | Riders pass price rises on to passengers, so they're price-insensitive and availability-sensitive. That's real economic reasoning, and it changes the product (see below). |
| 5. Problem statement | ⚠️ Rewrite | Hidden inside is the most valuable insight in the whole brief: **fuel quality and pump honesty** ("good fuel", "their meter is okay"), plus the point that trust builds over time. But it's too long, mixes 3 problems, and the cost ("increase their price unfairly") isn't measurable. |
| 6. Riskiest assumption | ❌ Misread | A5 is about the **channel** (web app vs WhatsApp/USSD), not "building without knowing the impact". What you described is a real assumption, though: *the problem is painful enough that people want a solution*. Ironically, A5 IS very risky for your user, because many riders may not have smartphones or data (you hinted at this yourself: "smart phone owners"). No new assumption was written down. |
| 7. Cheap test | ✅ Good | Real-world, cheap, and talks to actual users. Improve it: a short past-tense script, a fixed number of people, and a stated result that would change our plan. Note: paying ₦500 up front can make people tell you what they think you want to hear, so pay after, and don't pitch the app. |
| 8. Challenge the mentor | ❌ Missed | "Nothing" is the one answer an FDE can't give. Your own Q4 says price matters least to riders, yet my draft MVP leads with price comparison. And your Q5 surfaced fuel quality, which my MVP doesn't cover at all. |
| Field quotes | ➖ Not done | Fine for now, but Lesson 2 (user journeys) built on guesses is weak. This is required for 1b. |

**Communication note:** customers and stakeholders will read your writing. Typos and run-on sentences ("they fuel meter is okay, which fails because word of mouth is standard but never predictable but human perepctive differ") make good ideas harder to trust. Re-read once before you hand anything in.

### What your answers changed

- **Primary user:** keke and okada riders in Ughelli, not ride-hailing drivers.
- **Pain order:** availability, then queue time, then quality/pump honesty, then price.
- **New assumptions you surfaced:**
  - **A7:** Riders care about fuel quality and pump accuracy, and different stations have different reputations for them.
  - **A8:** Enough riders have smartphones and data to use a web app. (If this fails, the channel shifts to WhatsApp, USSD or a "hub person" who reports for the park.)
- **Product implication:** there are two kinds of data here. **Fast-changing reports** (has fuel now? queue? price?) go stale in hours. **Slow-building reputation** (is the fuel good? is the meter honest?) builds up over weeks. They need different designs. Keep this in mind for Lesson 3.

---

## 🛠 Exercise 1b: Revisions (answer below each)

**1b-1.** Rewrite Q5 in **at most 2 sentences**, about **one** problem, with a cost you could measure (time, trips, or naira).

> _Your answer: During busy periods, motorists and commercial commuters lose significant time queuing at trusted petrol stations, sometimes missing quick-paying customers and work opportunities. This can cost them 1–2 hours per refuelling trip, while an estimated 6 out of 10 customers would be willing to pay more for faster, reliable access to petrol.

**1b-2.** Redo Q6: say in your own words what A5 means, pick the riskiest assumption from A1–A8, and explain why in 2–3 lines.

> _Your answer: A5 means the channel the user prefers from very techy (Web app), to mid level intergration (whatsapp bot) and down to non techy (native ussd channels). In which the wrong channel will have little or no adoption. We could actually ask the users how they get fule info today and they spill the channels we could build around for the right adoption. A2 , been enough people will report prices for free if the channel has no adoption then they have no access and are discouraged to communicating whereas only a few stale data will be in sync and it will then be termed as misleading when reports start coming in. 

**1b-3.** Redo Q8: given your own Q4 and Q5 answers, name one thing to cut or change in the draft MVP and one thing to add.

> _Your answer:  I would simplify the station discovery feature from a map-based interface to a list showing only nearby stations with confirmed petrol availability and their latest reported prices, since transporters already know their routes and towns, making GPS, map rendering and route planning unnecessary for the MVP. I would also add real-time SMS notifications to deliver verified fuel availability and price updates directly to transporters, including riders who may not have time to log into an app or website, because delayed information quickly becomes stale and loses its value.

**1b-4.** Sharpen your Q7 test:
- Your 3 interview questions (past tense, about real events, no app pitch):
- How many riders, and at which junctions/parks:
- What answer would make us change the plan? (e.g. "if fewer than X of 20 have a smartphone, we switch channel")

> _Your answer:_ Can i do this later tomorrow when i got , trying to get the confidence 

**1b-5.** Add a problem reason to Q1: roughly how many filling stations are in Ughelli, and how often do they run out?

> _Your answer: Lookin at 20 to 30 , very frequently although artificial scarcity when the price of fule is high is the commmon factors but stations like mobil and rain oil still stay active selling good pms at affordable price but they are too far out in the town

**1b-6. Run the test** with at least 5 riders this week. Paste their real words below, even in Pidgin (that's better, in fact).

> _Quote 1:_   Can i do this later tomorrow when i got , trying to get the confidence 
>
> _Quote 2:_ Can i do this later tomorrow when i got , trying to get the confidence 
>
> _Quote 3:_  Can i do this later tomorrow when i got , trying to get the confidence 
>
> _Smartphone count:_ __ of __ riders
>
> _Surprises:_

---

## 📝 Exercise 1b review (mentor, 2026-11-06)

**Overall:** 1b-2 and 1b-5 are big steps forward. 1b-1 went backwards, and 1b-3 answered a different question, though it contains an idea worth keeping. Interviews are still to do, which is fine (tips below).

| Q | Verdict | Notes |
|---|---------|-------|
| 1b-1. Problem statement | ❌ Went backwards | "Quite disappointing" is a feeling, not a cost. There's no user, no place, and no number. It also says "expensive petrol", which contradicts your own Q4 (price matters least to riders). See the worked example below, then try again. |
| 1b-2. Riskiest assumption | ✅ Good | You now understand A5 correctly. Better still, you spotted that **A2 depends on A5**: if the channel is wrong, nobody can report, the little data there is goes stale, and the product looks misleading. Seeing how assumptions depend on each other is senior-level thinking. |
| 1b-3. Cut/add | ⚠️ Didn't answer, but kept an idea | The question asked for one cut and one add. Instead you proposed anonymous, non-removable reports with "intelligent" verification. See the design discussion below. |
| 1b-4. Interview plan | ➖ Deferred | That's fine. Tips below. |
| 1b-5. Station count | ✅✅ Excellent | Local knowledge no desk research would find: **20–30 stations** (small enough to cover), **artificial scarcity rises when prices are about to go up**, and **reliable stations (e.g. Mobil, Rainoil) are far from town**. That last point is the product: *"Is it worth the trip out to the reliable station right now, or does the nearby one have fuel?"* |
| 1b-6. Quotes | ➖ Not yet | Required before Lesson 2. |

### Worked example for 1b-1 (a different problem, so you still write your own)

> ❌ *"Selling bread in the market is quite stressful."*
>
> ✅ *"Bread sellers at Ughelli main market lose about 2 hours of selling time each morning waiting for the bakery's delivery van, which arrives at unpredictable times. That costs them roughly 30 loaves (about ₦X) of missed sales a day."*

Notice: specific user, specific place, one problem, a cause, and a cost with a number. You're allowed to guess the number; mark it as a guess and confirm it in interviews.

### Design discussion: your 1b-3 idea

Your instinct: riders won't report if they can be identified, and reports shouldn't vanish quietly. There's something real in that. A rider who reports "Station X's meter is cheating" may fear the station staff. But **fully anonymous plus non-removable** breaks the product:

- **Anyone can post anything, forever.** A station owner can post "Competitor Y has no fuel" 50 times, and no one can remove it. That's A6 (gaming) with no defence.
- **The brief requires source attribution.** Without knowing who reported, you can't build reputation or weigh one person's report against another's.
- **"Intelligently verified" is a magic word.** An FDE must say *how*. Is it confirmations from other riders? A reporter's track record? GPS proof they were at the station? Each option is a different system to build.

**The industry pattern that keeps your instinct:**

| Your instinct | Industry pattern |
|---|---|
| "Reports should be anonymous" | **Pseudonymous:** other users see "Rider #482, 12 confirmed reports", never your name or phone number. The system privately knows who you are, so abuse can be traced. |
| "Reports shouldn't be removable" | **Soft delete plus audit trail:** admins can *hide* a bad report, but it's never truly erased. The record keeps who hid it, when and why. Nothing disappears silently, but bad data stops misleading people. |

These two ideas will come back in Phase 2 (data model) and Phase 6 (trust).

### Tips for the interviews (1b-4 and 1b-6)

Feeling nervous is normal. Every FDE's first customer call is awkward. Ways to make it easier:

1. **Take keke rides and talk during the trip.** You're paying the fare anyway, so it doesn't feel like an interview. It's a conversation. This replaces the ₦500 payment.
2. **Go to a park mid-morning, not rush hour.** Riders waiting for passengers are bored and often happy to talk.
3. **Speak Pidgin, and start with them, not your idea:** *"How work dey today? Fuel don hard?"*
4. **Ask about the last time, not "would you":** *"When last you no see fuel buy? Wetin you do?"* Write 2 more questions in that style yourself.
5. **Write their words down straight after.** Don't translate or tidy them.
6. **Count the smartphones,** naturally: *"You dey use WhatsApp?"*

---

## 📝 Exercise 1b review, round 2 (mentor, 2026-11-08)

You redid 1b-1 and 1b-3. Both are clearly better, and your writing is much cleaner.

| Q | Verdict | Notes |
|---|---------|-------|
| 1b-1. Problem statement | ✅ Much better, two fixes | You now have a measurable cost (**1–2 hours per refuelling trip**) and a consequence (missed passengers and work). Two fixes: **(1) The user drifted.** "Motorists and commercial commuters" isn't our user. Commuters are *passengers*, and there's no place. Say *keke and okada riders in Ughelli*. **(2) "An estimated 6 out of 10 customers would pay more"**: where does that number come from? If it's a guess, label it a guess. An unsourced number stated as fact is how FDEs lose a customer's trust. It's also about willingness to pay, which isn't part of the problem. Cut it, or move it to the assumptions. |
| 1b-3. Cut/add | ✅ Good, real product thinking | **Cut, map to list:** good call. It's lighter on cheap phones and data, and riders know their town. One nuance: "nearby" still needs a location. Instead of GPS, the rider could pick their junction or area from a list, which fits how people navigate by landmarks. Also, don't hide stations with no recent report; show them as "no recent info". **Add, SMS alerts:** good thinking about the channel, and it lines up with A8. But SMS has real costs: you pay per message, Nigerian networks enforce DND (do-not-disturb) rules and sender ID registration, and you'd need rules for who gets which alert so riders aren't spammed. |

### New concept: the concierge MVP

Before building SMS alerts, **fake them by hand.** For one week, a person (you) collects fuel reports from 3–4 riders by phone call or WhatsApp. Then you broadcast them manually to a WhatsApp group or by SMS: *"Rainoil Isoko Rd: fuel dey, short queue, 9:40am."*

If riders read it, act on it and ask for more, you've proven demand before writing a line of code. If they ignore it, you've saved weeks of building. This is called a **concierge** (or "Wizard of Oz") MVP. It's a standard FDE move.

> **Not now.** This is for later, after the interviews and once we know riders want alerts. Your only job this week is talking to riders.

---

## 🛠 Exercise 2: User journeys (answer below each)

**The idea in one line:** you're telling a rider's story, step by step, like a short film. No app talk, no tech words.

**How to write each step:** a numbered list is fine, with no table needed. For each step, write:

- **What he does**
- **How he feels**
- **What goes wrong** (if anything)

If you guess a step that he didn't actually tell you, write **(guess)** next to it.

**Example on a different topic** (a passenger trying to get home at night, not one of our riders):

1. Finishes work at 9pm and walks to the junction. Feels tired and wants to get home.
2. Waits 20 minutes and no keke comes. Feels worried. *Goes wrong:* time wasted, and it's getting dark.
3. Calls a friend to ask if kekes are running on his road. *(guess)* Feels unsure. *Goes wrong:* the friend doesn't pick up.
4. Pays double for an okada. Feels cheated, but has no choice. *Goes wrong:* he spends money he didn't plan to.

---

**2-1. Tell Rider 2's story as it happens today, with no app.**
Start from the moment he needs fuel and end when he finally buys it. Use what he told you: one station said "fuel no dey", he waited, and he cares about fuel quality.

> _Your answer:_

**2-2. Imagine Fuel Finder exists. Retell Rider 1's story.**
Same start: his tank is low and he needs fuel. But now he has Fuel Finder. What does he do differently? Does he still waste two trips? Does he still end up at the black market?
Then add **what goes wrong**: Fuel Finder said a station has fuel, but when he gets there, it's dry. What does he do? How does he feel about Fuel Finder now?

> _Your answer:_

**2-3. Now the other side: the rider who just bought fuel.**
He's at the pump, and his tank is now full. This is the moment he could tell other riders "fuel dey here".
- Why would he bother telling the app?
- What would make him not bother?
- If he could only tell 3 things (e.g. price, queue, quality…), which 3, most important first?

> _Your answer:_

**2-4. Which moment makes or breaks it?**
Look at your 2-2 story. Pick the **one step** where, if it goes wrong, the rider never uses Fuel Finder again. Explain why in 1–2 lines.

> _Your answer:_

**2-5. Fix two sentences from your interview notes.**
Rewrite your observations 3 and 4 (in [docs/interviews.md](docs/interviews.md)) so they only say what the riders actually told you.

> _Your answer:_

**Optional:** talk to one more rider. Ask: *"How many times in a month you no see fuel?"*

---

### Your submission (2026-11-18)

#### 2-1. Rider 2's journey today (without Fuel Finder)

1. Realises he needs fuel to continue working with his keke. *Wants to keep making money.* (Inferred)
2. Goes to a nearby filling station to buy fuel but is told there is no fuel. *Feels disappointed because he has already spent time getting there.*
3. Waits for a little while, hoping fuel will become available.
4. Eventually finds another filling station and buys fuel. *Feels relieved that he can continue working.*
5. Sometimes, even when fuel is available, he notices that the quality is not good. He would rather wait for another station with better-quality fuel if possible. *Feels concerned about buying poor-quality fuel.*

**Main problem:** He doesn't always know where fuel is available or which station has fuel he considers good quality. He has to rely on personal visits and information from other people.

#### 2-2. Rider 1's journey with Fuel Finder

1. Needs fuel for his keke but doesn't want to waste time visiting several filling stations again. He opens Fuel Finder to check nearby stations. (Inferred)
2. Sees a filling station marked "Fuel Dey". *Feels hopeful because he thinks he has found somewhere to buy fuel.*
3. Travels to the station, only to discover that there is no fuel. *Feels disappointed and frustrated because the information was wrong.*
4. Instead of immediately giving up, he checks Fuel Finder again or asks another rider if they know somewhere with fuel. (Inferred)
5. Finds another station, but it is also dry. Based on his previous experience, he considers buying from a roadside seller, even though the price is higher. *Feels frustrated because he has to spend more money than expected.*
6. He may return to Fuel Finder another day, but he will be less confident about its information unless the updates become more reliable. (Inferred)

**Main problem:** Fuel Finder is only useful if the information is accurate and recent. Sending a rider to a station without fuel can cost him time and money.

#### 2-3. The reporter's journey: just bought fuel

1. Finishes buying fuel and sees an option to report the station on Fuel Finder.
2. Opens the reporting option. It already knows his location, so he doesn't have to type the station address. (Proposed feature)
3. Taps three quick options: **Station** (where he bought fuel), **Availability** (fuel dey), **Price** (per litre).
4. Submits the report in a few seconds and continues his journey.

**What would make him report?** Less than 10 seconds. No typing long explanations. Feeling that his information will help other riders.

**What could stop him?** Too many questions before submitting. Poor internet connection. Not seeing any benefit in reporting. Being in a hurry to continue working.

#### 2-4. Which single step decides whether a rider comes back?

**When he arrives at a station and discovers whether the information on Fuel Finder is correct.** If Fuel Finder says fuel is available and he finds fuel, he is more likely to trust it and use it again. If he repeatedly visits stations marked as having fuel and finds them dry, he will probably go back to asking other riders. Trust decides whether he comes back.

#### 2-5. Rewritten observations

1. Both riders depend on information from other people to find fuel. Rider 1 asks fellow keke riders, while Rider 2 also asks people carrying gallons where they bought fuel.
2. People who have recently bought fuel could be useful sources of information because they can share which stations currently have fuel.
3. Fuel quality came up during Rider 2's interview. He sometimes avoids stations where the fuel quality is poor and waits for another station with better-quality fuel if possible. Rider 1 also mentioned that money can affect his ability to buy fuel, including borrowing from another rider when necessary.
4. Both riders use WhatsApp, but their usage differs. Rider 1 uses it regularly to communicate with friends and other riders, while Rider 2 mainly uses it for calls, messages and family groups. A WhatsApp Channel could be tested as a possible way to share fuel updates, but we don't yet know whether riders would use it for that purpose.

**Additional findings:** Rider 1 sometimes resorts to roadside fuel sellers when filling stations have no fuel, even though the price is higher. Availability, affordability and quality are three different issues that Fuel Finder may need to consider.

#### What this means for Fuel Finder (your conclusion)

1. **Availability:** Where can I find fuel right now?
2. **Quality:** Is the fuel at this station worth buying?
3. **Price:** How much will I pay per litre?

The most important early feature is reliable, recent availability reports from people who have just bought fuel. Reporting must take a few taps, with no typing. Fuel quality is a signal from one rider, not a proven widespread problem; it needs more investigation before becoming a major feature.

## 📝 Exercise 2 review (mentor, 2026-11-18)

**Overall: your best work so far.** Every step is grounded in the interviews, guesses are marked, and your conclusion stays inside the evidence. ("Fuel quality is a signal from one rider, not a proven widespread problem" is exactly how a senior FDE talks.)

| Q | Verdict | Notes |
|---|---|---|
| 2-1 | ✅ Good, one gap | Grounded and honest. **The gap:** step 4 says he "eventually finds another station", but *how*? Did someone tell him? Did he ride around? That step is exactly where Fuel Finder would fit, and we don't know what happens there. Ask it in the next interview. Also, step 5 is a "sometimes" branch, not part of this trip, so keep it separate. |
| 2-2 | ⚠️ Strong unhappy path, missing two things | Your unhappy path is honest and realistic: he ends up at the black market and trusts the app less. **Missing (1):** the *happy* path. Show first how Fuel Finder makes his day better, then the branch where it fails. **Missing (2):** what he does at the dry station. That is a **reporting moment**: if he taps "no fuel here", the next rider isn't sent there. A wrong report becomes a corrected one. |
| 2-3 | ✅ Good | Under 10 seconds, taps not typing, real blockers (network, hurry). Two things to think about. **Queue** is missing from what he reports, yet queue time was part of your own pain ranking. And "not seeing any benefit": your interviews already show riders **tell each other about fuel for free**. That habit is what we're building on. |
| 2-4 | ✅✅ Exactly right | The moment of truth is **arriving at the station**. Everything in this product (freshness, confirmations, reporter reputation) exists to make that moment go right. |
| 2-5 | ✅ Much better | Observation 4 is properly hedged. Observation 3 mixes two separate findings (quality and money); split them into two observations. |

### Product decisions that came out of this

- **Priority order:** availability, then quality, then price (quality to be confirmed with more riders).
- **Reporting takes a few taps** and happens right after buying fuel, or when finding a station dry.
- **Every report shows its age** ("reported 25 mins ago"), so riders can judge for themselves before they ride over.
- **Success hinges on the moment of truth:** reports must be right when a rider arrives.

### One question, in your own words (no help, 2–3 lines)

Your writing here is far more polished than your earlier answers. If a tool helped tidy it, that's fine; FDEs use tools. But the thinking has to be yours, because no tool will speak for you in a customer meeting or an interview. So, in your own words:

> **In your 2-2 story, what could Fuel Finder have shown Rider 1 *before* he left, to help him decide whether to trust the "fuel dey" report?**

> _Your answer:_

### Small fixes (optional, 5 minutes)

- 2-2: add the happy path first, and add "he reports *no fuel* at the dry station".
- 2-5: split observation 3 into a quality finding and a money finding.

---

## 🛠 Exercise 3: Finish the MVP spec

**No interview questions this time.** You've done the research; now you make the decisions. Write everything **directly in [docs/mvp-spec.md](docs/mvp-spec.md)**, in the 🟡 spots. Read Lesson 3 in [LESSONS.md](LESSONS.md) first.

**3-1. Make the 5 decisions** (spec section 6). For each: your choice, plus a one-line reason.

- **D1** After how many hours does a "fuel dey" report count as old? *(This also answers the open question from Exercise 2: what should the rider see before leaving?)*
- **D2** What does a report contain? Max 4 things, taps only.
- **D3** Must riders sign in to view? To report?
- **D4** How does a rider set their location?
- **D5** Two riders disagree. What does the list show?

**3-2. Write 2 user stories** (spec section 5), in the same shape as S1:

- **S2:** a rider reporting right after buying fuel
- **S3:** a rider correcting a wrong report at a dry station

Each needs "As a / I want to / so that", plus 2–4 testable acceptance criteria.

**3-3. Set the 4 metric targets** (spec section 8) for a 4-week pilot with 20–30 stations. A guess is fine, but label it a guess.

When you're done, tell me, and I'll review the spec like a customer would. After that comes your **Phase 1 assessment**, and then Phase 2 (architecture), where the technical work begins.

---

## 📝 Exercise 3 review (mentor, 2026-11-20)

**Score: 6/10.** Good instincts on several decisions, but the core skill of this lesson, **testable acceptance criteria**, is missing, and parts of the spec contradict each other.

| Part | Score | Notes |
|---|---|---|
| D1: 3 hours, confirmations reset freshness | 8/10 | Smart: a confirmation keeps a good report alive. The "why" column describes the mechanism, not the reason. *Why* 3 hours, not 1 or 6? Say what it's based on, or label it a guess. |
| D2: what a report contains | 4/10 | **Mixes up what the rider taps with what the system records.** "Reported by", "number of confirms" and "report time" are filled in automatically; the rider never taps them. The only rider input you listed is availability. It also contradicts your own S2 (price and queue). |
| D3: sign in to report, not to view | 9/10 | Clear trade-off, clear reason. This is what a decision should look like. |
| D4: GPS only | 5/10 | What if the rider denies location permission, GPS is inaccurate, or two stations are 100m apart? It also reverses the 2026-11-08 decision (pick a junction/area, not only GPS) without saying why. Changing a decision is fine; doing it silently isn't. |
| D5: show "disputed / pending" | 6/10 | Honest, and avoids false confidence. But think about *time*: "fuel dey" at 9:15 and "no fuel" at 11:40 may not be a dispute at all. **The station may simply have run out.** A newer report is usually an update, not a disagreement. |
| S2 and S3: user stories | 5/10 | Both stories are well formed (As a / I want / so that) and focused on real moments from Exercise 2. **But neither has acceptance criteria**, and that was the point of the lesson. |
| Metrics | 6/10 | Three of four set and plausible. Return use is blank, and none are labelled as guesses. 30 weekly reporters for 20–30 stations is ambitious when you've spoken to 2 riders. Fine as a target, but say so. |
| Formatting | — | The blank lines inside the decisions table break it, so D2–D5 don't display as a table, and D2's answer sits outside the columns. |

### The big lesson: user input vs system data

This is the most important thing to fix, and it's exactly where Phase 2 (database design) starts.

| The rider **taps** (input) | The system **records** (automatic) |
|---|---|
| Availability (fuel dey / no fuel) | Who reported (Rider #482) |
| Maybe: queue (short / long) | When (timestamp) |
| Maybe: price | Which station (from GPS or choice) |
| | Number of confirmations |

Your D2 should list only the left column, with at most 3–4 things, and it must match S2.

### What to fix (all in the spec)

1. **Add 2–4 acceptance criteria to S2 and S3**, in Given/When/Then form like S1. Questions to help: How many taps at most? What if he isn't signed in? What if there's no network at the pump? What does the station list show straight after he reports?
2. **Redo D2** using only what the rider taps, and make it match S2.
3. **D4:** add a fallback for when GPS fails or is refused, or explain why you're dropping it.
4. **D5:** decide how *time* changes what counts as a dispute.
5. **Metrics:** fill in return use, and mark which targets are guesses.
6. **Fix the decisions table** (remove the blank lines between rows).

---

## 🎁 Bonus round (2026-11-28)

At your request, the mentor completed the 6 spec fixes in [docs/mvp-spec.md](docs/mvp-spec.md) (now v0.2). Your own decisions were kept where they worked: 3 hours, sign-in to report, GPS first.

**Before Lesson 4, answer in your own words (2–3 lines each, no tools):**

**B-1.** Why does a newer "no fuel" report replace an older "fuel dey" report, instead of being treated as a dispute?

> _Your answer:_ This is happens when a fuel dey report is way passed the 3 hours timeline for frequency/ freshness and it becomes stale and it can accepted another report either fuel dey or no fuel. In case of when the report is fresh it becomes a dispute of the number of fuel dey reports against no fuel reports for that particular statio.

**B-2.** Why is "who reported it" not something the rider taps, even though it appears on every report?

> _Your answer:_ Who reported it should be a concern, it's not a social media platform for riders. The real relevance is the data on the availability of fule and the confirmed proximity.

### 📝 Bonus round review (mentor, 2026-11-30)

**B-1: partly right.** You linked it to freshness (stale reports can be replaced), and you suggested an alternative design: count "fuel dey" votes against "no fuel" votes. Counting is a real design option, but it fails here. **The core reason is that the world changes.** A station can have fuel at 9am and run out at 11am. Imagine 5 riders reported "fuel dey" in the morning and 1 rider reports "no fuel" at noon. A vote count says 5 to 1, "fuel dey", but the noon rider is the one telling the truth. For something that changes over time, **the newest report describes the newest reality.** That's why the spec treats only *close-together* opposite reports (less than 30 minutes apart) as a dispute.

**B-2: missed the point, but raised a fair one.** You're right that identity isn't the main value; the fuel data is. But the question was why the rider doesn't *tap* it. The answer: **the system already knows who is signed in.** When a rider signs in, the app gets proof of who they are, and every request carries that proof automatically. If the rider typed their own name or ID, it would be slower, and anyone could pretend to be someone else. This is called **authentication**, and it's why D3 (sign in to report) gives us accountability. We still need "who reported it" for that reason, and later for reputation.

---

---

## 🛠 Exercise 4: Follow a request through the system

Read Lesson 4 first (in [LESSONS.md](LESSONS.md)). Short answers are fine. Use your own words.

**4-1. A rider taps "No fuel". What happens next?**
Write 4–6 short steps, from the tap until the next rider sees "No fuel · just now".
For each step, say what happens: what the phone sends, what the server checks, what gets saved.
Start like this: *"1. The phone sends a message to the server saying…"*

> _Your answer: _ 1\. The phone sends a message to the server saying the rider reported that a particular station has no fuel.

2\. The server checks if the rider is signed in and verifies their authentication token.

3\. The server checks if the station exists and if "No fuel" is an allowed availability option.

4\. If everything is valid, the server records the report, including the station ID, rider ID and the time the report was made.

5\. The server saves the report in the PostgreSQL database through Supabase and sends a success response to the phone.

6\. When another rider opens the app, the phone requests the station information from the server. The server fetches the latest report from the database and returns it, so the next rider sees "No fuel · just now"

**4-2. Where should the 3-hour rule go?**
The rule is: "a report is old after 3 hours". Should the code for this rule be:
- on the rider's phone (the browser),
- on the server, or
- in the database?

Pick one and say why. *Hint: someone can send requests without using our app.*

> _Your answer:_ The rule should be on the **server** because the server is responsible for enforcing business rules. Someone can bypass the app and send requests directly to the API, so we cannot rely on the browser to enforce the 3-hour rule. The server ensures the rule is applied consistently for every rider.

**4-3. Which code should the server send back?**
Pick from: `201`, `400`, `401`, `404`, `500` (see the table in Lesson 4).

- a) A rider's sign-in has expired, and he taps "Fuel dey".
- b) The app sends "plenty" instead of "fuel dey" or "no fuel".
- c) The database is down.

> _Your answer:_   a) **401** – The rider's sign-in has expired, so they are no longer authenticated.

b) **400** – The app sent an invalid availability value ("plenty").

c) **500** – The database is down, so the server cannot complete the request.

**4-4. Read a real documentation page.**
Open this page: https://supabase.com/docs/guides/database/postgres/row-level-security

Answer in your own words, one line each:
- What is RLS?
- Our server already checks everything. Why turn RLS on as well?

> _Your answer:_  - What is RLS? RLS (Row Level Security) is a security feature in PostgreSQL that controls who can view, insert, update or delete specific rows in a database.

- Why turn RLS on as well? It provides an extra layer of security in case someone bypasses our server or accesses the database through another tool. It ensures that only authorised users can access the data they are allowed to.

## 📝 Exercise 4 review (mentor, 2026-12-08)

**Score: 9/10. Your best exercise so far.** Every answer is correct, clear, and in the right order.

| Q | Verdict | Notes |
|---|---|---|
| 4-1 | ✅ | Clear steps across every layer. Best detail: in step 4 the server records the rider ID and the time itself, without trusting the phone. **Two small additions:** the server replies **`201 Created`**, and in step 6 it also applies rule D5 (a newer "no fuel" replaces an older "fuel dey" if they're more than 30 minutes apart). |
| 4-2 | ✅ | Right answer, right reason. **A detail:** the rule runs when someone *reads* the list. The server compares each report's time with "now". The phone may show "25 mins ago", but it doesn't decide what's fresh. |
| 4-3 | ✅ | All three correct: 401, 400, 500. |
| 4-4 | ✅ | Correct, and in your own words. **A real-world detail:** Supabase has a powerful *service role* key that skips RLS completely, and our server may use it. So RLS mainly protects against someone using the **public key**, which ships inside the app where anyone can find it. That's why RLS still matters. |

---

## 🛠 Exercise 5: Design the database

Read Lesson 5 first (in [LESSONS.md](LESSONS.md)). Short answers are fine. Use your own words.

**5-1. Design the `reports` table.**
Use the `stations` table in Lesson 5 as your example. List each column like this:

| Column | Type | Required? | Why |
|---|---|---|---|
| id | uuid | yes | unique id for each report |
| … | | | |

*Hint: include what the rider taps (decision D2 in the spec) and what the system records by itself.*

> _Your answer:_

| Column       | Type        | Required? | Why                                                                           |
| ------------ | ----------- | --------- | ----------------------------------------------------------------------------- |
| id           | uuid        | yes       | Unique ID for each report (primary key)                                       |
| station_id   | uuid        | yes       | Identifies the station being reported on (foreign key)                        |
| rider_id     | uuid        | yes       | Identifies the rider who submitted the report (foreign key)                   |
| availability | text        | yes       | Fuel dey or No fuel                                                           |
| queue        | text        | no        | Short or Long                                                                 |
| price        | numeric     | no        | Reported fuel price per litre                                                 |
| created_at   | timestamptz | yes       | Date and time the report was submitted (recorded automatically by the system) |



**5-2. How does the app know a station's status?**
Rainoil has 4 reports today: "fuel dey" at 8am, 9am and 10am, then "no fuel" at 11am.
What does the list show right now, and which report(s) does the server look at to decide? Answer in 2–3 lines.

> _Your answer: _ The app shows "No fuel" because the latest report was submitted at 11am. The server looks at the most recent report within the 3-hour freshness window to determine the station's current availability.

**5-3. Where do confirmations go?**
A rider taps "Confirm" on a report. Should we:
- a) add a number column `confirmations` to the `reports` table, or
- b) make a new `confirmations` table, with one row per confirm?

Pick one and say why. *Hint: what if the same rider taps "Confirm" twice?*

> _Your answer:_ Create a separate confirmations table.

Why: Storing only a number in reports doesn't tell us who confirmed a report. A separate table lets us record which rider confirmed which report and when.

**5-4. Hiding a bad report.**
The admin hides a fake report. We never erase it. Which 3 columns would you add to `reports` to record the hiding?
Start like this: *"1. hidden_at, which saves…"*

> _Your answer: 
1. hidden_at (timestamptz), which saves the date and time the report was hidden.
2. hidden_by (uuid), which saves the ID of the admin who hid the report.
3. hidden_reason (text), which saves why the report was hidden.

## 📝 Exercise 5 review (mentor, 2026-12-12)

**Score: 9/10.** A clean, correct design. You're thinking like a backend engineer now.

| Q | Score | Notes |
|---|---|---|
| 5-1 `reports` table | 9/10 | Every column needed, correct types, and you separated what the rider taps (availability, queue, price) from what the system records (ids, time). **Two additions:** (1) **checks** on the allowed values, e.g. `availability` must be `fuel_dey` or `no_fuel`, and `price` must be more than 0. (2) Spec story S2 says an offline report keeps *the time the rider tapped it*. So you need **two times**: `reported_at` (from the phone, when he tapped) and `created_at` (from the server, when it arrived). Since we never trust the client, the server rejects a `reported_at` in the future or more than a few hours old. |
| 5-2 Station status | 9/10 | Correct: "No fuel", from the newest report, inside the 3-hour window. Nice that you didn't count the three morning reports as votes. **To be complete:** 11am vs 10am is 60 minutes apart, so by rule D5 the newer one simply wins. And after 2pm, even the 11am report is too old, so the list shows "No recent info". |
| 5-3 Confirmations | 8/10 | Right choice, right main reason: a counter can't say *who* confirmed or *when*. **You skipped the hint:** with a table, the database can refuse a second confirm from the same rider, using a *unique* rule on (report_id, rider_id). A counter can't stop that. And the confirmation count is then **worked out** by counting rows, as in Lesson 5.6. |
| 5-4 Hiding | 10/10 | Perfect: when, who and why, with the right types. `hidden_by` points to the admin's id in `riders`. |

---

## 🛠 Exercise 6: Design the API

Read Lesson 6 first (in [LESSONS.md](LESSONS.md)). Short answers are fine. Use your own words.

**6-1. Pick the right request.**
For each action, write the method and address from the table in Lesson 6.3.

- a) A rider opens the app and sees the station list.
- b) A rider at a dry station taps "No fuel".
- c) The admin hides a fake report.
- d) A rider opens one station to see its history.

> a) `GET /api/stations?area=…`
> b) `POST /api/reports`
> c) `PATCH /api/admin/reports/:id/hide`
> d) `GET /api/stations/:id`

**6-2. Write the contract for confirming a report.**
The request is `POST /api/reports/:id/confirmations`. Use the `POST /api/reports` example in Lesson 6.4 as your model, and answer these 3 things:

- **Who can call it?**
- **What does the app send?** *Hint: the report id is already in the address, and the server already knows who the rider is.*
- **What can come back?** List 4 status codes and when each happens. *Hint: what if he already confirmed it?*

> - **Who can call it?** Signed-in riders only.
> - **What does the app send?** An empty request body. The server already knows the rider from the authentication token and the report from the URL.
> - **What can come back?**
>   - `201 Created`: confirmation saved successfully.
>   - `401 Unauthorized`: rider isn't signed in.
>   - `404 Not Found`: report doesn't exist.
>   - `409 Conflict`: rider has already confirmed the report.

**6-3. The same report arrives twice.**
The server gets two reports with the same `clientReportId`. What should the server do, and what should it send back to the phone?

> The server should check the `clientReportId`. If it has already saved a report with that ID, it should not create another one. It should return the already-saved report to the phone.

**6-4. 401 or 403?**
A normal rider (not an admin) calls `PATCH /api/admin/reports/:id/hide`. Which code should the server return, 401 or 403? Say why in one line.

> `403 Forbidden`. The server knows the person is signed in, but they don't have admin permission to hide reports.

---

## 📝 Exercise 6 review (mentor, 2026-12-18)

**Score: 9/10.** Everything is correct. You worked through it with ChatGPT's guided questions, which is a good way to learn. The real test is explaining each answer without help, and these answers show you understand the ideas.

| Q | Verdict | Notes |
|---|---|---|
| 6-1 | ✅ | All four correct. |
| 6-2 | ✅ | Empty body is exactly right: the id comes from the address, the rider from the token. **Two extra cases to decide:** can a rider confirm *his own* report? (Probably not, which would be `403`.) And confirming a *hidden* report should return `404`, as if it doesn't exist. |
| 6-3 | ✅ | Correct: don't save it twice, send back the saved report. **Detail:** reply `200 OK` rather than `201 Created`, because nothing new was created this time. Either way, the phone gets a success and stops retrying. |
| 6-4 | ✅ | `403`, for exactly the right reason. |
