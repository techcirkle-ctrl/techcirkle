---
layout: post
title: "Engineering Notes: A 90-Day Runbook From Contested Metrics to a First Prediction in Production"
date: 2026-11-30 00:00:00 +0000
categories: ["Engineering Notes", "Data Platform"]
tags: ["data engineering", "semantic layer", "analytics", "ai", "runbook"]
description: "Engineering notes on a 90-day plan covering business intelligence vs business analytics: governed metrics, one model in production and an AI pilot."
image: "https://cdn.sanity.io/images/563mnkns/production/3446a12a1635818f5f7db2cceffecfd17805a792-1600x900.jpg"
author: "TechCirkle"
---

These are working notes for teams that have been handed a vague mandate ("sort out our data, and do something with AI") and need to turn it into a sequence of work. The plan covers ninety days in three phases. It will not finish anything. It is designed to produce three concrete outputs: trusted numbers, one prediction running in production, and evidence about whether an AI layer helps.

![A data analyst reviewing a business analytics dashboard with charts and KPIs](https://cdn.sanity.io/images/563mnkns/production/3446a12a1635818f5f7db2cceffecfd17805a792-1600x900.jpg)

## Context: two workloads, one foundation

Short definitions, so the phases make sense.

- **Business intelligence (BI):** what happened, what is happening now. Exact numbers, identical for everyone. Dashboards, reports, alerts.
- **Business analytics (BA):** why, what next, what to do. Estimates with a margin of error. Forecasts, scores, optimisation.

Both sit on the same base: ingestion, a warehouse or lakehouse, transformation, governance, documentation. They split at the top.

```
BI top layer:  semantic layer -> dashboards / reports -> alerting
BA top layer:  notebooks / experiments -> feature pipelines
               -> model training + serving -> model monitoring
Shared base:   ingestion -> warehouse or lakehouse
               -> transformation -> governance + docs
```

The runbook builds the BI top layer first, then one thin slice of the BA layer, then an AI interface over the semantic layer.

## Preconditions check

Before starting, work out which side of the line you are on.

BI-first signals:

- [ ] Different teams report different numbers for the same metric
- [ ] Leadership meetings debate whose figures are right
- [ ] Reporting depends on a few people and their spreadsheets
- [ ] Basic questions about last month require a manual exercise

BA-ready signals:

- [ ] Core metrics are defined, trusted and available without a request
- [ ] Enough history and volume for patterns to be statistically meaningful
- [ ] A specific, recurring decision exists where a better prediction changes the outcome, with a senior owner
- [ ] There is a path to put model output into an operational system

Most teams tick boxes in both lists. The runbook assumes that case.

## Phase 1 (days 1 to 30): definitions and audit

**Goal:** one agreed definition for each of the ten metrics that run the business.

Tasks:

1. List the ten metrics. Not fifty.
2. For each, agree a single definition with the people who actually use it. Write down the rules that usually live in someone's head: what is excluded, which currency, which date applies.
3. Audit where each number currently comes from.
4. Record how often each number disagrees with itself across sources.

Notes:

- Do not buy tooling in this phase. A platform purchased before definitions are agreed produces dashboards nobody trusts.
- The audit output doubles as your test data later. Keep the known-good figures.

## Phase 2 (days 31 to 60): semantic layer and use-case selection

**Goal:** governed metrics in one place, the worst reports replaced, one prediction chosen.

Tasks:

1. Model the ten metrics in a governed semantic layer, so each is defined once and reused everywhere.
2. Replace the most contested reports with versions built on that layer.
3. Choose one decision where a prediction would clearly pay for itself.

Selection criteria for the use case:

- It is tied to a recurring decision, not a one-off question.
- Someone senior is accountable for acting on the output.
- You know which operational system the output will land in (CRM, pricing engine, app).

Note: a model without a decision owner is a research project. Skip it.

## Phase 3 (days 61 to 90): first model and AI pilot

**Goal:** one prediction wired into a real workflow, plus a small, tested AI assistant pilot.

Track A, predictive use case:

1. Build a first version of the model.
2. Connect its output to the system where the decision is made.
3. Present the output as an estimate with its uncertainty, not as a fact.

Track B, conversational assistant:

1. Ground the assistant in the semantic layer from Phase 2. Do not point it at raw tables.
2. Pilot with a small group.
3. Test its answers against the known figures from the Phase 1 audit before widening access.

Why the grounding rule is strict: a language model asked to compute revenue from raw tables returns a plausible, wrong number. It does not know refunds are excluded or that a subsidiary reports in another currency. The semantic layer is where those rules are encoded.

![A business finance data analytics graph on a screen](https://cdn.sanity.io/images/563mnkns/production/77258127c3b7558615d9d1f5a70d5e04520eb319-1600x985.jpg)

## Design notes

- **Workload isolation.** Analytical workloads are heavier and spikier than reporting. Separate storage, compute and serving early, and put cost controls on the analytics side.
- **Write-back is the hard part.** Getting predictions into operational systems is a bigger share of the work than teams budget for. The cost of integrating an insight is routinely larger than the cost of producing it.
- **New cost lines.** Model usage fees, evaluation of AI answers and governance over who can ask what.

## What to measure

| Layer | Fails when | Measure |
| --- | --- | --- |
| BI | People stop trusting the numbers | Adoption, trust |
| BA | A model never changes a decision | Decisions changed, money made or saved |

Do not report dashboards built or models trained. Neither says anything about value.

## Further reading

These notes are derived from a longer article that also covers team shape, cost structure, industry use cases and build versus buy: [Business Intelligence vs Business Analytics: What Differs, and What AI Changes in 2026](https://techcirkle.com/blog/business-intelligence-vs-business-analytics).

If you want this kind of work scoped for you, see TechCirkle's [custom software development](https://techcirkle.com/development/custom-software-development) and [agentic workflow development](https://techcirkle.com/agentic-workflow-development) pages.

## Frequently Asked Questions

### Why only ten metrics in the first phase?

Because agreement is the bottleneck, not modelling. Ten well-defined metrics that everyone accepts are worth more than a long list nobody trusts.

### Can the predictive use case start before the semantic layer exists?

It is better to wait. Predictions inherit errors from the data beneath them, so settle the metric definitions first.

### How do we test the AI assistant?

Compare its answers with figures you already know to be correct, using a small pilot group, before giving wider access.

### What if no decision owner can be found for a model?

Pick a different use case. A model nobody is accountable for acting on will not change anything.

### Is ninety days enough to finish?

No. It is enough to get trusted numbers, one prediction in production and evidence about the AI layer.
