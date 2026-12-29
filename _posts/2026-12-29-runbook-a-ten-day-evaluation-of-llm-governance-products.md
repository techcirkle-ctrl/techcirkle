---
layout: post
title: "Runbook: A Ten-Day Evaluation of LLM Governance Products"
date: 2026-12-29 00:00:00 +0000
categories: ["AI", "Security"]
tags: ["llm", "governance", "privacy", "runbook", "evaluation"]
description: "A copy-and-use runbook for evaluating two LLM governance products in ten days, with entry criteria, daily tasks, pass or fail gates and scoring."
image: "https://cdn.sanity.io/images/563mnkns/production/1187aa6b676072bffb2c6bc7a14a3e68c4236b87-1200x799.jpg"
author: "TechCirkle Editorial Team"
---

This runbook compares two external LLM governance products for data privacy in ten working days. Copy it, change the thresholds and keep the completed version as your decision record.

![Specialists reviewing test output together](https://cdn.sanity.io/images/563mnkns/production/1187aa6b676072bffb2c6bc7a14a3e68c4236b87-1200x799.jpg)

## Scope

- **In scope:** AI gateways and runtime guardrail products in the request path.
- **Out of scope:** governance and inventory platforms, and controls on employee use of public chat tools. Evaluate these separately.
- **People:** one engineer full time, one security or privacy lead part time, one product owner for questions.

## Entry criteria

Do not start until each line is true.

- [ ] One real use case is chosen, with a named owner
- [ ] The main risk is written in one sentence
- [ ] Both products are from the same category
- [ ] A non-production environment is available
- [ ] Vendors have agreed that only synthetic data will be used

## Days 1 and 2: map and prepare

1. Draw the path of one request. Mark every system that can hold a readable copy.
2. Record provider terms for the account, endpoint and model in use: retention, exceptions, region and agreement.
3. Build a labelled test set of 500 to 1,000 synthetic examples. Cover each data type, each language and difficult negatives such as order numbers.
4. Add at least 50 tool call cases, with personal data in arguments and results.

**Output:** diagram, provider terms sheet, test set.

## Days 3 to 5: install

1. Deploy both products with content logging disabled.
2. Record the time taken and every default that had to be changed for privacy.
3. Connect the use case through one internal interface, so that products can be swapped.
4. Replace the model provider with an echo service for detection tests.

**Output:** two working installations and a list of changed defaults.

## Days 6 to 8: measure

| Test | Method | Suggested gate |
|---|---|---|
| Recall by type | Run the labelled set | 0.95 for critical types |
| False positives | Run the negatives | Below 2 percent |
| Added delay | p95 under expected load | Below 150 ms |
| Log hygiene | Search logs for synthetic values | Zero hits |
| Tool calls | Run the agent cases | Seen and can be blocked |
| Failover | Disable the provider | Approved destination or error |

The gates are our suggestions. Set your own before testing, because a threshold chosen after seeing the results is a justification.

Some gaps are documented by vendors. AWS states that the Bedrock Guardrails sensitive information filter does not evaluate tool call arguments or results. If a product has a known gap, test the control you would use to compensate.

![Analyst working through data at a desk](https://cdn.sanity.io/images/563mnkns/production/fc4e0bcc5d20ecfc953dd904562234204079c387-1200x801.jpg)

## Day 9: drills

**Deletion drill.** Remove one synthetic person from every system on the diagram. Record steps, elapsed time and any vendor support needed.

**Audit drill.** Pick a random request and answer: which model processed it, where, under which policy version and which provider terms? Use only the product's records.

**Exit drill.** Export policies and logs. Check that another tool or a script could read them.

## Day 10: decide

Remove any product that failed a gate with no acceptable fix. Score the rest from 1 to 5.

| Criterion | Weight |
|---|---|
| Data path and deployment model | 25% |
| Detection on your test set | 20% |
| Agent and tool call coverage | 15% |
| Logging, retention and deletion | 15% |
| Provider and region controls | 10% |
| Contract and vendor stability | 10% |
| Developer effort and delay | 5% |

Write the decision in half a page: the choice, the reasons, known gaps, compensating controls and a review date.

## Contract checks before signature

- Notice before changes of sub-processor, region or ownership
- Exit without penalty if the product is merged into another platform
- Export of policies and logs in an open format
- Written answers on which models power detection, and who hosts them
- Deletion terms that match your own obligations

These matter more than usual in this market. Prompt Security, CalypsoAI, Lakera, Aim Security and Portkey all changed ownership between 2025 and 2026.

## After the decision

- Run the test set weekly and alert on lower recall
- Review provider terms every quarter
- Track the share of AI traffic that goes through the product
- Repeat the deletion drill twice a year

## Common reasons this evaluation fails

1. The products come from different categories, so scores mean nothing.
2. Vendors run the tests. Run them yourself.
3. Tool calls are left for later, and the first production agent bypasses the control.
4. No one has authority to approve exceptions, so teams route around the gateway.

## Background reading

The reasoning behind these steps, with market categories, provider retention and cost estimates, is in TechCirkle's guide: [compare external LLM governance solutions for data privacy](https://techcirkle.com/blog/compare-external-llm-governance-solutions-data-privacy). For help running it, [contact the team](https://techcirkle.com/contact-us).

## Frequently Asked Questions

### Can the evaluation be done in less than ten days?
Yes, if the test set already exists. Keep the drills on day 9, as they reveal the most.

### Why use an echo service instead of a real model?
It shows exactly what would have been sent to the provider, without sending anything or paying for it.

### What if both products fail a gate?
Decide whether a compensating control is acceptable, such as permissions at the tool level. If not, widen the shortlist.

### Is a recall gate of 0.95 enough?
It is a starting point. Calculate how many misses that means each month at your volume and adjust the gate for critical types.

### Who should sign the decision record?
The use case owner and the privacy or security lead, so that business need and risk are both represented.
