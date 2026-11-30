# Day 3 — Selling Quality: Making the Case for Craft

**Date completed:** 2026-11-30 · **Time spent:** ~4 hrs

<!-- Before committing: set Part/Day numbers, date and time spent; rename to day-NN-selling-quality.md.
     Rewrite the parts marked PERSONALISE in your own words. -->

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Explains why a quality claim needs evidence | Yes | [Saying quality proves nothing](#saying-quality-proves-nothing) |
| Names evidence a client can check | Yes | [Proof a client can check](#proof-a-client-can-check) · [Exercise 1](#exercise-1) |
| Explains the cost of poor quality in business terms | Yes | [What poor quality really costs](#what-poor-quality-really-costs) |
| Retells Fowler's quality argument for a non-technical buyer | Yes | [Fowler's argument in plain words](#fowlers-argument-in-plain-words) |
| Answers the quality objection with evidence | Yes | [Exercise 1](#exercise-1) |
| Justifies rates with outcomes in a role-play | Yes | [Exercise 2](#exercise-2) |

## Key learnings

### Saying quality proves nothing
- Every software company says it delivers quality. It's like every restaurant saying "fresh ingredients" — the word has lost its meaning, so clients ignore it.
- What clients actually worry about: missed deadlines, surprise bills, things breaking, and a team that keeps changing.
- A claim asks the client to trust us. Evidence lets the client **check for themselves**.
- My rule: **no quality claim without one fact behind it.** If I can't name the fact, I don't make the claim.

### Proof a client can check
There is a well-known, industry-standard set of five measures, called **DORA**, that shows how well a software team delivers:

| Measure | In plain words | Why the client cares |
| --- | --- | --- |
| Change lead time | How long until a requested change reaches real users | They get value sooner |
| Deployment frequency | How often updates are released | Small, frequent updates are safer than rare, big ones |
| Failed deployment recovery time | When something breaks, how fast it's fixed | Less time their business is affected |
| Change fail rate | Share of updates that cause a problem | How often a release hurts them |
| Deployment rework rate | Share of updates that are emergency fixes, not planned work | How much budget goes to fixing instead of building |

Other proof a client can check:

- **Bug trends** — are problems going down over the months, even as more gets built?
- **Team stability** — does the same team stay on the account, so knowledge isn't lost?
- **Past clients** — references who will take a call and vouch for us.

The strongest offer: *"You can watch these numbers live from day one."* Being willing to be measured shows confidence.

### What poor quality really costs
| Problem | What it costs the business |
| --- | --- |
| Bugs and re-work | Paying twice for the same thing |
| Slow delivery | Money arrives later; competitors get there first |
| Messy work under the hood | Every new feature costs more than the last |
| Outages | Lost sales and unhappy customers |
| People leaving the team | Paying to train new people; knowledge walks out |

Key line: **the hourly rate is the price, but the real bill is rate × hours × re-work × delay.**

### Fowler's argument in plain words
Martin Fowler, a respected software author, argues that **good quality doesn't cost more — it makes software cheaper to build.**

- There's quality users can see (screens, bugs) and quality they can't see (how neatly the work is organised inside). The hidden kind decides how cheap future changes are.
- **The kitchen story:** two kitchens. One cleans as it cooks; the other skips cleaning to serve the first orders faster. At first the messy kitchen looks quicker. By the dinner rush it's slower, sending dishes back, and can't find anything.
- In software, the "dinner rush" arrives **within weeks, not years**. So cutting corners almost never pays off, even on small projects.
- A study he cites found problems in messy software took **twice as long to fix** and had **15 times more bugs**.
- Industry research (DORA) also shows the best teams are **both faster and more reliable** — speed and quality aren't a trade-off.

## Exercises

### Exercise 1
**Client says:** *"Every vendor says they deliver quality."*

**My answer:**
> "You're right — everyone says it, so the word alone means nothing. So don't trust the word. Here's what we'll show you instead, and you can check every one."

| What we promise | The proof | How you can check it |
| --- | --- | --- |
| Our updates are small and safe | How often we release and how fast changes go live | Live access to our delivery dashboard from week 1 |
| Our updates rarely break things | Our failure rate and emergency-fix rate over the last 6 months | Same dashboard, plus a monthly incident report |
| If something breaks, it's fixed fast | Our recovery time | We share a write-up of every incident |
| Bugs don't pile up as we build more | Bug count over time vs. features delivered | Your own bug tracker — you see it live |
| The team you meet is the team you keep | How long people stay on our accounts | Compare the team list in month 1 and month 6; call a reference |

> "If these numbers don't hold after the first month, you'll see it before we tell you."

<!-- PERSONALISE: replace with real numbers from your pod if you're allowed to share them. -->

### Exercise 2
**Role-play: "Your rates are higher than other vendors"** (Me = Incubyte; Client = head of engineering)

> **Client:** You're about 30% more expensive per hour than the others.
>
> **Me:** Fair point. Are you comparing the price per hour, or the total cost to get a feature built and working?
>
> **Client:** Our budget is in hours.
>
> **Me:** Understood. The hourly rate is the price; the real bill is rate × hours × re-work × delay. Here's an example:

| | Cheaper company | Us |
| --- | --- | --- |
| Rate per hour | $40 | $52 (+30%) |
| Hours to build a feature | 100 | 90 |
| Extra hours for re-work | +40% → 140 hrs | +10% → 99 hrs |
| **Total cost per feature** | **$5,600** | **$5,148** |
| Ready for users | Later | Sooner |

*The numbers are examples, not real company data.*

> **Me:** And that's just the first feature. With messy work, each next feature gets more expensive. With clean work, the cost stays flat — so the gap grows in your favour.
>
> **Client:** Those are your numbers, though.
>
> **Me:** Exactly — so don't take them. Try us for 4–6 weeks. You'll see our numbers live. If the results don't justify the rate, you'll have the data to walk away.
>
> **Client:** What if we just want cheaper?
>
> **Me:** Then we may not be the right fit, and that's OK. But if hitting dates and not paying twice matters, the hourly rate is the cheapest part of the decision.

**How it went (PERSONALISE):** who played the client, where they pushed hardest, what I'd do differently — e.g. ask about *their* current re-work costs first and use their numbers instead of mine.

## Reflection
<!-- PERSONALISE: rewrite in your own words, 3–6 sentences. -->
Before promising quality to a client, I'd want at least 3 months of my team's own numbers — how fast we deliver, how often things break, how fast we fix them — showing a trend, not one good week. I'd also want the bug trend, proof the team has stayed stable, and one happy client willing to take a call. If the team can't show these, the honest thing is to promise less. What was new for me: … What I'd do differently: … How this connects to my past work: …

## AI use
- Used Claude to draft notes, and rewrite them in plain language.
- Checked that DORA now uses five measures (not the old four) against the official guide.
- The cost table uses example numbers, labelled as such — not real company data.
- PERSONALISE: what I rewrote or corrected myself.

## Open questions
- Which of our real delivery numbers are we allowed to share with clients, and how (ranges, anonymised)?
- Do we have a dashboard we can give clients live access to?
- How do we answer this objection when a client has no numbers of their own to compare against?

## Changes after review
- YYYY-MM-DD: …
