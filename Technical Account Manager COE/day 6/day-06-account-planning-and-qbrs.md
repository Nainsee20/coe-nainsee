# Part 1 · Day 6 — Account Planning & QBRs for a Services Account

**Date completed:** 2026-12-08 · **Time spent:** ~2 hours

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Knows the parts of an account plan | Yes | [Parts of an account plan](#parts-of-an-account-plan) |
| Maps business and engineering stakeholders | Yes | [Exercise 1](#exercise-1-stakeholder-map) |
| Names health signals for a services account | Yes | [Account health signals](#account-health-signals) |
| Designs a QBR around client goals | Yes | [A QBR about the client, not us](#a-qbr-about-the-client-not-us) |
| Identifies ways to grow a services account | Yes | [Growing a services account](#growing-a-services-account) |
| Drafts a QBR agenda for a healthcare client | Yes | [Exercise 2](#exercise-2-qbr-agenda) |

## Key learnings

### Account planning with a few deep accounts
- Kapta notes that about 20% of accounts usually bring about 80% of the business. A services account manager is the extreme version: a handful of accounts, and losing one means a whole pod without work.
- So the account plan isn't a sales document; it's how I make sure I understand the client's business well enough to stay useful, and that the relationship doesn't depend on one person on either side.
- Kapta's main point: plan *proactively*. Solving problems only after they show up is the thing to avoid.

### Parts of an account plan
| Part | What goes in it |
| --- | --- |
| Client overview | Their business, how they make money, what's changing for them |
| Goals | Their goals for the year, in their words, and what we're helping with |
| Pain points | What's slowing them down or costing them money |
| Stakeholders | Who decides, who influences, who uses our work, on both the business and engineering sides |
| Health | Delivery, pod stability, escalations, sentiment (see below) |
| Commercials | Current SOWs, pods, rates, renewal dates, margin |
| Risks | What could make us lose or shrink the account, and what we're doing about it |
| Growth areas | Where we could help more |
| Actions | Who does what by when, reviewed regularly |

### Account health signals
| Signal | What I'd watch | Red flag |
| --- | --- | --- |
| Delivery | Change lead time, deployment frequency, change fail rate, rework (DORA); are sprint commitments met? | Lead time rising, more rework, missed release dates |
| Pod stability | Same people on the account month to month | Engineers rotating off, open roles, the tech lead leaving |
| Escalations | Number and severity, and how fast they're closed | Same issue escalated twice; escalations going around me to our leadership |
| Client sentiment | Champion's tone, who attends reviews, quick replies vs slow ones | Champion goes quiet, senior people stop coming, "let's revisit the budget" |
| Commercial | Invoices paid on time, utilisation, SOW renewal date | Late payments, a renewal with no conversation 60 days out |
| Relationship breadth | How many people on their side we talk to regularly | Only one contact: if they leave, so do we |

### A QBR about the client, not us
- A traditional QBR is prepared without the client, full of our metrics (what we shipped, hours burned), we do most of the talking, and it ends in an upsell. Gainsight calls all of this out as what *not* to do.
- A useful QBR starts with the client's goals and shows progress against them in their terms: "denials down 12%", not "we closed 84 tickets".
- Prepare *with* the champion, and ideally have them co-present. Ask before the meeting what's changed for them: budget pressure, re-orgs, new targets.
- Spend more time listening than presenting. End with a **mutual action plan**: what we'll do and what they'll do next quarter.
- Bring something they don't have: an industry trend or a risk we see coming.

### Growing a services account
Growth in services isn't more seats; it's one of three things:
1. **A new pod** on the same problem, because the roadmap is bigger than one team can deliver.
2. **A new problem** for the same team or buyer, e.g. after building intake, taking on claims status or denials.
3. **A new team inside the client**, e.g. their payer-integrations group hears about us from the revenue-cycle team.

All three come from delivering well and knowing the client's goals better than anyone else, not from pitching. The best entry point is a problem the client already mentioned in a QBR.

## Exercises

### Sample client used on Days 6, 7 and 9
**BrightPath Clinics (fictional):** a US outpatient group with 40 clinics. One Incubyte pod (tech lead, 3 engineers, QA) has been working for 8 months on a patient intake and eligibility platform: online registration and automatic eligibility checks before each visit. Their goals for the year: cut claim denials from registration errors, and reduce front-desk time per patient.

### Exercise 1: Stakeholder map

| Stakeholder | Side | Power | Interest | Quadrant | How I'd engage |
| --- | --- | --- | --- | --- | --- |
| VP Revenue Cycle (our sponsor) | Business | High | High | Manage closely | Fortnightly 1:1, co-owns the QBR |
| CTO | Engineering | High | High | Manage closely | Monthly check-in, architecture decisions, security sign-off |
| CFO | Business | High | Low | Keep satisfied | QBR summary in money terms: denial rate, cost per claim |
| Privacy & Compliance Officer | Business | High | Low | Keep satisfied | Involve early on anything touching PHI; they can stop a release |
| Director of Patient Access | Business | Low | High | Keep informed | Demos of new intake features; their front-desk staff are the users |
| Engineering Manager (client) | Engineering | Low | High | Keep informed | Daily contact through the pod; I join their sprint review monthly |
| EHR integration team | Engineering | Low | Low | Monitor | Heads-up before any change touching the EHR interface |

```mermaid
quadrantChart
    title BrightPath Clinics stakeholders
    x-axis Low interest --> High interest
    y-axis Low power --> High power
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed
    VP Revenue Cycle: [0.85, 0.85]
    CTO: [0.7, 0.8]
    CFO: [0.25, 0.9]
    Compliance Officer: [0.3, 0.7]
    Dir Patient Access: [0.85, 0.3]
    Client Eng Manager: [0.75, 0.4]
    EHR integration team: [0.2, 0.2]
```

**What the map tells me:** our relationship leans on the VP Revenue Cycle. If they left, we'd have the CTO but no business sponsor, so the CFO needs to hear about our results in money terms, not only through the VP. The Compliance Officer has low day-to-day interest but can block a release, which makes them easy to neglect and costly to surprise.

### Exercise 2: QBR agenda
**BrightPath Clinics: Q1 2027 business review** · 60 min · Attendees: VP Revenue Cycle (co-host), CTO, CFO (first 20 min), Director of Patient Access; from us: me, the pod's tech lead, our delivery lead.

| Time | Item | Led by | Purpose |
| --- | --- | --- | --- |
| 5 min | What's changed for BrightPath this quarter | VP Revenue Cycle | Start with their world: new clinics, payer changes, budget |
| 15 min | Progress against your goals: registration-error denials, front-desk minutes per patient, eligibility checks automated vs done on portals | Me + VP Revenue Cycle | Results in their numbers, with the trend |
| 10 min | How the pod delivered: release frequency, lead time, change fail rate, incidents and what we fixed | Tech lead | Evidence behind the results, including what went wrong |
| 10 min | Risks and asks: payer enrollment delays, EHR upgrade in January, PHI access for testing | Me + CTO | Raise risks early, agree owners |
| 15 min | Next quarter: priorities and one idea from us (automating claim status checks to catch denials earlier) | VP Revenue Cycle + me | Their priorities first; our idea framed as their problem |
| 5 min | Mutual action plan | Me | Who does what by when, on both sides |

**Before the QBR:** a 30-minute prep call with the VP Revenue Cycle to agree the goals slide and hear what they want the CFO to take away.

## Reflection
In my SaaS role, the QBR was about ROI and adoption. We showed how many people used the product and which features, how much time and effort it saved their team, and we turned those hours into money using salary equivalents. The product was the value, so usage data told the story for us. In services there's no product dashboard to point at: the value is our team's work, so the QBR has to show what the pod delivered and what that changed for the client's business. That evidence has to be built up all quarter, not pulled together the week before. At pod level that means sprint reviews and demos the client has seen, delivery metrics that improved over the quarter (lead time, defects caught early, fewer releases needing fixes), and clear links from the work we shipped to the client's goals, such as a release that went live on time or a manual process we automated. At individual level, each engineer should be able to demo what they built and explain why it mattered, which gives me real stories to use. In the QBR itself, though, I'd keep the numbers at pod level, because the client is buying the team's outcome, and some clients don't want individuals rated at all. The ROI idea from SaaS still works. It just becomes "here's what we delivered for what you invested, and here's where it moved your business". I'd show it through the work the client has already seen, not as a calculation on a slide.

## AI use
- I used Claude (Claude Code) to read the Kapta, ProductPlan and Gainsight pages, draft the tables, set up the sample client and draw the stakeholder chart.

## Open questions
1. Do we have a standard account plan template, and how often do AMs here revisit it?
2. Who usually attends our QBRs from our side: delivery lead, tech lead, leadership?
3. Can we share DORA numbers in a QBR, and in what form?

## Changes after review
