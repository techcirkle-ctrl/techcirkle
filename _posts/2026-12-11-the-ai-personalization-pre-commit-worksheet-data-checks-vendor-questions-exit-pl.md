---
layout: post
title: "The AI Personalization Pre-Commit Worksheet: Data Checks, Vendor Questions, Exit Plan"
date: 2026-12-11 00:00:00 +0000
categories: ["Toolkits", "Artificial Intelligence"]
tags: ["personalization", "checklist", "template", "vendor evaluation", "llm"]
description: "A copy-paste worksheet for in-house vs external AI personalization: data readiness checks, written vendor questions, LLM guardrails and an exit plan."
image: "https://cdn.sanity.io/images/563mnkns/production/5f75011a206e96066afa697605ef3cbe74454f0a-1600x1066.jpg"
author: "Ayushi Nigam"
---

![Online shopper holding a phone and a payment card, the user at the end of the personalization pipeline](https://cdn.sanity.io/images/563mnkns/production/5f75011a206e96066afa697605ef3cbe74454f0a-1600x1066.jpg)

This page is a tool, not an argument. Copy it into your repository (for example `docs/decisions/personalization-sourcing.md`), work through it with engineering, product, data and legal in the room, and commit the filled-in version. It is meant to be completed before anyone signs a vendor contract or approves headcount.

It rests on one principle: **decide per layer, not per project.** Buy the plumbing (event collection, warehouse, vector database, feature serving, experimentation tooling, LLM API access). Own the brain (signals, objective, ranking logic, prompts, guardrails, measurement).

The reasoning behind each item is in the full guide to the [pros and cons of in-house vs external AI personalization solutions](https://techcirkle.com/blog/in-house-vs-external-ai-personalization-solutions).

## Part 0: Scope

Personalization is several capabilities. Tick only what is in scope for this decision.

- [ ] Recommendations (related items, cross-sell, upsell)
- [ ] Ranking (search results, category pages, feeds)
- [ ] Dynamic content (banners, offers, onboarding steps)
- [ ] Next-best action (which message, which channel, when)
- [ ] LLM-generated content (copy written per user or segment)

Each ticked line can have a different sourcing answer. Record them separately in Part 5.

## Part 1: Data readiness

Your data caps your results whichever route you take. Answer yes or no.

- [ ] **Event tracking.** Views, searches, adds to cart, upgrades, cancellations and content reads are captured consistently across web, app and backend.
- [ ] **Identity.** Anonymous sessions can be linked to known users after login and across devices, within what our consent model allows.
- [ ] **Catalogue or content data.** Items have clean structured attributes and text descriptions an embedding model can use.
- [ ] **Business context.** Behaviour can be joined to margin, stock, subscription tier or customer value.
- [ ] **Consent and purpose.** We record what each user agreed to, and downstream systems can respect it in real time.
- [ ] **Latency.** Fresh events reach the system within minutes, not only in a nightly batch.
- [ ] **Ground truth.** We have one per-user success metric, such as revenue per visitor, retention or qualified pipeline.

**Reading the result.** Several "no" answers mean the next project is the data foundation, not a model and not a contract. A sophisticated model on weak tracking produces confident nonsense, and no vendor can repair tracking you never set up.

## Part 2: Measurement, agreed up front

Fill in before any build or pilot starts.

```
Primary metric (per user):      ______________________
Baseline experience:            ______________________  (e.g. bestsellers, recency)
Persistent holdout:             ____ % of users         (a few percent is typical; size for your traffic)
Evaluation window:              ____ weeks
Guardrail metrics:              returns / unsubscribes / complaints / margin
Analyst independent of vendor:  ______________________
```

Rules:

- Measure at user level over weeks, not click level over days.
- Compare against a sensible baseline, never an empty slot.
- If buying, the right to run this holdout and receive user-level results goes in the contract.

## Part 3: Questions for a vendor or partner

Send these in writing. Paste the replies under each line.

1. Can we run our own holdout group and receive user-level outcome data?
2. Can we change the optimisation objective, for example to margin or retention?
3. Which derived data (features, embeddings, model weights) can we export if we leave, and in what format?
4. Where is our data processed and stored, which sub-processors are involved, and is any of it used to train models for other customers?
5. How are consent signals and deletion requests handled in real time?
6. For LLM-generated content: which models, what guardrails, and can we review and approve templates?
7. How do you explain a single recommendation or ranking decision to a customer or regulator?
8. How does pricing scale with our traffic and revenue, and what are the caps?
9. Partners only: who owns code and models, how is knowledge transferred, and what does handover look like?

**Red flags.** Vague replies to questions 1, 3 and 4. They usually indicate that lock-in is part of the business model.

![Checklist on a clipboard beside a laptop showing analytics](https://cdn.sanity.io/images/563mnkns/production/8f74bea94dae8a618ffdf52edd16a5f9a25778ad-1600x1067.jpg)

## Part 4: Generative AI guardrails

Complete only if LLM-generated content is ticked in Part 0.

- [ ] Generated text retrieves facts from verified sources (catalogue, pricing, policy).
- [ ] An approved claim library exists for regulated or sensitive statements.
- [ ] Automated output checks run before delivery.
- [ ] High-risk templates require human review.
- [ ] Every generated message is logged for audit.
- [ ] We know where prompts are processed, whether they are retained, and whether they are used for training.
- [ ] Prompts are in version control and tested against more than one model.
- [ ] Model calls go through a routing layer we control.
- [ ] A fixed offline evaluation set runs before any change reaches users.

A wrong recommendation is a missed opportunity. An invented discount or misstated fee is a liability. Treat unticked boxes here as launch blockers. If this section is mostly empty, [LLM integration](https://techcirkle.com/llm-integration) support may be a faster route than learning each lesson in production.

## Part 5: Sourcing record and exit plan

One row per capability ticked in Part 0.

```
Capability:            ______________________
Plumbing sourced from: ______________________
Brain owned by:        ______________________  (named person, not a vendor)
First surface:         ______________________  (e.g. homepage ranking, search rerank, onboarding emails)
```

Exit plan, written before signing:

- [ ] Raw behavioural events are copied to our own warehouse, even if a vendor also receives them.
- [ ] Product surfaces call our own recommendation endpoint, which calls the vendor or model behind it.
- [ ] Success definitions, evaluation sets and experiment history are stored by us.
- [ ] Export rights for derived data are in the contract.
- [ ] The cost curve is modelled against our growth forecast, with a review date: ____________

**The one-line test.** If the supplier disappeared tomorrow, could we rebuild the decision logic from what we own? Yes / No.

If Part 1 and Part 5 leave you with an owned brain and nobody to build its first version, that is the usual case for a partner. TechCirkle's [AI development services](https://techcirkle.com/ai-development-services) are built around that handover model.

## Frequently Asked Questions

### When should this worksheet be filled in?

Before a vendor contract is signed or a team is hired. Most items are cheap to settle early and expensive to retrofit, especially the holdout and raw event copy.

### Who needs to be in the room?

Engineering, data, product and legal at minimum. Part 1 needs whoever owns tracking, Part 3 needs procurement, and Part 4 needs whoever signs off on customer-facing claims.

### What if we fail most of the data readiness checks?

Pause the sourcing decision and fix tracking, identity and catalogue data first. That work also serves analytics, forecasting and later AI features, so none of it is wasted.

### Do we still need Part 3 if we plan to build in-house?

Partly. You will still buy plumbing, and questions about data location, sub-processors, pricing and export apply to those suppliers too.

### Why name a person as the brain's owner?

Someone has to decide what the system is trying to achieve. That owner cannot be the vendor and cannot be the model.

### How often should the completed worksheet be revisited?

At each contract renewal and whenever you add a new surface or a generative feature. Re-check the cost curve against actual traffic growth each time.
