# Part 1 · Day 4 — Services Commercials & Account Profitability

**Date completed:** 2026-12-03 · **Time spent:** ~7 hours

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Explains how services revenue works | Yes | [How services revenue works](#how-services-revenue-works) |
| Compares time-and-materials and fixed-price contracts | Yes | [T&M vs fixed price](#time-and-materials-vs-fixed-price) |
| Reads an SOW and identifies assumptions and change control | Yes | [What an SOW contains](#what-a-statement-of-work-contains) · [Exercise 1](#exercise-1-reading-the-sample-sow) |
| Explains utilisation and project margin | Yes | [Services metrics](#services-metrics) |
| Calculates pod margin and the impact of unbilled time | Yes | [Exercise 2](#exercise-2-pod-margin-and-two-weeks-of-unbilled-time) |
| Handles an out-of-scope request professionally | Yes | [How scope creep shows up](#how-scope-creep-shows-up) · [Exercise 3](#exercise-3-a-client-asks-for-work-outside-the-sow) |

## Key learnings

### How services revenue works
- In SaaS, revenue comes from **seats or licences**. The product is built once and sold many times, so one more customer costs almost nothing to serve.
- In services, revenue comes from **people's time sold at a rate**: revenue = billable hours × hourly (or monthly) rate. There is nothing to "sell again". Every rupee or dollar of revenue needs a person's hours behind it.
- Our cost is mostly people: salaries plus benefits, leave and overheads (the "fully loaded" cost). A person costs the same whether or not their time is billed.
- So **an unbilled hour is lost forever**. A seat can be sold next month; an engineer's hour from last Tuesday can't. This is why utilisation matters so much.
- Growing an account means more people or more months on it, or a higher-value mix of people. It doesn't mean selling more licences.

### Time-and-materials vs fixed price
| | Time and materials (T&M) | Fixed price |
| --- | --- | --- |
| What the client pays for | Actual hours worked at an agreed rate, usually invoiced monthly | A lump sum for a defined scope and deadline, often paid by milestone |
| Who carries the cost risk | **The client**: if the work takes longer, they pay more | **Us**: if the estimate is wrong, the extra hours come out of our margin |
| Change | Easy: priorities can shift sprint to sprint | Hard: any change needs a change request and a re-estimate |
| Client involvement | High: they need to be in planning and reviews to steer the budget | Low day to day, but less control over how the work is done |
| Fits best when | Scope is uncertain or will evolve (a product after its MVP, ongoing development) | Scope is small, clear and well understood (the source suggests about two months or less) |
| Hidden risk | Client fears an open-ended bill, so we need transparency: time reports, forecasts, sprint reviews | Under budget pressure a vendor may cut corners on quality, which pushes cost back to the client later |

My takeaway: fixed price *looks* safer for the client, but the risk doesn't disappear. It moves to us, and we price it in as a buffer. T&M is cheaper when scope is uncertain, but only if we earn the client's trust with visible progress.

### What a statement of work contains
The SOW is the agreement that says what we will and won't do on an engagement. Usually it sits under an MSA (master services agreement), which holds the general legal and payment terms, while each SOW covers one piece of work.

| Section | What it says | Why it matters to me as an AM |
| --- | --- | --- |
| Objectives | Why the project exists and what it should achieve | Lets me judge whether a new request serves the goal |
| Scope and deliverables | What will be produced and by when, and what is **excluded** | The line I point to when a request is out of scope |
| Assumptions | What must hold true for the plan, price and timeline to work (e.g. client provides access by week 1, client product owner available) | If an assumption breaks, that alone can justify a change request |
| Acceptance criteria | How each deliverable is judged "done", who signs off and how long they have to review | Stops endless "not quite right" loops |
| Period of performance, estimate and payment | Timeline, milestones, price, payment schedule | The commercial base everything is measured against |
| Governance | Who can approve what | Tells me whose sign-off a change needs |
| Change control | How changes are submitted, assessed, approved and documented | Protects both sides when scope moves |

The source also stresses: be very specific about what matters and less detailed about what will change, and make the SOW a standing agenda item in client meetings, not a document nobody opens after signing.

### Services metrics
| Metric | Formula | What it tells us |
| --- | --- | --- |
| Billable utilisation | Billed hours ÷ available hours × 100 | How much of the time we pay for is actually earning revenue. NetSuite uses a 2,000-hour year; I use 160 hours a month below. |
| Project margin | (Project revenue − project cost) ÷ project revenue × 100 | Whether an engagement makes money after paying its people |
| Revenue per billable person | Total revenue ÷ billable people (FTEs) | Productivity of the team. It must be well above the average fully loaded cost per person. |
| Project overrun | Estimated billable hours − actual billable hours | How good our estimates are. On fixed price, an overrun is unpaid work. |

Two things I hadn't thought about:
- **Discounts kill margin quietly.** A big, attractive client with a discount outside the agreed limits can be almost impossible to bring back to a healthy margin later.
- **Revenue leakage:** time that was worked but never captured or billed. On T&M it's lost revenue; on fixed price it hides the real cost of the project.

### How scope creep shows up
Scope creep rarely arrives as one big ask. Signs I'll watch for:
- "While you're at it, could you also…" requests made in stand-ups or Slack, straight to an engineer, not to me.
- A request that starts small and grows each time it's discussed.
- Acceptance that keeps moving: "it's done, but can it also do X?"
- An assumption in the SOW silently breaking (late client access, a third-party API that doesn't behave as described) and the team absorbing the extra time.
- Saying yes early "to build goodwill". The source warns this teaches the client that the SOW is flexible, and that projects often go off track in the first few weeks.

A change request protects **both sides**: the client gets a clear price and timeline impact *before* committing, and we get paid for the extra work and keep the team from quietly burning hours. It should describe what changes from the SOW, how we'll deliver it, and the budget and timeline impact, and it needs written approval before work starts.

## Exercises

### Exercise 1: Reading the sample SOW
**What the SOW is:** SOW is a formal document that defines what work will be done in a project, how it will be done, and on what terms. It is usually agreed between a client and a vendor, contractor or consultancy, and it is often attached to a broader contract such as an MSA (Master Services Agreement).

An SOW usually covers:

Purpose and objectives, Scope of work, Deliverables, Timeline and milestones,Roles and responsibilities, Acceptance criteria, Pricing and payment terms, Assumptions, risks and constraints, Change management

**Assumptions.** The SOW has **no section called "Assumptions"**. They are scattered across the clauses as things the client must do. These are the ones that affect our timeline or billing:

| Assumption (where it sits) | What happens if it breaks |
| --- | --- |
| Client accepts each candidate in writing before they start or bill (2.1), and signs an Authorization Letter for each person (4c) | A slow approval means our PO sits on the bench unbilled, which is exactly the margin hit from Exercise 2 |
| Client gives access to Jira, Confluence, its collaboration platform, AI coding agents and its secure environment (2.12, 6) | The PO can't work, and onboarding (unbilled, see below) drags on |
| Client PMs are available in a daily Pacific-time overlap window, 7:00–9:30 am, for decisions (2.3, 2.6) | Work gets blocked. The SOW handles this with "provisional decisions" the PO may take and the PM may reverse |
| Client writes down the delivery KPIs, how they're calculated and their targets (2.9) | The PO is measured against targets nobody has defined |
| Client's own Project Lead confirms in writing that each PO is "ramp-certified" (2.8) | There's no time limit on this, so certification can stall |
| No access to patient health data (PHI) is needed. If it is, a Business Associate Agreement must be signed first (2.12, 6) | Defect triage that needs real data waits on a legal document |
| Engineering in the pods is partly run by other vendors, and we aren't responsible for their delivery (2.7) | Our PO's KPIs can slip because of another vendor's work |
| Holiday coverage for sprint ceremonies is agreed in advance (2.3) | Gaps in ceremonies, and friction with the client |

**The ones a client could most easily break:** slow candidate approval and slow access. Both cost us billable time we never get back. Next is **PM availability in the overlap window**: if the client's PMs keep missing it, the POs can't make the bigger decisions, and the whole point of the engagement (fewer decisions made without product) is lost.

**The change process (Section 7):**
- **What needs a change request:** any change to the requirements, any new work outside scope, the out-of-scope list (owning roadmap or pricing, talking directly to the client's customers or partners, recruiting or staffing for the client or other vendors), more than four people, or any rate change.
- **How it's approved and recorded:** the change is written up as a change request and **signed by both parties before any work starts**.
- **What it doesn't say:** who raises a change, who estimates it, how fast the other side has to answer, or what happens if they don't agree. It also doesn't name who can sign for each side.
- **Changes the client can make without a change request:** move a PO to a different pod, change the KPIs or their targets on 10 business days' notice, or ask for a PO to be replaced.

**Missing or vague compared with the guide above:**
- **No assumptions section.** As an AM I'd have to dig through the clauses to argue that an assumption broke.
- **No acceptance criteria for our service.** The service levels are said to be in "Attachment A", but there's no Attachment A in the document.
- **Placeholders left in a signed document:** the MSA date is "[DATE]", the start date is blank, the pod names are in brackets, and the onboarding terms still read "[not billable]" and "[80] hours".
- **Wrong cross-references and numbering:** decision rights are pointed to Section 2.5 but sit in 2.6; the fee terms point to 2.7 and 2.10(b) for onboarding and replacement, which are really 2.8 and 2.11(b); "Section 8" is meant to be Section 6; the lists jump straight to "(dc)", "(c)" or "(d)"; and Section 4 has two "(d)" clauses. In a dispute, wrong references weaken our position.
- **Change control is a single paragraph**, with no owner, no timelines and no template.

**What it does well:** the **decision-rights table** (2.6) says clearly, decision by decision, who decides, who recommends and who is informed. It even covers urgent decisions outside the overlap window. That's the governance section the guide asks for, and it's much clearer than a generic "who can approve what".

**The margin angle (linking to Exercise 2):** being T&M, the client carries the cost risk, but several clauses give unbilled time to us: up to 80 onboarding hours per PO, at least 10 business days of shadowing whenever a PO is replaced, and no invoicing for holidays, absence or vacancy. On a four-person account, one replacement plus holidays could cost a noticeable share of the year's margin. Keeping POs stable and staying ahead of approvals and access is how the AM protects it.

### Exercise 2: Pod margin and two weeks of unbilled time
**Sample pod** (example numbers I chose for the exercise, not real Incubyte rates or salaries). I assume 160 billable hours per person per month, and the costs are fully loaded.

| Role | People | Bill rate / hr | Cost / hr | Monthly revenue | Monthly cost | Monthly margin |
| --- | --- | --- | --- | --- | --- | --- |
| Tech lead | 1 | $60 | $30 | $9,600 | $4,800 | $4,800 |
| Engineer | 3 | $45 | $22 | $21,600 | $10,560 | $11,040 |
| QA engineer | 1 | $38 | $18 | $6,080 | $2,880 | $3,200 |
| **Pod total** | **5** | | | **$37,280** | **$18,240** | **$19,040 (51.1%)** |

**Scenario:** one engineer is unbilled for two weeks (80 hours), for example waiting on client access or between projects. We still pay them, so cost doesn't change.

| | Normal month | One engineer unbilled 2 weeks | Change |
| --- | --- | --- | --- |
| Billed hours | 800 | 720 | −80 |
| Billable utilisation | 100% | 90% | −10 points |
| Revenue | $37,280 | $33,680 | −$3,600 |
| Cost | $18,240 | $18,240 | $0 |
| Margin | $19,040 | $15,440 | −$3,600 |
| Margin % | 51.1% | 45.8% | −5.2 points |
| Revenue per billable person | $7,456 | $6,736 | −$720 |

**What this shows:**
- Every unbilled dollar comes straight off the margin, because cost stays the same. Losing ~10% of revenue removed **~19% of the month's profit**.
- One engineer earns the pod $3,680 a month in margin ($23/hr × 160). Two weeks unbilled ($3,600) wipes out **almost that engineer's entire month of profit**.
- An engineer only covers their own cost if they're billed at least ~49% of the time ($22 ÷ $45). Below that, they lose money.
- So as an AM, things like late client access, slow onboarding or a gap between SOWs aren't just delivery problems; they're margin problems. I should spot them early (an assumption about client access belongs in the SOW for exactly this reason) and plan the next piece of work before the current one ends.

### Exercise 3: A client asks for work outside the SOW
**Scenario:** we're building a customer self-service portal. Mid-sprint, the client's product head asks the team to "also add a reporting dashboard for the ops team. It's small, can you fit it in this sprint?" The SOW lists the portal features and says internal reporting is out of scope.

**My first move internally:** ask the team not to start on it yet, and get a rough size from the tech lead (say ~3 weeks for one engineer).

**My response to the client:**
> Hi Customer name,
>
> Thanks for raising the ops dashboard. I can see why it matters: it would save your ops team the manual exports they're doing today.
>
> I checked it against our SOW. Internal reporting is listed as out of scope, so it isn't covered by the current timeline and budget. I don't want the team to squeeze it in quietly, because that would put the portal release on xx date at risk without either of us deciding that.
>
> Our tech lead estimates roughly three weeks of one engineer's time. I see three options:
> 1. **Add it as a change request.** I'll send a short CR with the scope, cost and new timeline for your approval, and we start once it's signed.
> 2. **Swap it in.** If it matters more than something already planned, we drop a feature of similar size from the current scope, and the timeline and budget stay the same.
> 3. **Plan it for the next phase**, after the portal is live, when we'll have real usage data to shape the dashboard.
>
> Could we take 15 minutes on Thursday to pick one? I'll bring the CR draft so you can see the numbers.
>
> Thanks,
> Nainsee

**Why I wrote it this way:** I start with the value to them, point to the SOW as a shared agreement rather than a rule I'm enforcing, give real options instead of a "no", and make the trade-off visible before anyone commits. The change request outline I'd send has: what changes from the SOW, how we'd deliver it, cost and timeline impact, and who signs it.

## Reflection
In my SaaS role, saying yes to a customer request required an approved roadmap, and product and engineering team's forecast. It necessarily does not mean any money lost rather a feature swap. In a services account every yes is somebody's hours, and as the pod-margin exercise showed, two unplanned weeks can wipe out an engineer's whole month of profit. My instinct is to protect the best intrest of both parties, but here it has to go through the SOW: acknowledge the need, size it, and let the client choose with the cost in front of them. I also used to measure success by adoption and seat expansion; now I need to watch utilisation and margin as closely as client happiness.

## AI use

- I used Claude (Claude Code) to read the three sources, draft the key learnings tables.
- The formulas are checked against the NetSuite article. Claude calculated the pod numbers (51.1% → 45.8%);
- For Exercise 1, Claude drafted the assumptions table, the change-process summary and the list of gaps.
- I wrote the reflection comparing my past experience with new learnings.

## Open questions

1. Which contract model do most of our current accounts use, T&M or fixed price, and why?
2. What utilisation and project margin do we target for a pod, and who tracks them?
3. Who approves a change request on our side, and is there a size below which we absorb small asks as goodwill?
4. When an engineer is unbilled because a client is late with access, can we charge for that time if the SOW lists the dependency as an assumption?

## Changes after review
-
