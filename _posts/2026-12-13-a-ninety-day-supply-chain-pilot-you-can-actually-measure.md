---
layout: post
title: "A Ninety-Day Supply Chain Pilot You Can Actually Measure"
date: 2026-12-13 00:00:00 +0000
categories: ["Engineering", "Operations"]
tags: ["supply chain", "pilot", "metrics", "delivery", "software"]
description: "Six metrics, a week-by-week plan and clear stop rules for testing a supply chain software company with a small pilot before a larger commitment."
image: "https://cdn.sanity.io/images/563mnkns/production/59be4cdf5a8796db8bed4e776029bf3cd4afb5b2-1600x1067.jpg"
author: "TechCirkle Editorial Team"
---

![Warehouse worker recording stock on a tablet, the source of many baseline figures](https://cdn.sanity.io/images/563mnkns/production/59be4cdf5a8796db8bed4e776029bf3cd4afb5b2-1600x1067.jpg)

A proposal tells you how a company writes. A small, contained first phase tells you how it works. Before committing to a large programme with any supply chain software company, run a pilot that is designed to produce a yes, a no or a "not like this".

## Step 0: choose the problem

List the five events that cost the most money or time, give each a rough annual figure and pick the one or two that are both expensive and bounded. Good candidates have a clear trigger and a clear end, such as supplier confirmations that change expected delivery dates, or manual order entry from emails and PDFs.

Poor candidates are "improve visibility" and "optimise the network".

## Step 1: pick three metrics

Choose from this list and define each one precisely.

| Metric | What to pin down |
|---|---|
| Order cycle time | Which timestamp starts and ends it |
| Fill rate | By line, unit or order |
| Forecast error | Horizon and level of detail |
| Manual entry hours | How they are sampled |
| Expedited freight spend | What counts as expedited |
| Exceptions caught early | Caught before the customer noticed |

Report three weekly. More than that and nobody reads them.

## Step 2: baseline before building

Pull history where it exists. Where it does not, sample by hand for a fortnight. A pilot without a baseline ends in opinions.

A small config file in the repo keeps everyone honest:

```yaml
# pilot.yml - illustrative
problem: supplier date changes are found too late
metrics:
  - exceptions_caught_before_customer
  - manual_entry_hours
  - expedited_freight_spend
baseline_weeks: [1, 2]
parallel_run_weeks: [9, 10]
decision_owner: head_of_operations
```

## The twelve weeks

- Weeks 1 to 2: confirm the problem, baseline, collect anonymised sample data.
- Weeks 3 to 4: design the workflow with the users and agree what success means.
- Weeks 5 to 8: build one end-to-end slice.
- Weeks 9 to 10: run in parallel and fix what reality exposes.
- Weeks 11 to 12: measure and decide to expand, adjust or stop.

![Manager using a tablet to review warehouse logistics during a pilot](https://cdn.sanity.io/images/563mnkns/production/ba736355acba3be547ccf0c3138510c838d7f155-1600x900.jpg)

## Write the stop rules now

Agree in advance what would end or redirect the work. For example: the data needed to match records cannot be obtained; users are still keeping their old spreadsheet at week ten and cannot be persuaded why they should not; the error rate on extracted documents makes review slower than typing.

Stopping on these terms is a successful pilot. You learned something for a fraction of the price of a rollout.

## Make the output an exception list

For most pilots, the most useful screen is a ranked list of what needs a decision today.

```
RISK  PO-ref   cause                 options
high  line 3   supplier +14 days     reallocate | part ship
med   line 1   qty short             backorder  | alt source
```

It is easy to tell whether people use it, and every resolution gets recorded.

## Judge the partner too

During the twelve weeks, watch how they behave. Do they raise data problems early? Do they explain which parts are configuration and which are code? Do the people you met before signing actually do the work? Can a non-developer read the integration logs? Is there a clear answer on who owns source code and data?

## Guardrails for AI in the pilot

If the slice uses a language model to read documents, validate its output against open orders before anything is written. If it uses an agent, have it propose and a person approve. Track model cost per thousand transactions from day one. Our [agentic workflow development](https://techcirkle.com/agentic-workflow-development) and [LLM integration](https://techcirkle.com/llm-integration) pages describe how we structure these.

## Budgeting the pilot

As a planning range only, a focused module usually takes 8 to 14 weeks and often sits in the low to mid five figures in US dollars. Expanding to a multi-integration operations layer is commonly 4 to 8 months and high five to mid six figures. Schedule neither cutover near peak season or year end.

The broader buying guide, covering vendor types, capabilities and security, is here: [how to choose a supply chain software company](https://techcirkle.com/blog/supply-chain-software-company).

## Week-twelve review

Keep the final meeting short and factual. Put the baseline and the current figures side by side. List every case where the new slice was wrong and why: bad data, a missing rule, a broken connection or a genuine software defect. Each cause has a different owner and a different price to fix.

Then ask the users one question: would you object if we switched it off tomorrow? A shrug means the workflow has not earned its place, whatever the dashboard says. A firm objection, backed by better numbers, is the strongest case for funding the next slice.

Record the decision and the reasons next to the config file. Six months later, someone will ask why the programme took the shape it did.

## Frequently Asked Questions

### Why three metrics?

It keeps attention focused and stops teams choosing whichever number looks best afterwards.

### What if we have no historical data?

Sample manually for two weeks. A rough, honest baseline beats none.

### Should the pilot run on production data?

Use real data, anonymised where appropriate, and keep the old process authoritative during the parallel run.

### Is twelve weeks enough?

For one bounded slice, usually yes. If it cannot fit, the slice is too big.

### Who makes the final decision?

One named operations owner, informed by the metrics and the people who used the slice.

### What happens after a successful pilot?

Extend to the next costliest problem, reusing the integrations, and keep reporting the same measures.
