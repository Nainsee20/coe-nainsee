# Part 1 · Day 7 — Escalations & Hard Conversations

**Date completed:** 2026-12-09 · **Time spent:** ~1 hour

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Treats escalation as a skill | Yes | [Escalation is a skill](#escalation-is-a-skill-not-a-failure) |
| Writes a structured escalation with facts impact options and a recommendation | Yes | [Exercise 2](#exercise-2-one-page-escalation-release-slipping-two-weeks) |
| Delivers bad news early and clearly | Partly | Script ready in [Exercise 3](#exercise-3-role-play-and-follow-up). The write-up of how the role-play went is still to do. |
| Talks about incidents without blame | Yes | [Blameless postmortems](#blameless-postmortems) · [Exercise 1](#exercise-1-client-update-for-an-incident) |
| Writes a clear client update for an incident | Yes | Practice update for a sample incident in [Exercise 1](#exercise-1-client-update-for-an-incident).
| Uses the SOW to handle scope disputes | Yes | [Scope disputes](#handling-scope-disputes-with-the-sow) |
| Writes a clear follow-up after a hard conversation | Yes | Draft in [Exercise 3](#exercise-3-role-play-and-follow-up)|

## Key learnings

### Escalation is a skill, not a failure
- People avoid escalating because it feels like admitting failure, or like being difficult. The CIO article argues the opposite: escalation is how decisions get made at the right level, fast. Unresolved disagreements cost more: delays, burnout, people leaving.
- **When:** after the people involved have tried and still can't agree, with the options written down. Too early skips solutions we could have found; too late and the client feels the impact first. Time-box it.
- **To whom:** the closest shared manager. If the two sides report to different people, escalate jointly, at the same level on both sides.
- **How:** about one page: context, impact on the client and the business, options with pros and cons, what exactly we disagree on, and what decision we need.

### The structure I'll use
1. **Facts:** what happened, with dates and numbers. No adjectives.
2. **Impact:** on the client's goals, users, money or dates.
3. **Options with trade-offs:** at least two real ones, including "do nothing".
4. **Recommendation:** which option I'd pick and why, and what I need from them.

### Delivering bad news early
- A missed deadline, a production defect or a change in the pod all get worse with time. The client should hear it from me, before they notice it themselves.
- Say it in the first sentence, then the facts, then the plan. Don't bury it under good news.
- Bring options, not only the problem. Be clear about what I know and what I don't know yet, and when I'll know more.
- A change in the pod (someone leaving or rotating) is also bad news: tell the client early, with the handover plan.

### Blameless postmortems
- A **postmortem** is a written record of an incident: what happened, the impact, how it was fixed, the root causes and the actions to stop it happening again.
- **Blameless** means looking for causes in systems and processes, not people, and assuming everyone acted in good faith with what they knew at the time. If people get blamed, they hide problems, and the next incident is worse.
- Google SRE writes one when there are clear triggers: user-visible downtime above a threshold, data loss, a rollback, a long resolution time, or monitoring that missed the problem. Each one is reviewed and shared so others learn from it.
- **With the client:** I don't blame the pod ("an engineer made a mistake") and I don't blame the client ("your team gave us the wrong data"). I talk about what the *process* allowed and what we've changed. Owning it as "we" builds more trust than pointing at anyone.

### How a bug moves through a pod
| Step | What happens | What the client sees |
| --- | --- | --- |
| Report | Client, user or monitoring reports the problem | A ticket and an acknowledgement |
| Triage | Severity agreed: how many users, is there a workaround? | A first update with severity and next update time |
| Reproduce | An engineer writes a failing automated test that shows the bug (the TDD habit from Day 2) | "We've reproduced it" |
| Diagnose and fix | Find the cause, fix it until the test passes, usually in a pair | Progress update |
| Review and CI | Code review and the full test suite run automatically | — |
| Release | Small release, often the same day for urgent bugs | "Fix is live" |
| Verify and learn | Check in production; postmortem if it met the triggers | Incident update with prevention steps |

The failing test stays in the suite forever, so the same bug can't quietly come back.

### Handling scope disputes with the SOW
- A scope dispute is usually two people remembering a conversation differently. The SOW settles it without making it personal: "Let's check what we agreed."
- If it's in the SOW, we deliver it. If it isn't, it's a change request with cost and timeline (Day 4, Exercise 3). If it's unclear, I say so honestly, propose a fair split, and fix the wording in the next SOW.
- Watch the assumptions: if a client-side assumption broke (late access, a changed API), that's the strongest basis for a change request.

## Exercises

### Exercise 1: Client update for an incident

As practice, here's an update for a sample incident on the BrightPath Clinics account (fictional, from Day 6):

> **Subject: Incident update: eligibility checks failing for one payer (resolved)**
>
> Hi Dana,
>
> Here's a summary of yesterday's incident.
>
> **What happened:** from 9:10 to 11:40 ET on Tuesday, automatic eligibility checks failed for patients insured by one payer. The payer changed the format of one field in its response. Our system treated the new format as an error instead of reading it.
>
> **Impact:** 212 check-ins at 18 clinics needed a manual check on the payer portal, adding around 5 minutes per patient at the front desk. No patient data was exposed, and no claims were affected.
>
> **The fix:** we added handling for the new format, with an automated test for it, and released the fix at 11:40. All checks since then have succeeded, and we re-ran the 212 checks to confirm the results.
>
> **What prevents it recurring:** we've added an alert that fires when one payer's failure rate jumps, so we'd catch this within minutes rather than from front-desk calls. We'll also run each payer's sample responses through our tests weekly to spot format changes early.
>
> I'm happy to walk your team through it. The full RCA will be with you by Friday.
>
> Nainsee

### Exercise 2: One-page escalation: release slipping two weeks
**To:** Incubyte delivery lead · **Re:** BrightPath Clinics: Eligibility v2 release · **Decision needed by:** Thursday

**Facts**
- Eligibility v2 (automatic prior-authorisation flags) was due to go live on 15 January, as agreed in the Q4 QBR.
- On 2 January, BrightPath's EHR team moved their API upgrade from December to 20 January. Our integration has to be built and tested against the new version.
- The pod estimates 8 working days of extra work. Realistic new date: 29 January.

**Impact**
- BrightPath had planned to train front-desk staff at 40 clinics in the week of 15 January. That training has to move.
- The VP Revenue Cycle has told their CFO the feature would reduce Q1 denials. Two weeks late means roughly half a month less of that benefit in Q1.
- The cause sits with a client-side dependency, but the client will feel this as "Incubyte is late" unless we explain it early.

**Options**
| Option | What it means | Trade-off |
| --- | --- | --- |
| A. Release on 29 Jan, full scope | Build against the new EHR API, release once | Two weeks late, but done once and properly |
| B. Release on 15 Jan against the old API, rework later | Hit the date, then redo the integration after their upgrade | Date kept, but ~8 days of throwaway work and two releases to test; higher risk of defects |
| C. Release on 15 Jan without prior-auth flags for the 3 payers affected | Partial release on time, remaining payers on 29 Jan | Some value on time; staff trained on a half feature |

**Recommendation:** Option A. It's the lowest-risk path and avoids paying for the same work twice. Under the SOW, client-side API changes are an assumption, so the extra 8 days can be a change request. I'd suggest we don't charge for them, as goodwill, given the VP's pressure from their CFO.

**What I need:** agreement on Option A and on waiving the change request, by Thursday, so I can tell the VP Revenue Cycle on Friday, 10 days before the original date.

### Exercise 3: Role-play and follow-up
**Opening lines for the call** (with the VP Revenue Cycle):
> "I want to start with some bad news, so you hear it from me first. Eligibility v2 won't make 15 January. Our realistic date is 29 January. Here's why, what it means for your training plan, and what I'd recommend."

**How it went:** 
- Akash helped me point out how can we make sure that despite the current blockers what are possible work arounds, How can we make sure that we give the customer a clear picture of the impact and minimise the damage. what are the things where we can absorb charges as a goodwill.

**Follow-up email**:
> **Subject: Eligibility v2: releasing 29 January, EHR date needed by 8 January**
>
> Hi Dana,
>
> Thanks for talking this through today. Eligibility v2 will now release on Friday 29 January, because the EHR API upgrade has moved to 20 January.
>
> **What we need from BrightPath**
> - Confirm the EHR upgrade date by Friday 8 January.
> - Customer to approve our test environment access by 11 January. We're sending the request today.
>
> **What we'll do**
> - Complete the integration by Monday 25 January.
> - Send the updated training guide by 26 January, ahead of your front-desk training in the week of 1 February.
> - Send a short status update every Friday until release.
>
> **Between release and training:** v2 stays off for front-desk staff until they're trained.
>
> **If the EHR date moves again:** the release date would probably move too. I'll tell you straight away and send a revised date within two working days.
>
> **Cost:** there's no charge for the extra integration work caused by this upgrade.
>
> I know this is difficult timing for your Q1 targets, and I appreciate you working through it with us. If any of this doesn't match your understanding, please let me know by coming Monday.
>
> Nainsee

## Reflection
Escalations and changes to the delivery roadmap happen in both product and services companies, but what's at stake, and who owns the fix, is different. In my SaaS role an escalation was usually about the product: a bug, an outage, a missed SLA on a support ticket, or a feature the customer was promised that slipped to a later release. The roadmap belonged to our product team and was shared by every customer, so when it changed, my job was to explain the new date, offer a workaround, and protect the renewal. I could listen and push internally, but I couldn't change the roadmap for one customer. In services the roadmap is the client's own: it's built for them and paid for with our team's time. A delay or a change of plan affects their release dates, their budget and often their credibility with their own leadership, and the cause may sit with us (an estimate that was off, a missed defect) or with them (late access, changing priorities). That makes the AM's role more direct. I'm accountable for telling the client early, with facts, the impact and options, before they hear it from someone else. I also have to work out whether the change is a delivery problem we own or a scope change that needs a change request, so the team doesn't quietly absorb it. What carries over from SaaS is the order I'd handle it in: listen first and acknowledge the impact, then bring the facts and a plan, and agree in writing what happens next.

What escalations are about: in SaaS, product bugs, outages, SLA misses and slipped features. In services, the client's own delivery: delays, defects and changes of plan.

Who owns the roadmap: in SaaS it's shared by every customer and the AM can't change it. In services it's the client's own, and the AM is directly accountable.

Who caused it: in services, decide whether it's our delivery issue or a scope change that needs a change request. This links back to Day 4.

What carries over: listen first, then facts and a plan, then agree the next steps in writing.

## AI use
- I used Claude (Claude Code) to read the CIO and Google SRE pages, draft the key learnings, the sample incident update, the escalation and the follow-up email.
- The sample incident and the BrightPath scenario are fictional practice material, not a real client.

## Open questions
1. What's our process when an incident hits a client: who writes the postmortem, and who sends the client update?
2. Who decides whether we waive or charge a change request when the delay is caused by the client?
3. Is there a severity scale we use with clients for incidents?

## Changes after review
