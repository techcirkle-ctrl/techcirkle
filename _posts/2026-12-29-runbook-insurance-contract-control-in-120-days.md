---
layout: post
title: "Runbook: Insurance Contract Control in 120 Days"
date: 2026-12-29 00:00:00 +0000
categories: ["Insurance", "Project Management"]
tags: ["insurance", "contracts", "runbook", "ai", "project-management"]
description: "A 120-day runbook for insurers: rank contracts by loss, test AI extraction on 200 documents, connect one limit to live data and report the results."
image: "https://cdn.sanity.io/images/563mnkns/production/6c5e695e4484d8d23b1893389c880b64cdb99677-1200x695.jpg"
author: "TechCirkle Editorial Team"
---

This runbook takes one family of insurance contracts from scattered files to a working control in 120 days. It uses managing general agent agreements as the example. Replace the fields to use it for reinsurance or vendor contracts.

![Contract documents under review on a desk](https://cdn.sanity.io/images/563mnkns/production/6c5e695e4484d8d23b1893389c880b64cdb99677-1200x695.jpg)

## Outcome

On day 120:

- All active contracts in the family are in one place
- Key terms are stored as data and confirmed by people
- One limit is compared with live figures, and a named person receives the alerts
- One report has been used by the board, an auditor or a regulator

## Roles

| Role | Time | Responsibility |
|---|---|---|
| Owner | 50% | Decisions, scope, chasing |
| Underwriting expert | 20% | Labels, confirms limits |
| Legal reviewer | 20% | Clause meaning, amendments |
| Engineer | 100% | Extraction, integration |
| Finance contact | 5% | Premium definitions |

No owner, no start.

## Phase 1: find and rank (days 1 to 30)

1. Collect agreements from legal, underwriting, finance and email.
2. Match each one to a partner that is actually trading. Expect some surprises in both directions.
3. Rank by possible loss and not by fee.
4. Agree the field list.

Suggested fields for agent agreements:

- Parties, effective dates, signature dates
- Maximum annual premium and its definition, gross or net
- Classes of business and exclusions
- Territories
- Maximum limit of liability and policy period
- Claims settlement authority
- Reporting frequency
- Review and audit duties
- Termination and suspension rights

Several of these mirror statute. Washington State, for example, lists maximum annual premium volume, types of risk, limits of liability, exclusions, territory and policy period among the required underwriting guidelines.

**Exit gate:** a ranked list, with every trading partner matched to a signed agreement or flagged as missing one.

## Phase 2: prove the reading (days 31 to 60)

1. Select 200 documents, including amendments and poor scans. Use every document if you have fewer.
2. Have experts label each field, including "not present".
3. Run AI extraction, with a source quote required for each value.
4. Reject any quote that does not appear in the document.
5. Measure by field.

| Metric | Suggested gate |
|---|---|
| Correct when present, limits and dates | 95% |
| Invented when absent | Below 1% |
| Values with a verified quote | 100% |
| Average confirmation time | Under 30 seconds |

These gates are suggestions. Agree yours before you see the results.

**Exit gate:** accuracy reported by field, and a written decision on which fields always need a person.

![Adviser and client checking the terms of a document](https://cdn.sanity.io/images/563mnkns/production/6510aaf374c0b424b0108a6c769e6d6b7db3da02-1200x799.jpg)

## Phase 3: connect one control (days 61 to 90)

1. Choose one limit. Annual premium is a good first choice.
2. Agree the definition with finance: gross or net, currency, period.
3. Import bound premium by partner. A monthly file is acceptable at this stage.
4. Run in shadow mode and reconcile with finance.
5. Set a warning at 80 percent and an escalation at 95.
6. Test the case where the owner does not respond.

**Exit gate:** two reconciliations without unexplained differences.

## Phase 4: put it into use (days 91 to 120)

1. Route all new agreements and amendments through the new process.
2. Close the old folder to new files.
3. Add recurring duties with evidence, such as periodic on-site reviews.
4. Produce one real report.
5. Hold a review and choose the next family.

**Exit gate:** the report has been used by somebody outside the project.

## Risk log starter

- **Unsigned or missing agreements.** Escalate at once. This is a finding and not a data problem.
- **Late partner data.** Show the date of the last feed beside each figure.
- **Backdated amendments.** Store both effective and signature dates.
- **Reviewer fatigue.** Mix known answers into the queue and rotate people.
- **Scope growth.** New families wait until day 120.
- **Sensitive content.** Record which AI provider processes text and how long it keeps it.

## Metrics after go-live

- Share of agreements with limits checked automatically
- Duties completed on time with evidence
- Time to answer a portfolio question
- Agreements amended with the register updated within five days

## Budget guide

As a planning estimate, a layer with structured terms, assisted extraction and two integrations costs around 80,000 to 200,000 US dollars. A commercial contract product is a separate subscription. The first phase needs neither, so start there.

## Background

For the reasoning, including regulation, product categories and the choice between buying and building, read TechCirkle's guide to [contract management software for insurance companies](https://techcirkle.com/blog/contract-management-software-for-insurance-companies). The extraction stage is part of our [LLM integration](https://techcirkle.com/llm-integration) work.

## Frequently Asked Questions

### Can the runbook be used for reinsurance contracts?
Yes. Replace the fields with terms such as reinstatements, notice provisions, loss definitions, participating reinsurers and signature dates.

### What if we have fewer than 200 contracts?
Use all of them. Report results as counts instead of percentages when numbers are small.

### Do we need new software before starting?
No. Phase 1 can be done with a structured list. Choose software when you know which fields and controls you need.

### Why run the control in shadow mode?
Contract terms and operational data often define premium differently. Reconciling first prevents false alerts.

### What happens after 120 days?
Review results, keep the first control running and begin the next contract family with the same steps.
