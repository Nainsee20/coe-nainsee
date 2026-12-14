# Account Management Top up · Day 1 — Account Financials: Forecasting & Margin Tracking

**Date completed:** 2026-12-14 · **Time spent:** 3 hours

*Builds on COE Day 4: that day was about understanding margin, this one is about tracking and forecasting it every month.*

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Explains bottom-up forecasting for a services account | Yes | [Bottom-up forecasting](#bottom-up-forecasting-for-a-services-account) |
| Names the inputs to a pod forecast | Yes | [Inputs to a pod forecast](#the-inputs-to-a-pod-forecast) |
| Spots the signals of slipping margin | Yes | [Signals that margin is slipping](#signals-that-margin-is-slipping) |
| Uses leading indicators to anticipate change | Yes | [Leading indicators](#study-leading-indicators-for-an-account) |
| Builds a three-month forecast with joiners and leavers | Yes | [Practice](#practice-three-month-forecast-for-a-pod-of-five) · [spreadsheet](day-01-three-month-pod-forecast.csv) |
| Shows the margin impact of a discount and unbilled time | Yes | [Exercise 1](#exercise-1-margin-a-10-discount-and-one-engineer-unbilled) |
| Summarises the forecast and its main risk for leadership | Yes | [Exercise 2](#exercise-2-three-line-summary-for-leadership) |

## Key learnings

### Bottom-up forecasting for a services account
A bottom-up forecast is built from the actual work and people on the account, then added up. It doesn't start from a target number and divide it out. Kantata describes three layers, built in this order:

1. **Signed work first.** Take the *remaining* value of signed SOWs, not the total contract value, and spread it over the months it will be delivered. On a T&M pod, a month's revenue = planned billable hours × bill rate.
2. **Then weighted pipeline.** Add qualified opportunities at their weighted value: opportunity value × win probability. Put it in the months it would be *delivered*, not the month it might close. A $20,000 discovery at 50% adds $10,000.
3. **Then check against capacity.** Do we have the people and skills to deliver it all? If not, the forecast that goes into the plan is the *capacity-supported* number, not the commercial total. A forecast can look strong on paper and still be more than the team can deliver.

Common mistakes the source warns about:
- treating all pipeline as certain, or using guessed probabilities instead of real win rates
- putting pipeline revenue in the month it closes rather than the months it's delivered
- counting the same thing twice, e.g. a renewal in both signed work and pipeline
- mixing up billing (when we invoice), revenue (when it counts), cash (when we're paid) and profit
- building the forecast once and never comparing it with actuals. Reforecast every month, and fix the assumptions, not just the total.

### The inputs to a pod forecast
| Input | What it means for the forecast |
| --- | --- |
| Headcount | Who is on the pod in each month, by role |
| Bill rate | The rate per hour or month for each role, from the SOW |
| Working days | Weekdays in the month: 20 to 23 days, so revenue changes month to month even with the same team |
| Leave | Planned leave days. We pay for them but can't bill them |
| Public holidays | The pod's holiday calendar. Paid, not billed |
| Ramp-ups | A joiner's first days, often shadowing or onboarding, which are frequently unbilled (the Day 4 sample SOW makes onboarding and handover overlap non-billable) |
| Roll-offs | A leaver's last day, and any handover period |
| Cost per person | Fully loaded cost per hour or month. Paid whether or not the hours are billed |

### Tracking margin month on month
Each month I'd compare forecast and actual on four numbers: **revenue, cost, margin % and billable utilisation**. One month's number matters less than the trend: margin falling two months in a row is a signal even if each month still looks fine.

NetSuite lists eight KPIs every consultancy should track. These are the ones I'd use at account level (COE Day 4 covered the first four in [Services metrics](../../Technical%20Account%20Manager%20COE/day%204/day-04-services-commercials.md#services-metrics)):

| KPI | Formula (NetSuite) | What it tells me about the account |
| --- | --- | --- |
| Billable utilisation | Hours billed ÷ 2,000-hour year (or 40-hour week) × 100 | How much of the time we pay for is earning revenue. NetSuite's rule of thumb is about four days a week with clients. Less when people are learning, more on long engagements. |
| Revenue per billable resource | Total revenue ÷ billable FTEs | Must be well above the average fully loaded cost per person. A drop can mean the wrong people on the work, or a weaker engagement. |
| Revenue per employee | Total revenue ÷ total FTE headcount | Compared with the line above, it shows whether overhead (non-billable people) is growing faster than the business |
| Project margin | (Project revenue − project cost) ÷ project revenue | The account's profitability, using the *fully loaded* cost: salary plus benefits, taxes, leave and so on, not salary alone |
| Project overrun | Estimated billable hours − actual billable hours | How good our estimates are. On fixed price it's unpaid work. Even on T&M, the client pays more than quoted, which damages trust unless they agreed to more scope, and people stay on the project longer than planned. |
| Churn rate | Customers lost in the period ÷ customers at the start × 100 | For an AM, the same idea at account level: are we losing pods or renewals? NetSuite says not all losses are equal. Losing a long-standing client matters more than losing one after a trial, and an "unforced error" (our fault) matters more than one caused by the client's own situation. |
| Days sales outstanding (DSO) | Accounts receivable ÷ total revenue × 365 | How long the client takes to pay. Over 50 days is common in services. Long engagements should be invoiced in parts, not at the end. |
| Referenceable customers | Number of clients willing to share their story | A happy, referenceable account is worth more than its revenue: it helps win the next client |

Two points from NetSuite that apply directly to forecasting:
- **Use fully loaded cost, not salary**, and recalculate it at least once a year. Simplified numbers are fine for spotting trends, but for margin the details matter, because small costs not attached to the project add up.
- **Capture every hour.** Time that is worked but never recorded or billed is "revenue leakage", and it hides the real margin.

*My forecast measures utilisation against working days minus public holidays, so it reads higher (89–98%) than it would against NetSuite's fixed 2,000-hour year (roughly 50 weeks × 40 hours). Either is fine, as long as the same definition is used every month.*

### Signals that margin is slipping
| Signal | Why it hurts margin | What I'd look at |
| --- | --- | --- |
| Unbilled time | We pay for the hours but bill nothing: waiting on client access, bench time, long handovers, goodwill work | Utilisation below plan; unbilled hours by reason |
| Rate discounts | Revenue falls but cost doesn't, so every dollar of discount comes straight off margin. NetSuite warns that once a big client gets a discount outside finance's guardrails, it's almost impossible to bring them back to a healthy margin. | Effective rate (revenue ÷ hours billed) lower than the rate card |
| A senior-heavy pod | Seniors cost more. If the client pays a blended rate, or the work doesn't need senior skills, cost rises faster than revenue. NetSuite calls senior staff on simple work a waste. | Pod mix compared with the SOW; cost per billed hour rising; revenue per billable resource falling |
| Overruns on fixed-price work | Hours beyond the estimate are unpaid | Project overrun: hours burned compared with the estimate and with % of scope delivered |

## Study: leading indicators for an account
Margin and utilisation tell me what *has* happened. Leading indicators tell me what *will* change, early enough to act.

| Leading indicator | What it warns about | What I'd do |
| --- | --- | --- |
| **Renewal dates** | After the renewal date, revenue is pipeline, not signed work. A late renewal risks a gap where engineers are unbilled. | Start the renewal conversation 60–90 days ahead. Until the renewal is signed, forecast those months as weighted pipeline. |
| **Change requests** | An approved CR adds revenue. One that's absorbed as goodwill, or still argued over, means unbilled hours. | Track open CRs and their hours. Agree before the work starts whether it's billed. |
| **Planned team changes** | Joiners need ramp-up time and leavers need handovers, so both dip utilisation. Leave and holidays dip it too. | Put every known change in the forecast now, and keep handovers short. |
| Client-side dependencies | Late access, environments or decisions leave the pod waiting (COE Day 4 and Day 7) | Raise them early, and plan other work the pod can do meanwhile |
| Invoices paid later than usual (DSO rising) | Cash or budget pressure at the client, often before they say anything | Check with their finance contact, and watch for the budget signals below |
| Client budget signals | A hiring freeze, a new CFO, or "let's revisit the budget" | Expect a request for a discount or a smaller team. Prepare the value story (COE Day 9). |

## Practice: three-month forecast for a pod of five
**Spreadsheet:** [day-01-three-month-pod-forecast.csv](day-01-three-month-pod-forecast.csv). It opens in Excel or Google Sheets, and every number is a formula, so you can change any input.

**Assumptions** (all example numbers for the fictional BrightPath Clinics pod, with the COE Day 4 rates and costs):
- A pod of five: tech lead ($60/hr billed, $30/hr cost), three engineers ($45 / $22) and QA ($38 / $18), on a signed T&M SOW to 31 March 2027.
- 8 hours a day. January has 21 working days, February 20 and March 23. One example public holiday each in January and March.
- Leave: Engineer A 3 days in January, the tech lead 2 days in February, QA 2 days in March.
- **Leaver:** Engineer C leaves after 12 February.
- **Joiner:** Engineer D joins on 1 February and shadows Engineer C for two weeks, unbilled, before taking over.
- Cost is paid for every working day the person is on the pod, including leave and holidays.

| Month | People | Billable hours | Revenue | Cost | Margin | Margin % | Utilisation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Jan 2027 | 5 | 776 | $36,200 | $19,152 | $17,048 | 47.1% | 97.0% |
| Feb 2027 | 6 (overlap) | 784 | $36,320 | $20,000 | $16,320 | 44.9% | 89.1% |
| Mar 2027 | 5 | 864 | $40,400 | $20,976 | $19,424 | 48.1% | 98.2% |
| **Quarter** | | **2,424** | **$112,920** | **$60,128** | **$52,792** | **46.8%** | **94.7%** |

*Utilisation = billable hours ÷ available hours (working days minus public holidays).*

**What it shows:**
- **February is the weak month**, even though the team is the same size. For two weeks we pay six people and bill five: Engineer D earns only $80 of margin in February.
- **March is the strongest month** because it has more working days (23), not because anything changed. This is why a monthly forecast must use real working days, not a flat 160 hours.

**Weighted pipeline and capacity check:** suppose we'd also proposed the 4-week denial early warning discovery (COE Day 9) as a fixed-price SOW: $20,000 at a 50% chance of winning, starting 1 March. That adds **$10,000** to March in the *commercial* forecast, for $122,920 in the quarter. But the pod is 98% utilised in March, with no spare people. So the **capacity-supported** forecast stays at **$112,920**, unless we add people for the discovery.

## Exercises

### Exercise 1: Margin, a 10% discount and one engineer unbilled
The margin columns are in the spreadsheet (columns N–V). The scenarios:

| | Base forecast | 10% discount on every rate | Engineer B unbilled for all of March |
| --- | --- | --- | --- |
| January margin | $17,048 (47.1%) | $13,428 (41.2%) | $17,048 (47.1%) |
| February margin | $16,320 (44.9%) | $12,688 (38.8%) | $16,320 (44.9%) |
| March margin | $19,424 (48.1%) | $15,384 (42.3%) | $11,504 (35.4%) |
| **Quarter revenue** | **$112,920** | **$101,628** | **$105,000** |
| **Quarter margin** | **$52,792 (46.8%)** | **$41,500 (40.8%)** | **$44,872 (42.7%)** |

**What it shows:**
- **A 10% discount removes 21% of the margin** ($11,292 of $52,792), because cost doesn't change. The discount comes entirely out of profit. In February it even puts Engineer D, the joiner, below zero ($280 loss).
- **One engineer unbilled for a month costs $7,920 in revenue**, and all of it comes off margin: March falls from 48.1% to 35.4%. Engineer B costs $4,048 that month and earns nothing.
- A discount is permanent: it hits every month until the next renewal. Unbilled time hits once, but it is the more likely risk.

### Exercise 2: Three-line summary for leadership
> 1. **Forecast:** the BrightPath pod is forecast at $112.9k revenue and $52.8k margin (46.8%) for Jan–Mar 2027, all from the signed T&M SOW. February dips to 44.9% because of the two-week handover from Engineer C to Engineer D.
> 2. **Main risk:** the SOW renews on 31 March. If the client asks for a 10% rate cut, margin drops to about 41% for every month after. If an engineer sits unbilled for a month (e.g. waiting on access after the client's EHR upgrade), that month's margin falls to about 35%.
> 3. **Actions:** start the renewal conversation now and defend the rate with Q1 delivery results; keep the handover to two weeks; only commit to the $20k discovery once we can staff it without pulling people off the pod.

## Reflection
The first number I'd check every month is billable utilisation, because it's where margin problems show up first. Margin tells me how the month ended, while utilisation tells me why, and early enough to do something about it. My forecast showed how directly the two are linked: one engineer unbilled for a month dropped March's margin from 48% to 35%, because we kept paying the cost while billing nothing. When utilisation drops, the next question is practical: who isn't billed, and why? Waiting on client access, a handover running long, or goodwill work nobody agreed to bill? Most of those I can fix that same week with the tech lead or the client. I'd look at margin % straight after, because some problems don't show in utilisation at all: a rate discount or a more senior, more expensive team mix lowers margin even when everyone is fully billed. In my SaaS role, product usage was my early warning for a renewal at risk. In services, utilisation plays the same role for margin.

## AI use
- I used Claude (Claude Code) to read the Kantata article, draft the key learnings, build the forecast spreadsheet, and calculate the scenarios.
- The NetSuite site blocked Claude's request, so I pasted the article in myself, and Claude added its KPIs to the margin-tracking section.
- Claude drafted the reflection from my choice of utilisation as the first number to check, and I edited it.
- All rates, costs and people are fictional example numbers, not real Incubyte or client data.

## Open questions

1. Who owns the monthly forecast for an account here, the AM or the delivery lead, and which tool do we use?
2. Is there a margin or utilisation level that triggers a conversation with leadership?
3. How far ahead of a renewal do we start forecasting it as pipeline rather than signed work?

## Changes after review
