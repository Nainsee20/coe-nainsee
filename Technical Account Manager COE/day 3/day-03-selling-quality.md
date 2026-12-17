# Part 1 · Day 3 — Selling Quality: Making the Case for Craft

**Date completed:** 2026-11-30 · **Time spent:** ~4 hours

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Explains why a quality claim needs evidence | Yes | [Saying quality proves nothing](#saying-quality-proves-nothing) |
| Names evidence a client can check | Yes | [Proof a client can check](#proof-a-client-can-check) · [Exercise 1](#exercise-1-every-vendor-says-they-deliver-quality) |
| Explains the cost of poor quality in business terms | Yes | [What poor quality really costs](#what-poor-quality-really-costs) |
| Retells Fowler's quality argument for a non-technical buyer | Yes | [Fowler's argument in plain words](#fowlers-argument-in-plain-words) |
| Answers the quality objection with evidence | Yes | [Exercise 1](#exercise-1-every-vendor-says-they-deliver-quality) |
| Justifies rates with outcomes in a role-play | Yes | Script prepared in [Exercise 2](#exercise-2-role-play-on-higher-rates) |

## Key learnings

### Saying quality proves nothing
- Every software company says it delivers quality. It's like every restaurant saying "fresh ingredients": the word has lost its meaning, so clients ignore it.
- What clients actually worry about: missed deadlines, surprise bills, things breaking, and a team that keeps changing.
- A claim asks the client to trust us. Evidence lets the client check for themselves.
- My rule: **no quality claim without one fact behind it.** If I can't name the fact, I don't make the claim.

### Proof a client can check
DORA is an industry-standard set of five measures of how well a software team delivers. The research behind it is in the book *Accelerate*, which is on Incubyte's Inspiration page.

| Measure | In plain words | Why the client cares |
| --- | --- | --- |
| Change lead time | How long until a requested change reaches real users | They get value sooner |
| Deployment frequency | How often updates are released | Small, frequent updates are safer than rare, big ones |
| Failed deployment recovery time | When something breaks, how fast it's fixed | Less time their business is affected |
| Change fail rate | Share of updates that cause a problem | How often a release hurts them |
| Deployment rework rate | Share of updates that are unplanned fixes, not planned work | How much budget goes to fixing instead of building |

Other proof a client can check:
- **Bug trends:** are problems going down over the months, even as more gets built?
- **Pod stability:** does the same team stay on the account, so knowledge isn't lost?
- **Past clients:** references who will take a call and vouch for us, and Incubyte's published case studies.

The strongest offer: *"You can watch these numbers from day one."* Being willing to be measured shows confidence.

### What poor quality really costs
| Problem | What it costs the business |
| --- | --- |
| Bugs and rework | Paying twice for the same thing |
| Slow delivery | Money arrives later, and competitors get there first |
| Messy work under the hood (technical debt) | Every new feature costs more than the last |
| Outages | Lost sales and unhappy customers |
| People leaving the team | Paying to train new people, and knowledge walks out |

Key line: **the hourly rate is the price, but the real bill is rate × hours × rework × delay.**

### Fowler's argument in plain words
Usually we think better quality costs more, like a better phone or a better car. Martin Fowler says software works the other way: good quality actually makes it cheaper.

- Software has two kinds of quality. One the client can see (screens, bugs), and one they can't (how clean the code is inside). Clients don't see the inside, so it feels like something not worth paying for. But that hidden part decides how fast and cheap every future change will be.
- A messy team looks faster at the start. After that, every new change takes longer, things break, and time goes into fixing instead of building.
- A clean team keeps the mess under control, so new features stay fast and cheap to add.
- This catches up quickly, within weeks, not years. So cutting corners doesn't pay off even on small projects.
- **The kitchen story:** one kitchen cleans as it cooks, the other skips cleaning to serve faster. The messy one looks quicker at first, but by the dinner rush it's slow, sending dishes back and can't find anything.

The data backs this up: a later study, Code Red (Tornhill and Borg, 2022), found that messy code had 15 times more bugs, and fixing problems in it took more than twice as long.

What this means for me with clients: our higher rate pays for the clean work that keeps their future costs low.

## Exercises

### Exercise 1: Every vendor says they deliver quality
**Client says:** *"Every vendor says they deliver quality."*

**My answer:**
"You're right, everyone says it, so the claim alone means nothing. Don't take our word for it. Judge us on proof: talk to our current clients, look at our delivery record, and let's agree on measurable quality metrics up front."

| What we promise | The proof | How you can check it |
| --- | --- | --- |
| Our updates are small and safe | How often we release and how fast changes go live | Access to our delivery dashboard from week 1 |
| Our updates rarely break things | Our failure rate and rework rate over the last 6 months | The same dashboard, plus a monthly incident report |
| If something breaks, it's fixed fast | Our recovery time | A write-up of every incident |
| Bugs don't pile up as we build more | Bug count over time vs. features delivered | Your own bug tracker, which you see live |
| The team you meet is the team you keep | How long people stay on our accounts | Compare the team list in month 1 and month 6, or call a reference |

> "If these numbers don't hold after the second month, you'll see it before we tell you."

I don't have real pod numbers yet, so this answer uses the type of evidence, not figures. Which numbers we're allowed to share is in my open questions.

### Exercise 2: Role-play on higher rates
**Objection:** "Your rates are higher than other vendors." (Me = Incubyte; client = head of engineering)

> **Client:** You're about 30% more expensive per hour than the others.
>
> **Me:** Fair point. Are you comparing the hourly rate, or the total cost to get a feature built and working?
>
> **Client:** Yes, our budget is in hours.
>
> **Me:** Understood. The hourly rate is the price; the real cost you incur is rate × hours × rework × delay. Here's an example:

| | Cheaper vendor | Us |
| --- | --- | --- |
| Rate per hour | $40 | $52 (+30%) |
| Hours to build a feature | 100 | 90 |
| Extra hours for rework | +40% → 140 hrs | +10% → 99 hrs |
| **Total cost per feature** | **$5,600** | **$5,148** |
| Ready for users | Later | Sooner |

*The numbers are examples, not real company data.*

> **Me:** And that's just the first feature. With messy code, each next feature gets more expensive. With clean code, the cost stays flat, so the gap grows in your favour.
>
> **Client:** Those are your numbers, though.
>
> **Me:** Exactly, and that is why I don't want you to take them on trust. Try us for 6–8 weeks and watch our numbers. If the results don't justify the rate, you'll have the data to walk away.
>
> **Client:** What if we just want cheaper?
>
> **Me:** Then we may not be the right fit, and that's OK. But if hitting dates and not paying twice matters, the hourly rate is the cheapest part of the decision.

**How it went:** the role-play with Akash helped me understand what kind of objections and push back we see in our conversations with the customers. What are the things we should keep in mind before agreeing to a counter offer by the customer considering every penny cut affects our margins. Also, I understood edgecase negotiations where agreeing to slightly lower price now to get a larger margin in long run is acceptable considering we have a agreed timeline on the higner rates.

## Reflection
The biggest shift for me was realising that when there's no product to demo, what we're really selling is a commitment: quality, delivery speed and affordable maintenance. A commitment on its own is just another claim, so it has to be backed by something the client can check.

I also understood why a higher hourly rate isn't the full picture. It can look expensive at first, but a team that delivers fast and clean ends up costing less over the life of the project. Clean code is easier to change and cheaper to maintain, while a faster but messier build keeps charging the client later through rework and slower features. The kitchen story made this click for me.

Finally, I learned that our strongest argument isn't what we say but what our teams have already shown on similar engagements. That's also my main gap right now: I don't yet know which real numbers I'm allowed to share, which is why it's my first open question.

## AI use
- I used Claude (Cowork) to draft the key learnings, the evidence table in Exercise 1 and to put Fowler's argument in plain language.
- I checked the DORA measures against the official guide (it now has five, not four) and checked the cost table maths.
- The cost table uses example numbers, labelled as such, not real company data.
- I wrote down my key takeaways and used Claude to shape them into the reflection.

## Open questions
1. Which of our real delivery numbers are we allowed to share with clients, and how (ranges, anonymised)?
2. Do we have a dashboard we can give clients access to?
3. How do we answer this objection when a client has no numbers of their own to compare against?

## Changes after review
- 2026-12-01: Removed the template instructions and placeholder markers. Marked the role-play criterion as Partly until I've run it with my buddy. Added Incubyte's Inspiration page and case studies as evidence sources.
- 2026-12-02: Rewrote Fowler's argument in my own words and credited the 15× / 2× figures to the Code Red study (Tornhill and Borg, 2022), not Fowler. Rewrote the reflection from my key takeaways. Reworded parts of the Exercise 2 script. Fixed typos and formatting.

---
