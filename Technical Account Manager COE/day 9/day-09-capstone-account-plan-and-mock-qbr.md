# Part 1 · Day 9 — Capstone: Account Plan & Mock QBR

**Date completed:** 14 Dec 2026 · **Time spent:** 6 Hours

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Builds a complete account plan | Yes | [Account plan](#account-plan-brightpath-clinics) |
| Includes stakeholders health commercials and growth | Yes | [Stakeholders](#4-stakeholders) · [Health](#5-account-health) · [Commercials](#6-commercial-picture) · [Growth](#8-growth-opportunity) |
| Explains how the pod builds in client language | Yes | [QBR deck, slide 4](#qbr-deck) |
| Backs quality claims with evidence | Yes | [QBR deck, slides 3–4](#qbr-deck) |
| Runs a mock QBR confidently | Partly | Deck ready below. The write-up of how the mock QBR went is still to do. |
| Handles hard cost and deadline questions | Partly | Prepared answers in [Hard questions](#hard-questions). How I answered them in the mock QBR is still to do. |
| Writes a comprehensive reflection | Yes | [Reflection](#reflection) |

## Account plan: BrightPath Clinics
*BrightPath Clinics is a fictional sample client, used from Day 6 onwards. All numbers are examples, not real Incubyte or client data.*

### 1. Client overview
US outpatient group, 40 clinics in three states, growing by about 8 clinics a year. Most revenue comes from commercial insurers and Medicare. As a provider that sends claims and eligibility checks electronically, BrightPath is a HIPAA covered entity, and we work under a BAA as their business associate (Day 5).

### 2. Their goals for 2027
1. Cut claim denials caused by registration and eligibility errors by 30%.
2. Cut front-desk time per patient check-in from 9 to 5 minutes.
3. Open 8 new clinics without adding front-desk staff at the same rate.

### 3. Pain points
- Before the project, front-desk staff checked eligibility on payer portals for every patient. About 15% of checks are still manual.
- Denials are found weeks after the visit, when they're expensive to fix.
- Their in-house engineering team is small and busy with the EHR upgrade.

### 4. Stakeholders
Full map and engagement plan in [Day 6, Exercise 1](../day%206/day-06-account-planning-and-qbrs.md#exercise-1-stakeholder-map). Summary:

| Manage closely | Keep satisfied | Keep informed | Monitor |
| --- | --- | --- | --- |
| VP Revenue Cycle (sponsor), CTO | CFO, Privacy & Compliance Officer | Director of Patient Access, client Engineering Manager | EHR integration team |

**Relationship risk:** single business sponsor. Action: build a direct line to the CFO through the QBR.

### 5. Account health
| Signal | Status | Evidence (example numbers) |
| --- | --- | --- |
| Delivery | 🟢 Good | Weekly releases; change lead time 2 days; change fail rate 4%; rework rate falling for 3 months |
| Pod stability | 🟢 Good | Same 5 people for 8 months |
| Escalations | 🟡 Watch | One open: Eligibility v2 moved two weeks because of the client's EHR upgrade (Day 7) |
| Sentiment | 🟢 Good | VP Revenue Cycle a strong champion; CTO engaged; CFO not yet met directly |
| Commercial | 🟢 Good | Invoices paid within 30 days; utilisation 95% this quarter (public holidays and the 8 goodwill days on Eligibility v2 were unbilled) |
| Breadth | 🟡 Watch | Strong with 2 people, thin elsewhere |

### 6. Commercial picture
| Item | Detail |
| --- | --- |
| Contract | MSA + one time-and-materials SOW, renewal on 31 March 2027 |
| Pod | Tech lead, 3 engineers, QA (the Day 4 sample pod) |
| Monthly revenue | About $35,400 at 95% utilisation ($37,280 at full billing) |
| Monthly cost | $18,240 (the same whether hours are billed or not) |
| Monthly margin | About $17,200 (48.5%), down from $19,040 (51.1%) at full billing |
| Margin risk | Two weeks of unbilled time for one engineer cuts margin from 51.1% to 45.8% at full billing (Day 4). From today's 95%, it would fall to about 42.7%. The Eligibility v2 delay must not leave engineers waiting on the client's EHR team. |
| Change requests | EHR-upgrade delay is a client-side assumption. The extra 8 days were absorbed as goodwill rather than a CR (Day 7), which is part of why utilisation is 95%. |

### 7. Risks
| Risk | Likelihood | Impact | Action | Owner |
| --- | --- | --- | --- | --- |
| VP Revenue Cycle leaves | Low | High | Get the CFO to the QBR; build a second business contact | Me |
| EHR upgrade slips again | Medium | Medium | Weekly check with their EHR team; plan other work for the pod meanwhile | Me + tech lead |
| PHI incident | Low | Very high | De-identified test data only; access reviews each quarter | Tech lead + their Compliance Officer |
| Renewal treated as routine | Medium | High | Start the renewal conversation in the January QBR, 10 weeks before | Me |

### 8. Growth opportunity
**Claim status and denial early warning: a new problem for the same buyer.**
- Today denials are found weeks after the visit. Automated claim status checks could flag a likely denial within days, while it's still cheap to fix.
- It serves their goal #1 directly, uses the eligibility and payer connections we've already built, and has the same buyer (VP Revenue Cycle).
- Approach: raise it in the QBR as *their* problem, offer a 4-week discovery as a fixed-price SOW, then a second pod on T&M if it proves out.
- Value (to validate in discovery): if denials cost them about $25 each to rework and they see 3,000 a month, cutting them by a third saves about $25,000 a month.

### 9. Actions
| Action | Owner | By |
| --- | --- | --- |
| QBR prep call with VP Revenue Cycle | Me | 10 Jan |
| Q1 QBR with the CFO attending | Me + VP Revenue Cycle | 20 Jan |
| Eligibility v2 live | Tech lead | 29 Jan |
| Discovery proposal for denial early warning | Me + delivery lead | 7 Feb |
| Renewal SOW draft | Me | 1 Mar |

## QBR deck
Outline for the mock QBR, slide by slide.

| # | Slide | What it says |
| --- | --- | --- |
| 1 | **Your quarter** | Opens with what's changed for BrightPath: 3 new clinics, payer mix, the EHR upgrade. Question to the room: "What's changed since we last met?" |
| 2 | **Progress against your goals** | Registration-error denials down 18% (target 30%); check-in time 9 → 6.5 min (target 5); 85% of eligibility checks automatic (was 0%). Each with a trend line. |
| 3 | **Proof you can check** | The pod's delivery numbers for the quarter: 13 releases (one a week), changes live in 2 days on average, 4% of releases needed a fix, rework falling. "You can see these on the shared dashboard any time." |
| 4 | **How the pod builds** | In plain words: every feature starts with an automatic check of what "working" means (TDD), so bugs are caught in minutes, not by your front desk. Two engineers work on tricky parts together (pairing), so knowledge doesn't sit with one person. Small weekly releases are safer than big ones. *Linked to slide 3:* this is why the fail rate is 4%. |
| 5 | **What went wrong and what we changed** | The payer-format incident (Day 7): 2.5 hours, 212 manual checks, now monitored. Eligibility v2 moved to 29 Jan, and why. |
| 6 | **Risks and asks** | Confirm the EHR upgrade went live on 20 Jan as planned, so Eligibility v2 stays on track for 29 Jan; test-data access for the new clinics. |
| 7 | **Next quarter** | Your priorities first, then one idea from us: catching denials within days (growth opportunity). |
| 8 | **Mutual action plan** | What we'll do, what you'll do, by when. |

**Every quality claim has evidence:** "fast" → lead time 2 days; "reliable" → 4% fail rate; "stable team" → same 5 people for 8 months; "honest" → slide 5 shows what went wrong.

### Hard questions
**On cost:** *"Your team costs us about $35,000 a month. Another vendor quoted 30% less, and with AI, shouldn't this be cheaper anyway?"*
> "Fair question. Let's compare cost per result, not cost per hour. This quarter the pod took registration denials down 18%. If each denial costs you around $25 to rework, that's real money back every month, and it compounds as you open new clinics. A cheaper team that releases with more defects costs you in rework and front-desk time, which is the rate × hours × rework × delay point from Day 3. On AI: our engineers already use it, so you already get that speed. What you pay for is the judgement that makes it safe, especially with patient data. If you'd like, let's look at the delivery numbers together each month, and if the value isn't there, you'll see it in the data."

**On the missed deadline:** *"Eligibility v2 was promised for 15 January. Why should we trust the next date?"*
> "You're right to ask. Here's what happened: your EHR upgrade moved to 20 January, and we have to build against the new version, which takes about 8 working days. We told you 10 days before the original date, as soon as we knew. To make the next date reliable, we've agreed weekly checks with your EHR team, and I'll send you a status every Friday. If anything moves, you'll hear it from me that week, not on release day."

### How the mock QBR went
- Mock run of QBR helped me understand what is important for the customer. We talk about delivery timelines and how the work our team did supported their business outcome. We try and keep conversations focussed on the impact rather than throwing technical jargons.

## Reflection
- In a SaaS company, the QBR was built around numbers: how many releases shipped that quarter, which features were adopted, how many people were trained, and how much time and money the product saved (the ROI). The goal of the call was to get the customer to agree on those ROI numbers, because that agreement supported the renewal. 
- In consulting, the numbers still matter, but they aren't what the client remembers most. What counts is how we delivered across the whole quarter: whether we kept our commitments, raised risks early and worked as one team with theirs. That impression is formed long before the QBR. It comes from regular demos where the client saw real progress, and from no surprises during the quarter: no unexpected changes to the team, no delays they heard about late, and no deadlines that slipped without warning. If the quarter went that way, the QBR becomes a conversation about what's next rather than a defence of what happened. 
- The SaaS skill of tying work to business value still applies, but it's a summary of what the client already saw, not something to win in the room.
- Looking back across the COE, the common thread is that in services our people's time and judgement are the product. In SaaS, saying yes to a customer meant a roadmap discussion or a feature swap; here every yes is somebody's hours, so it has to go through the SOW (Day 4). I moved from protecting PII inside our own product to protecting a client's PHI while our team works inside their systems, under a BAA (Day 5). Escalations happen in both worlds, but here the roadmap is the client's own, so I'm the one who has to tell them early, with facts and options (Day 7). What carries over from my SaaS role is putting the customer's interest first and tying our work to their business outcomes. What I'm still building is the commercial side: margin, utilisation and change requests.

## AI use
- I used Claude (Claude Code) to draft the account plan structure, the QBR outline and the hard-question answers, reusing my sample client from Day 6, the pod numbers from Day 4 and the incident and escalation from Day 7.
- All client facts and numbers are fictional examples.

## Open questions
1. For a real account, which of these numbers would I get from our own systems (utilisation, margin), and who owns them?

## Changes after review
