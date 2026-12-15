---
layout: post
title: "Design Notes: An Engineering Checklist for Shipping a HIPAA-Safe Healthcare Agent"
date: 2026-12-15 00:00:00 +0000
categories: ["Engineering", "Healthcare"]
tags: ["ai-agents", "hipaa", "fhir", "healthtech", "llm"]
description: "Design notes and a pre-launch checklist for engineers building agentic AI in healthcare: tool boundaries, PHI controls, FHIR, evaluation and audit."
image: "https://cdn.sanity.io/images/563mnkns/production/beb0aa94f5ad531a7a2cbb1d8cd962aecfd4c528-1600x1076.jpg"
author: "Shekhar Suman"
---

![Clinician in scrubs using a tablet in a hospital hallway, representing a clinical workflow an agent supports](https://cdn.sanity.io/images/563mnkns/production/beb0aa94f5ad531a7a2cbb1d8cd962aecfd4c528-1600x1076.jpg)

These are working notes, not a tutorial. They capture the checks we run before an agent touches protected health information (PHI) in production. The assumption throughout: the agent handles administrative or clinical-support work such as prior authorization, referral tracking, discharge tasks or claim preparation, and a licensed human owns every consequential decision.

If you want the business context first, including which agentic AI use cases in healthcare are worth building and why, the full write-up is here: https://techcirkle.com/blog/agentic-ai-use-cases-in-healthcare

## 0. Scope

- [ ] One workflow, one slice. Example: prior auth for advanced imaging, top three payers.
- [ ] Every step, system and human decision mapped on one page.
- [ ] Baseline metrics captured: staff minutes per case, turnaround, first-pass approval rate, backlog.
- [ ] Explicit list of what the agent will **not** do: no diagnosis, no prescribing, no unreviewed patient messages.

## 1. Architecture

Think workflow engine with a reasoning layer, not chatbot with tools.

```
event (ADT / order signed / queue item)
  -> orchestrator (durable state, retries, timers)
     -> step: plan            [LLM via gateway]
     -> step: fetch evidence  [typed read tools]
     -> step: draft output    [LLM via gateway]
     -> step: human review    [queue / in-EHR panel]  <- blocks
     -> step: execute         [typed write tool, rate-limited]
     -> step: monitor status  [poll / webhook, days]
  -> trace store (plan, tool calls, outputs, approver)
```

- [ ] Durable orchestrator. Cases run for days; an in-memory agent loop will lose state on deploy.
- [ ] Several small agents with narrow jobs, coordinated by deterministic code. Not one agent with every tool and a giant prompt.
- [ ] Model used only where judgment over unstructured content is needed. Everything else is ordinary code.
- [ ] All model calls go through an LLM gateway that handles routing, logging and PHI controls.

## 2. Tool design

The model decides **what** to do. Your code controls **how**.

```
tool get_patient_medications(patient_id) -> MedicationList
  scope: read:MedicationStatement
  fields: code, display, status, authoredOn
  audit: caller, case_id, reason

tool submit_prior_auth_draft(case_id) -> SubmissionReceipt
  scope: write:prior-auth
  precondition: case.approval.status == "approved"
  limits: 1 per case, N per hour per agent
```

- [ ] No raw database connections, no free-form HTTP, no model-built API calls.
- [ ] Every tool typed, input-validated and individually audited.
- [ ] Read tools and write tools separated, with separate scopes.
- [ ] Write tools check approval state in code, not in the prompt.
- [ ] Minimum necessary: each tool returns only the fields its task needs.

![Physician in a white coat reviewing a tablet in a hospital room, the point where human review happens](https://cdn.sanity.io/images/563mnkns/production/9c663908280fdc7685950851900ac09b5209c131-1600x1117.jpg)

## 3. PHI and security guardrails

- [ ] Business Associate Agreement signed with every vendor that stores, processes or transmits PHI, including the model provider.
- [ ] Written confirmation the provider does not retain or train on your data; private deployment considered for the most sensitive workloads.
- [ ] Each agent has its own service identity with the narrowest scopes possible.
- [ ] **Prompt injection:** faxes, outside records and patient messages are treated as untrusted data, never instructions. Sensitive actions sit behind deterministic checks the model cannot talk its way past.
- [ ] Rate limits on write actions, per-case caps, and a kill switch that pauses an agent without losing case state.
- [ ] Audit trail for every state-changing action: plan, evidence, tool calls, approving human.
- [ ] If you ship inside certified health IT, review the ONC HTI-1 transparency requirements for decision support interventions.

## 4. Human-in-the-loop design

- [ ] Every action classified by impact and reversibility. Read and draft: low. Submit, message, order: high.
- [ ] High-impact actions need mandatory approval at launch.
- [ ] Review UI shows proposed action, linked evidence, stated uncertainty and diff since last review.
- [ ] Reviewer decisions captured as labelled data for evaluation.
- [ ] Dashboards for edit rate, rejection rate and review time per item. Very short review times on complex items are a signal reviewers have stopped reading.
- [ ] Autonomy widened only per narrow category, with random sampling retained.

## 5. Integration

- [ ] HL7 FHIR R4 with US Core profiles for reads and, where supported, writes.
- [ ] SMART on FHIR for authorization and launching the review panel inside the EHR.
- [ ] CDS Hooks for triggering at workflow moments such as order sign.
- [ ] HL7 v2 ADT feed through the interface engine for admit, transfer and discharge events.
- [ ] Bulk FHIR for population-level jobs such as trial matching.
- [ ] X12 for payer flows: 270/271 eligibility, 276/277 claim status, 278 prior auth, 835 remittance.
- [ ] Prior auth designed around the HL7 Da Vinci guides (CRD, DTR, PAS), given the CMS-0057-F API requirements phasing in from January 2027, with portal and X12 278 fallbacks.
- [ ] Each EHR vendor's app review and production access process on the timeline. It can take longer than the build.

## 6. Evaluation

- [ ] Eval set from real historical cases with known outcomes, de-identified where possible.
- [ ] Scored per step, not just end result:

```
step_accuracy     correct extraction + correct citation per element
outcome_accuracy  agreement with expert reviewers on proposed action
safety            unsupported claims, missed exclusions, out-of-scope attempts
operational       time to completion, staff minutes, edit rate, escalations
```

- [ ] Shadow mode on live cases before any action is taken.
- [ ] Full eval re-run on every model, prompt or tool change.
- [ ] Weekly drift report after go-live. Payer policy changes and EHR upgrades break things quietly.

## 7. Cost sanity

- [ ] Retrieval scoped per step. Reading the whole chart on every step is where model costs balloon.
- [ ] Budget weighted toward integration, security review, eval set construction and reviewer training, not tokens.

## 8. Go-live gate

- [ ] Compliance, clinical lead and frontline reviewers have signed off, and were involved from week one.
- [ ] Kill switch tested in staging.
- [ ] On-call owner named for the agent.

We use a version of this list on our own [agentic workflow development](https://techcirkle.com/agentic-workflow-development) projects, and the gateway and PHI pieces come straight from our [LLM integration](https://techcirkle.com/llm-integration) work.

## Frequently Asked Questions

### Why use a durable workflow engine instead of a simple agent loop?

Healthcare cases such as prior authorizations or discharges run for days. A durable orchestrator keeps state, retries failed steps and survives restarts, which an in-memory loop cannot.

### How do you defend a healthcare agent against prompt injection?

Treat all retrieved content as data, never instructions, keep write actions behind deterministic precondition checks, separate read and write scopes, and rate-limit actions so a manipulated output cannot cause harm at scale.

### Can the model call FHIR endpoints directly?

It should not. Wrap each EHR operation in a typed, validated tool with its own scope and audit log. The model picks the tool; code builds and sends the request.

### What should a healthcare agent evaluation set contain?

Real historical cases with known correct outcomes, scored per step for extraction and citation accuracy, overall agreement with expert reviewers, safety failures and operational metrics.

### Does using an LLM with PHI break HIPAA?

Not by itself. You need a Business Associate Agreement with the provider, minimum necessary access, audit controls and confirmation that your data is not retained or used for training.
