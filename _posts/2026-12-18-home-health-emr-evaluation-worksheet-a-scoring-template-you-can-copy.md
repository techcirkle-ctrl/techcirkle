---
layout: post
title: "Home Health EMR Evaluation Worksheet: A Scoring Template You Can Copy"
date: 2026-12-18 00:00:00 +0000
categories: ["Templates", "Healthcare"]
tags: ["home health", "emr", "checklist", "ai", "template"]
description: "A copy-paste worksheet for scoring home health EMRs on OASIS, PDGM, EVV, offline mobile, AI governance, APIs and three-year cost, week by week."
image: "https://cdn.sanity.io/images/563mnkns/production/046a120935d459a9598c4415dfa0e4319e9ce597-1600x1066.jpg"
author: "Ayushi Nigam"
---

![Home health clinician going over results on a tablet with an elderly woman in her home](https://cdn.sanity.io/images/563mnkns/production/046a120935d459a9598c4415dfa0e4319e9ce597-1600x1066.jpg)

This page is a working template, not an essay. Copy it into a document or spreadsheet, fill in one column per vendor, and use it to keep a home health EMR evaluation grounded in evidence rather than demo impressions.

It is written for US home health agencies dealing with OASIS, PDGM billing and EVV, and for health-tech teams helping them choose. Vendors commonly evaluated include HCHB, WellSky, Axxess, MatrixCare, KanTime and Alora, but the template is vendor-neutral.

## How to score

Score each criterion from 0 to 3:

- **0** – Missing, or the vendor could not demonstrate it.
- **1** – Present but weak, or only shown in slides.
- **2** – Demonstrated on your scenario with minor gaps.
- **3** – Demonstrated on your scenario and confirmed by a reference agency.

Multiply by the weight, then total. Weights are suggestions; adjust them to your agency.

## Section A: Clinical and compliance core (weight 3)

| Criterion | What "3" looks like | Vendor 1 | Vendor 2 | Vendor 3 |
|---|---|---|---|---|
| OASIS validation | Real-time checks plus consistency with visit notes before submission | | | |
| PDGM billing | 30-day periods, LUPA warnings, comorbidity capture, NOA tracking | | | |
| EVV | Native or state-aggregator integration that does not slow the visit | | | |
| Physician orders | E-signature workflow and aged list of unsigned orders | | | |
| Regulatory updates | New OASIS versions and PDGM changes included in subscription | | | |

## Section B: Field usability (weight 3)

| Criterion | What "3" looks like | Vendor 1 | Vendor 2 | Vendor 3 |
|---|---|---|---|---|
| Offline charting | Full start-of-care completed with no signal, synced with zero loss | | | |
| Time to document | Measured on a real visit by experienced and new nurses | | | |
| Sync errors | None during field test | | | |
| Small time-savers | Voice vitals, prior wound measurements, secure in-record photos | | | |
| Scheduling | Skills, continuity of care and drive time considered | | | |

## Section C: AI capability and governance (weight 2)

| Criterion | What "3" looks like | Vendor 1 | Vendor 2 | Vendor 3 |
|---|---|---|---|---|
| Ambient or voice notes | Structured draft mapped to fields, with patient consent captured | | | |
| OASIS consistency checks | Whole-episode review that creates tasks, not silent edits | | | |
| Referral intake | Fax and PDF extraction into intake, confirmed by a coordinator | | | |
| Source shown per suggestion | Every AI field links to its transcript or document evidence | | | |
| Clinician attestation | Required before any AI draft or OASIS response is final | | | |
| BAA coverage | Signed BAA for every model provider; no training on patient data | | | |
| Feature status | Clear split between generally available, beta and roadmap | | | |

![Home health nurse assisting an elderly man with his medication at home](https://cdn.sanity.io/images/563mnkns/production/61e92061c2efb5d9feed2a58535cc4305f44c299-1600x1067.jpg)

## Section D: Openness and data (weight 2)

| Criterion | What "3" looks like | Vendor 1 | Vendor 2 | Vendor 3 |
|---|---|---|---|---|
| FHIR resources | Patient, Encounter, Observation, CarePlan, MedicationRequest, DocumentReference | | | |
| Write support | Create and update, not read-only | | | |
| API pricing | Included in subscription, no services contract required | | | |
| Data export | All clinical, billing and audit data, documented format, no fee | | | |
| Referrals | Direct messaging and HIE connectivity in your state | | | |

## Section E: Security and vendor (weight 2)

| Criterion | What "3" looks like | Vendor 1 | Vendor 2 | Vendor 3 |
|---|---|---|---|---|
| HIPAA safeguards | BAA, role-based access, audit logs | | | |
| Certifications | Current SOC 2 or HITRUST, recent penetration test | | | |
| Uptime | Twelve-month record and service credits in contract | | | |
| References | Three agencies of similar size, state and payer mix | | | |

## Section F: Three-year cost per admission (weight 3)

List each line, then divide the three-year total by expected admissions.

```text
Licence (per patient / admission / user)  : ______
Implementation and training               : ______
Data migration (incl. historical OASIS)   : ______
Clearinghouse, EVV, e-fax fees            : ______
Integrations (payroll, HR, referrals)     : ______
Internal admin time                       : ______
Go-live productivity dip                  : ______
Add-ons (AI documentation, portal, etc.)  : ______
-----------------------------------------------
Three-year total / admissions             : ______
```

## Scripted demo scenarios

Give every vendor the same three scripts, drawn from your real work:

1. A complex start-of-care with OASIS, multiple comorbidities and wound photos.
2. A 30-day period at risk of falling under the LUPA threshold.
3. A recertification with an unsigned order outstanding.

## Reference call questions

- What is your clean claim rate?
- How many hours a week do clinicians spend documenting after visits?
- How long did go-live take, and what would you do differently?

## Four-week timeline

- **Week 1:** Must-haves, payer mix, state EVV rules, integration list; shortlist three.
- **Week 2:** Scripted demos using the scenarios above.
- **Week 3:** Field test the mobile app; reference calls.
- **Week 4:** Score, compare three-year cost per admission and contract terms; decide.

## Metrics to track after go-live

Clean claim rate, days from visit to bill, on-time OASIS submission, unsigned orders older than 30 days, LUPA rate, after-hours documentation per clinician, clinician turnover and, if AI is on, the share of AI drafts clinicians materially edit.

The reasoning behind every row is in the full article: [Best EMR for Home Health Agencies in 2026: How to Choose, Extend or Build](https://techcirkle.com/blog/best-emr-for-home-health). For agencies planning tools around their EMR, such as intake portals or AI documentation, our [custom software development USA](https://techcirkle.com/custom-software-development-usa) team delivers HIPAA-aligned builds.

## Frequently Asked Questions

### How should I weight the sections?

Start with clinical core, field usability and cost at weight 3, and AI, openness and security at weight 2. Raise AI or openness if you plan to build tools around the EMR.

### Can a vendor score 3 from a demo alone?

No. A 3 requires the criterion to be shown on your own scenario and confirmed by a reference agency.

### Why score AI governance separately from AI features?

Because a strong feature without BAAs, source citations and mandatory attestation adds audit and liability risk rather than value.

### What if two vendors finish close together?

Let field usability and three-year cost per admission decide. They affect clinicians and margins every day.

### Should I share the completed worksheet with vendors?

Sharing your criteria early helps vendors prepare relevant demos. Keep scores and pricing comparisons internal.
