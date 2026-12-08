# Part 1 · Day 5 — US Healthcare Context

**Date completed:**  2026-12-08 · **Time spent:** 3 ~<hours>

## Success criteria
| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Explains how money flows between patients providers and payers | Yes | [How money flows](#how-money-flows) |
| Walks through the revenue cycle stages | Yes | [The revenue cycle](#the-revenue-cycle) |
| Explains eligibility checks and payer portals | Yes | [Eligibility checks vs payer portals](#eligibility-checks-vs-payer-portals) |
| Explains PHI and covered entities and minimum necessary | Yes | [HIPAA basics](#hipaa-basics) |
| Explains what a business associate agreement is | Yes | [Business associates and BAAs](#business-associates-and-baas) |
| Knows what FHIR is | Yes | [FHIR](#fhir) |
| Builds a healthcare glossary | Yes | [Exercise 1](#exercise-1-glossary-of-15-terms) |
| Asks sensible data and compliance questions | Yes | [Exercise 2](#exercise-2-three-questions-before-new-work-starts) |

## Key learnings

### How money flows
Four parties, and the patient is rarely the one paying most of the bill:

```mermaid
flowchart LR
    P[Patient] -- premiums --> Y[Payer<br/>insurer, Medicare, Medicaid]
    P -- copay, deductible,<br/>coinsurance --> V[Provider<br/>hospital, clinic, doctor]
    V -- claim --> C[Clearinghouse]
    C -- checked, standard claim --> Y
    Y -- payment + remittance --> V
```

- The **provider** delivers care, then bills the **payer** for most of it and the **patient** for what's left (their share).
- A **clearinghouse** sits in between, like a card network: it checks claims for errors and routes them to hundreds of payers in a standard format. Providers don't usually connect to payers directly.
- The money arrives weeks after the care. So for a provider, every error that delays or denies a claim is a cash-flow problem. That's why healthcare clients care so much about software that gets the billing data right.

### The revenue cycle
| # | Stage | What happens | What goes wrong |
| --- | --- | --- | --- |
| 1 | Scheduling and registration | Collect the patient's details and insurance | A typo here causes a denial weeks later |
| 2 | Eligibility check | Ask the payer: is coverage active, what are the copay and deductible, is prior authorisation needed? | Coverage being active doesn't guarantee the claim will be paid |
| 3 | Coding and charge capture | Turn the visit into codes: procedure codes (what was done) and diagnosis codes (why) | Coding errors are one of the top causes of denials |
| 4 | Claim submission | Send the claim (X12 837) through the clearinghouse | A **rejection** happens before the payer accepts it (format errors); a **denial** comes after the payer reviews it |
| 5 | Adjudication and remittance | Payer decides what it will pay and sends a remittance (X12 835 / ERA) explaining it | Can take days to weeks |
| 6 | Denials and appeals | Fix and resubmit admin denials (wrong code, wrong member ID); appeal clinical ones | Some "denials" are really underpayments |
| 7 | Payment posting and patient billing | Match payments to claims, bill any secondary payer, then send the patient a statement | Patients get confused between the payer's EOB and the provider's bill |
| 8 | Tracking what's owed | Watch unpaid claims by age (0–30, 31–60, 61–90, 90+ days) | Old claims get harder to collect |

### Eligibility checks vs payer portals
| | Real-time eligibility check (X12 270/271 via API) | Payer portal |
| --- | --- | --- |
| How | Software sends a standard request and gets an answer in about 1–3 seconds | A person logs into each payer's website and looks it up |
| Scale | Automatable, thousands a day | One login per session, different screens for every payer |
| Detail | Standard fields, the same for every payer | Sometimes shows extra detail the API response leaves out (e.g. claim history) |
| Best for | High-volume, everyday checks | Gaps, edge cases, small payers that don't support real-time checks |

Why it matters to a healthcare client: verification done by staff on portals doesn't scale, and errors here turn into denials. A common ask from these clients is to automate eligibility checks and only use portals for the gaps, which is the kind of work a pod could build. (Source note: the Stedi articles are from a vendor that sells these APIs, so the speed and cost claims are theirs.)

### HIPAA basics
- **HIPAA** (1996) is the US law; the **Privacy Rule** under it sets national standards for protecting health information. It's enforced by HHS's Office for Civil Rights.
- **Covered entities** are the organisations the rule applies to: (1) health plans (insurers, HMOs, Medicare, Medicaid, employer plans), (2) healthcare clearinghouses, and (3) healthcare providers that send health information electronically for standard transactions like claims and eligibility checks.
- **PHI (protected health information)** is any health information that identifies a person, in any form (electronic, paper, spoken), about their health, their care, or payment for their care. Name, address, birth date and SSN are common identifiers that make health data PHI.
- **De-identified data** (identifiers removed, or confirmed by an expert) isn't restricted. This is useful for us: test and demo data should be de-identified or synthetic.
- **Minimum necessary:** use, share or request only the least PHI needed for the purpose; not the whole record unless you can justify it. It doesn't apply to treatment by a provider, disclosures to the patient themselves, or disclosures required by law.
- Covered entities can share PHI without the patient's permission for **treatment, payment and healthcare operations**.

### Business associates and BAAs
- A **business associate** is an outside person or company that does work for a covered entity involving PHI: creating, receiving, storing or sending it. HHS's examples include billing companies, cloud providers storing PHI, IT vendors supporting systems that hold PHI, health-app developers, and clearinghouses working for a provider.
- **A software vendor building or supporting a system with patient data is usually a business associate**, so the client needs a **business associate agreement (BAA)** before sharing PHI with us.
- The BAA must say what we may and may not do with the PHI, that we'll protect it (Security Rule safeguards), and that we'll report security incidents and breaches.
- It flows down: if we use a subcontractor (or a cloud or AI service) that touches the PHI, we need a BAA with them too.
- Business associates are **directly liable** for parts of HIPAA, not only through the contract. A breach is our problem, not only the client's.

### FHIR
- **FHIR (Fast Healthcare Interoperability Resources)** is HL7's standard for exchanging health data through modern web APIs (REST, JSON, OAuth).
- Data is split into **resources**: Patient, Practitioner, Encounter, Observation, Medication, Claim and so on, each with standard fields that can be extended for local needs.
- It replaces older, harder-to-use standards (HL7 v2 messages, CDA documents) and is free to use, which is why it's become the default for new integrations and patient-facing apps.
- What this means on client calls: "We need to pull patient data from the EHR" usually means "build against a FHIR API". Worth asking which FHIR version and which EHR.
- (Source note: the planner's ONC link returns 403, so I used HL7's own FHIR overview.)

## Exercises

### Exercise 1: Glossary of 15 terms
| # | Term | In plain words |
| --- | --- | --- |
| 1 | Provider | Whoever delivers care: hospital, clinic, doctor, lab |
| 2 | Payer | Whoever pays for care: private insurer, Medicare, Medicaid |
| 3 | Clearinghouse | The middleman that checks claims and routes them to payers in a standard format |
| 4 | Revenue cycle management (RCM) | Everything from booking a visit to collecting the last dollar for it |
| 5 | Eligibility check (270/271) | Asking the payer "is this patient covered, and for what?" |
| 6 | Prior authorisation | Payer approval needed *before* certain treatments, or the claim gets denied |
| 7 | Claim (837) | The bill the provider sends the payer |
| 8 | ERA / remittance (835) | The payer's electronic explanation of what it paid and why |
| 9 | Denial | The payer refusing to pay a claim after reviewing it |
| 10 | Copay / deductible / coinsurance | The patient's share: a fixed fee per visit / what they pay before insurance starts / a percentage after that |
| 11 | EHR | Electronic health record: the provider's main clinical system (e.g. Epic, Cerner) |
| 12 | CPT and ICD-10 codes | Codes for what was done (CPT) and why (ICD-10, the diagnosis) |
| 13 | PHI | Health information that identifies a person; HIPAA protects it |
| 14 | BAA | The contract a vendor signs before handling a covered entity's PHI |
| 15 | FHIR | The modern API standard for exchanging health data |

### Exercise 2: Three questions before new work starts
1. **"What patient data will the pod need to see, and can we build and test with de-identified or synthetic data?"**
   *Why:* minimum necessary. The less PHI our engineers touch, the lower the risk for both of us, and it shapes how we set up environments.
2. **"Do we have a BAA in place for this work, and does it cover the tools and services we'd use: cloud hosting, logging, and any AI tools?"**
   *Why:* we're very likely a business associate. Every subcontractor or service that touches PHI needs to be covered before work starts.
3. **"What are your security and compliance requirements: where data must live, access and audit logging, and how fast we must report a security incident, and to whom?"**
   *Why:* these decide architecture and process from day one. Finding out after a release is expensive and damages trust.


## Reflection
In my earlier role I handled sensitive data, mainly PII (Personally Identifiable Information). In US healthcare the comparable term is PHI (Protected Health Information). It's PII linked to someone's health, treatment or payment for care, and HIPAA protects it. I also helped negotiate and sign mutual NDAs and MSAs, each with a detailed SOW. In that context the SOW covered which modules the customer subscribed to, the usage terms and conditions, and customer support with its turnaround times (TATs). Here the SOW covers the time our team invests, along with the roles we provide, how we work with the client's own teams, who can make which decisions, and how changes are agreed. On a healthcare account there's one more layer: before anyone on our team can touch PHI, the client and Incubyte must sign a Business Associate Agreement (BAA), and access is limited to the minimum we need. So the shift for me is from protecting data inside our own product to protecting the client's data while our people work inside their systems.

## AI use
- I used Claude (Claude Code) to read the HHS, Stedi and HL7 pages, draft the key learnings tables, the money-flow diagram and the first version of the glossary.
- The HIPAA definitions are checked against the HHS pages. The planner's FHIR link (ONC) returned 403, so FHIR is from HL7's official overview.


## Open questions
1. Who on our side owns HIPAA compliance? How do we make sure the team abides by it?
2. Are engineers on healthcare pods allowed to see real PHI, or do we always work with de-identified data?
3. Which AI tools are approved for use on healthcare projects?

## Changes after review
