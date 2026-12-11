---
layout: post
title: "The Serverless vs Microservices Decision Checklist: A Copy-Paste Worksheet"
date: 2026-12-11 00:00:00 +0000
categories: ["Toolkits", "Software Architecture"]
tags: ["serverless", "microservices", "checklist", "architecture review", "template"]
description: "A copy-paste worksheet for serverless vs microservices: scoring questions, a cost crossover template, an AI workload check and a pre-launch list."
image: "https://cdn.sanity.io/images/563mnkns/production/d033f63178f967119f805aeed7641ccba02bce76-1600x869.jpg"
author: "TechCirkle Editorial Team"
---

![Data center server racks, representing the infrastructure options compared in this checklist](https://cdn.sanity.io/images/563mnkns/production/d033f63178f967119f805aeed7641ccba02bce76-1600x869.jpg)

This page is a working tool, not an essay. Copy the sections below into your repository (for example `docs/adr/0001-runtime-and-decomposition.md`), fill them in during your architecture review, and commit the result. Future you will thank present you for writing down why.

The checklist is built on one idea: **serverless vs microservices is two decisions, not one.** Serverless answers *how code runs*. Microservices answers *how the system is split*. Score them separately.

For the reasoning behind each item, see the full [serverless vs microservices decision guide for CTOs](https://techcirkle.com/blog/serverless-vs-microservices).

## Part 1: Decomposition (how should we split it?)

Tick each statement that is true today or will be true within 18 months.

```text
[ ] Five or more product teams will work on this system.
[ ] Teams regularly wait on each other to release.
[ ] Business capabilities are clearly separable (e.g. billing, identity, search).
[ ] We have, or will hire, people who run distributed tracing and on-call well.
[ ] Different parts of the system have very different scaling needs.
```

**Reading the result**

| Ticks | Default |
|-------|---------|
| 0–1 | Modular monolith with clean internal boundaries |
| 2–3 | Modular monolith, extract 1–3 services with clear owners |
| 4–5 | Microservices with a platform team |

Guardrails to copy into your ADR:

- Every service has exactly one owning team.
- Total service count stays well below engineer count.
- If one change needs several teams to coordinate, the boundaries are wrong.

## Part 2: Runtime (how should each piece run?)

Answer per component, not for the whole system.

| Question | Leans serverless functions | Leans containers |
|----------|---------------------------|------------------|
| Traffic shape across a week | Mostly near zero, sharp peaks | Flat and high |
| Duration of a unit of work | Under a few seconds | Minutes, or long-lived |
| Connection type | Request-response | Streaming, websockets, sessions |
| Trigger | Events, queues, schedules | Continuous user traffic |
| Ops capacity on the team | Minimal | Dedicated platform skills |

If a component lands in the middle, consider **serverless containers**: managed, scale-to-zero container platforms that keep longer execution times and streaming support.

## Part 3: Cost crossover template

Fill this in with your own provider pricing. The example values are **illustrative only** and are not quotes.

```yaml
workload: public-api
avg_duration_ms: 200            # illustrative
memory_mb: 512                  # illustrative
serverless_cost_per_million: 1  # illustrative, compute only, USD
gateway_cost_per_million: ?     # fill in
container_monthly_cost: 40      # illustrative, one small always-on instance
container_capacity_rps: 50      # illustrative
actual_utilisation_pct: ?       # use real numbers, not the ideal
people_hours_per_month: ?       # ops time for each option
```

Then compute three scenarios:

```text
monthly_requests: 1M  -> serverless: ____   containers: ____
monthly_requests: 30M -> serverless: ____   containers: ____
monthly_requests: 300M -> serverless: ____  containers: ____
```

Expect the shape to hold even if your numbers differ: per-unit pricing is cheap at low volume and expensive at high, steady volume. Two lines people forget:

- [ ] Added engineer time to each option.
- [ ] Used real container utilisation (over-provisioning often doubles effective cost).

![Cloud network illustration representing a hybrid of serverless functions and container services](https://cdn.sanity.io/images/563mnkns/production/c9e3eebad24f8554e93cb9a2d124a1e2a9691eda-1600x1066.jpg)

## Part 4: AI workload check

Run this if any feature calls a language model.

```text
[ ] Model calls can exceed function execution limits (long prompts, agent loops).
[ ] Responses stream token by token to users.
[ ] We self-host models on GPUs (cold starts measured in tens of seconds or more).
[ ] More than one feature calls a model.
[ ] Model API spend is, or will be, larger than compute spend.
```

If **any** box is ticked, add an **AI gateway service** to the design: one long-running, well-owned service for model routing, caching, prompt versioning, rate limits and per-tenant token budgets. Hand batch and asynchronous AI jobs off to queue-driven serverless workers.

If you want help designing that layer, see [LLM integration](https://techcirkle.com/llm-integration) and [agentic workflow development](https://techcirkle.com/agentic-workflow-development).

## Part 5: Pre-launch operational checklist

Copy this into the definition of done for any new service or function group.

```text
Observability
[ ] Structured logs with a shared correlation ID
[ ] Distributed traces across services, functions and queues
[ ] Business metrics, not just CPU and memory
[ ] AI: token counts, model latency, cache hit rate, cost per request

Safety
[ ] Billing alerts set
[ ] Concurrency limits set on functions
[ ] Timeouts, retries with backoff, and circuit breakers on downstream calls
[ ] Idempotent handlers for anything triggered by events

Ownership
[ ] Named owning team
[ ] Runbook linked from the repo
[ ] On-call rotation includes this component

Portability
[ ] Business logic does not import provider SDKs directly
[ ] Provider calls wrapped in small adapters
[ ] Infrastructure defined as code
[ ] Any deep lock-in is written down with the reason
```

## Part 6: Failure modes to scan for

Use this during quarterly reviews.

| Smell | What it looks like | Typical fix |
|-------|-------------------|-------------|
| Distributed monolith | Services deploy together, share a database | Merge, or split the data properly |
| Function sprawl | Hundreds of unowned functions | Group by capability into one deployable unit |
| Cascading timeouts | Slow model API triggers retry storms | Backpressure, circuit breakers, sane timeouts |
| Cold start surprises | Occasional multi-second user responses | Lighter runtimes, or move path to containers |
| Runaway bills | Recursive triggers or retry loops | Concurrency caps and billing alerts |

## Part 7: Record the decision

```markdown
## Decision
Decomposition: <modular monolith | selective services | microservices>
Runtime per component: <list>
AI gateway: <yes/no, owner>

## Revisit when
- Team count changes by more than <n>
- Traffic shape changes (spiky <-> steady)
- AI spend crosses <threshold>
```

Need a second pair of eyes on your completed worksheet? Our [custom software development](https://techcirkle.com/development/custom-software-development) team reviews architectures like this regularly.

## Frequently Asked Questions

### Why score decomposition and runtime separately?

Because they are independent choices. A modular monolith can run serverless, and microservices can run on containers or functions. Scoring them together hides the trade-offs.

### Where should this checklist live in our repository?

An architecture decision record folder such as `docs/adr/` works well. It keeps the reasoning versioned next to the code it describes.

### Can we trust the illustrative numbers in the cost template?

No, and they are not meant to be trusted. They only show the shape of the curve. Replace every value with your provider's current pricing and your real utilisation.

### When does the AI gateway become mandatory?

As soon as more than one feature calls a model. Centralising calls gives you cost visibility, caching and the freedom to switch models without touching each feature.

### How often should we rerun the worksheet?

Whenever team size, traffic pattern or AI spend changes meaningfully, and at least once a year as a routine health check.

### What if our answers land evenly between serverless and containers?

That is common. Managed serverless containers are often the right middle ground, giving scale-to-zero billing with longer execution times and streaming support.
