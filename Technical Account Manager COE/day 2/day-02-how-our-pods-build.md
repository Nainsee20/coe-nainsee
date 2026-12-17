# Part 1 · Day 2 — How Our Pods Build: Engineering Fluency for Account Managers

**Date completed:** 2026-12-01 · **Time spent:** ~ 3 hours

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Explains the core XP practices in plain words | Yes | [XP](#extreme-programming-xp) · [Glossary rows 1–6, 13](#exercise-1-glossary-in-client-language) |
| Explains why test-first matters to a client | Yes | [Test-first](#test-first-tdd) · [Glossary row 2](#exercise-1-glossary-in-client-language) · [TDD script](#exercise-2-two-minute-explanations-for-the-coe-call) |
| Explains what a client gets from pairing | Yes | [Pair programming](#pair-programming) · [Glossary row 3](#exercise-1-glossary-in-client-language) · [Pairing script](#exercise-2-two-minute-explanations-for-the-coe-call) |
| Explains what an API is in plain words | Yes | [APIs](#apis) · [Glossary row 7](#exercise-1-glossary-in-client-language) |
| Explains CI and CD in business terms | Yes | [CI and CD](#ci-and-cd) · [Glossary rows 9–12](#exercise-1-glossary-in-client-language) |
| Explains the four DORA metrics | Yes | [DORA metrics](#dora-metrics) · [Glossary rows 17–21](#exercise-1-glossary-in-client-language) · [DORA script](#exercise-2-two-minute-explanations-for-the-coe-call) |
| Understands how Incubyte uses AI in delivery | Yes | [AI in delivery](#how-incubyte-uses-ai-in-delivery) · [Glossary row 16](#exercise-1-glossary-in-client-language) |
| Builds a plain-language glossary | Yes | [Exercise 1](#exercise-1-glossary-in-client-language) |
| Explains TDD pairing and DORA in the CoE call without jargon | Yes | Scripts prepared in [Exercise 2](#exercise-2-two-minute-explanations-for-the-coe-call). The call was good - Akash helped me understand the instances where bringing these up in customer discussions can add value and help proving Incubyte value proposition|

## Key learnings

### Extreme Programming (XP)
XP is a way of building software in short cycles with constant feedback. Its core habits are writing the test first, pairing, merging work many times a day (continuous integration), releasing in small pieces, and tidying the code as you go (refactoring). For a client, the point is that changes stay cheap even late in a project.

### Test-first (TDD)
Engineers write a small automatic check of what "working" means before they build the feature, then build until it passes. When a client asks why, the answer is: every feature arrives with proof that it works, and those checks keep running forever, so later changes don't quietly break earlier work.

### Pair programming
Two engineers work on one task together. It looks like paying twice for one task, but the client gets fewer mistakes (they're caught as they're typed), better design decisions, and knowledge that isn't stuck with one person who could leave or fall ill.

### APIs
An API is how one system offers its services to another, like a menu: "you can ask me for these things, in this format." Two systems talk by one sending a request and the other sending back an answer. For a client it means their software can connect to partners and tools without rebuilding them.

### CI and CD
- **Continuous integration:** everyone's small changes are merged and automatically checked many times a day, so problems show up within the hour instead of at the end.
- **Continuous delivery:** the software is always ready to release, so going live is a business decision, not a risky technical event.
- In business terms: faster feedback, lower release risk, and the client chooses when to launch.

### DORA metrics
DORA's research gives a client a simple health check on delivery. The original four metrics:
1. **Deployment frequency:** how often we release.
2. **Lead time for changes:** how long a finished change takes to reach users.
3. **Change failure rate:** how many releases cause a problem.
4. **Recovery time:** how quickly we fix things when a release goes wrong (DORA now calls this *failed deployment recovery time*).

In 2024 DORA added a fifth: **deployment rework rate**, the share of releases that are unplanned fixes for problems users noticed. The first two (plus recovery time) show *speed*, and the failure and rework rates show *stability*. Good teams score well on both, so a client doesn't have to choose between fast and safe.

### How Incubyte uses AI in delivery
Incubyte has published its own Claude Code plugins:
- **Bee:** guides AI-assisted development through a spec-driven, test-first workflow: understand the request, write the spec, check the design, plan the tests, build in small test-then-code steps, verify, then review. AI speeds up the work but stays inside our quality practices.
- **Learn:** a coding tutor inside the engineer's own project. It explains, quizzes and guides, while the engineer writes the code themselves.

### Spec-driven development
A clear written spec says what we'll build and how we'll know it's right. With AI, the spec is what the AI follows, and the tests check the result. Without a spec, AI guesses; with one, it's reliable and reviewable.

## Exercises

### Exercise 1: Glossary in client language
How we build, how we ship, how we measure, and how we plan.

| # | Term | In plain words | What it means for you |
| --- | --- | --- | --- |
| 1 | Extreme Programming (XP) | A way of working built on short cycles, constant feedback, and a few habits done every day: writing tests first, working in pairs, small releases, and steady tidying. | Changes are cheap to make late in the project, so you can change your mind without paying a big penalty. |
| 2 | Test-Driven Development (TDD) | Before writing a feature, we write a small automatic check that says what "working" looks like. Then we build until the check passes. | Fewer bugs reach your users, and every feature comes with proof that it works. |
| 3 | Pair programming | Two engineers work on the same task at one screen. One types, the other reviews and thinks ahead, and they swap often. | Mistakes are caught as they happen, and knowledge never sits with one person who could leave or fall ill. |
| 4 | Refactoring | Tidying the inside of the software without changing what it does, like reorganizing a kitchen without changing the menu. | The product stays easy and cheap to change in year three, not just in month one. |
| 5 | Automated tests | Checks the computer runs by itself, in minutes, every time anything changes. | Every release is checked the same thorough way, without relying on someone remembering to check. |
| 6 | Technical debt | Shortcuts taken today that make future changes slower, like interest on a loan. | Some is fine on purpose; unmanaged debt is why features slow down over time. We tell you when we take it on. |
| 7 | API | A menu one piece of software offers to another: "you can ask me for these things, in this format". A payment API lets your app take card payments without building a bank. | Your systems can connect to partners, apps and tools without rebuilding them. |
| 8 | Version control | A complete, dated history of every change to the code and who made it. | Nothing is ever lost, and we can undo any change quickly. |
| 9 | Continuous Integration (CI) | Everyone's work is combined and checked several times a day, instead of in one big merge at the end. | Problems show up within the hour they were made, while they are still cheap to fix. |
| 10 | Continuous Delivery (CD) | The product is always in a releasable state. Releasing is a business decision, not a technical project. | You choose when to go live, and a release is a non-event instead of a weekend of risk. |
| 11 | Continuous Deployment | One step further: every change that passes all checks goes live automatically. | Improvements reach customers in hours, not quarters. |
| 12 | Deployment pipeline | The automated assembly line that builds, checks and releases the software. | Releases are repeatable and fast, with no manual steps to get wrong. |
| 13 | Small releases | Shipping a little at a time, often, rather than everything at once. | You see real progress every week and can steer based on real user feedback. |
| 14 | Feature flag | An on/off switch for a feature that is already released but hidden. | You can launch to 5% of users first, or switch something off in seconds without a new release. |
| 15 | User story | One small piece of value, written from the user's view: "As a shopper, I want to save my cart so I can buy later." | Work is planned and prioritised in terms you care about, not technical tasks. |
| 16 | Spec-driven development | Writing down clearly what we will build, and how we will know it is right, before building it. With AI, the written spec is what guides the AI. | Fewer misunderstandings, and AI speed without AI guesswork. |
| 17 | Deployment frequency | How often we release changes to your users. | A sign of how quickly your ideas turn into something customers can use. |
| 18 | Lead time for changes | Time from a change being finished by an engineer to it being live for users. | How long you wait for a fix or idea to reach customers. |
| 19 | Change failure rate | Out of all releases, the share that causes a problem and needs a fix. | How safe our speed is. Fast and careless does not count. |
| 20 | Recovery time | When something does break in production, how long until it is working again. | How long your users are affected when something goes wrong. Fast recovery turns a problem into a short blip instead of a lost day of business. |
| 21 | Rework rate | Out of all releases, the share that were unplanned fixes for problems users noticed. | How much of the team's time goes on fixing instead of building new things for you. Low rework means more of your budget goes on progress. |

### Exercise 2: Two-minute explanations for the CoE call
Prepared for the CoE call. Each is written to be said out loud in under two minutes, without jargon.

**TDD (writing the test first)**
> Before our engineers build anything, they write down, in a form the computer can check, what "working" looks like. Then they build until that check passes. Think of it like agreeing on the inspection checklist before the builder starts, instead of after the house is finished. What you get: every feature arrives with proof that it works, and those checks run again every time anything changes, so new work can't quietly break old work. That's why bugs are found in minutes, not by your users.

**Pair programming**
> Two of our engineers work on one task together. One writes, the other reviews and thinks ahead, and they swap often. It can look like paying twice for one job, but it's closer to having a co-pilot. Mistakes are caught as they're made instead of weeks later, design decisions get a second opinion straight away, and at least two people know every part of your product. If someone is on leave or moves on, your project doesn't stall.

**DORA metrics**
> These are a simple health check on how we deliver, based on years of industry research. They answer four questions: how often do we release, how long does a finished change take to reach your users, how often does a release cause a problem, and how fast do we fix it when it does. The first two tell you about speed, the last two about safety. Strong teams do well on both, so you don't have to choose between fast and reliable. We can share these numbers with you regularly so you can see delivery health for yourself.

**How it went:**
- I had this discussion with Akash. The call was good - Akash helped me understand the instances where bringing these up in customer discussions can add value and help proving Incubyte value proposition.

## Reflection
The practice I found hardest to explain was Pair programming.

Pairing was hardest because a client's first reaction is "I'm paying two people for one task." The benefits (fewer mistakes, shared knowledge) are real but show up later, so they're harder to sell than the cost, which is visible straight away.

**What was new for me.** In my SaaS role the engineering team was out of sight. Customers bought a finished product, and my conversations were about features, adoption and renewals, never about *how* the software was built. I realised that in services, the way we build *is* the product. A client is paying for TDD, pairing and CI because those habits make each change cheaper and safer, so as an AM I have to explain them as clearly as I used to explain a feature.

The idea that surprised me most was continuous delivery: release becomes a business decision, not a technical event. In SaaS, release dates were set by engineering and I passed them on to customers. Here I can tell a client "you decide when to go live", and that's a stronger promise than any date.

DORA was also new to me. If I were explaining it to a customer from my old role, I'd compare it to the health score we used for accounts: a few numbers that show at a glance whether things are fine, with speed and stability side by side so nobody has to trade one for the other.

What I'd still struggle with on a client call is a follow-up challenge, such as "show me that pairing actually cut our bug count" or "what's a good deployment frequency for a team our size?" I can explain the ideas, but I don't yet have real Incubyte numbers to back them up. That's why my open questions ask how experienced AMs answer these. I am also trying to understand the projects each team and POD is working on and get more technical depth.


## AI use
- I wrote the glossary (rows 1–19) myself in the first version of this file.
- For this update, I used Claude (Cowork) to draft the Key learnings and to check the current DORA metrics (recovery time has been renamed, and rework rate was added in 2024).
- After review, Claude (Claude Code) drafted the expanded reflection from my notes. 

## Open questions
1. Do we share DORA metrics with clients directly, for example in the Monthly Readout? If so, which ones do clients find most useful?
2. How do clients usually react to pair programming when they see it on an invoice, and how do experienced AMs answer that?
3. How does an AM explain Bee to a client who's worried about AI writing their code?

## Changes after review
- 2026-12-01: Added the success criteria from the planner, key learnings, the Recovery time explanation (row 20), the fifth DORA measure, rework rate (row 21), two-minute scripts for the CoE call, reflection, AI use and open questions.
- 2026-12-08: Expanded the reflection, as the reviewer asked, with what was new for me coming from SaaS: how we build as part of what the client buys, continuous delivery making release a business decision, DORA compared to an account health score, and what I'd still struggle to answer on a client call.

---
