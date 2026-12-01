---
layout: post
title: "Engineering Notes: A Phased ERP Rollout Runbook With a Cost Gate at Every Stage"
date: 2026-12-01 00:00:00 +0000
categories: ["Engineering Notes", "ERP Delivery"]
tags: ["erp", "runbook", "rollout", "testing", "data migration"]
description: "Engineering notes on controlling the cost of ERP implementation with a phased rollout: stage gates, test cycles, trial migrations and cutover."
image: "https://cdn.sanity.io/images/563mnkns/production/b6b2866a5435b6897271e5bed8fa3f628d1d6b82-1600x1200.jpg"
author: "TechCirkle"
---

These are working notes for delivery leads and engineers who have been asked to run an ERP rollout and keep it inside a budget. The idea is simple. Split the programme into stages, give each stage an exit gate that can be checked objectively, and tie money to the gate. Cost control then becomes a property of the plan, not something you try to recover at the end.

![Person typing on a laptop with ERP module icons for HR, reporting and operations overlaid](https://cdn.sanity.io/images/563mnkns/production/b6b2866a5435b6897271e5bed8fa3f628d1d6b82-1600x1200.jpg)

## Ground rules

- **Phase the scope.** Phase 1 is finance and core operations. Advanced planning, extra sites and secondary modules come after the foundation is stable. Each phase is smaller, cheaper to test and easier to staff.
- **Standard first.** Adopt standard processes for anything that is not a source of advantage. State this before design so workshops deal with exceptions only.
- **No untracked change.** Contingency of 15 to 25 per cent is held by the steering committee and released only against documented change.
- **Short decision loop.** Steering meets fortnightly and decides in the room. Open decisions older than two weeks get escalated.

## Stage 0: Scope lock

**Do**

- Write the scope as a list: entities, sites, modules, user counts by licence type, integrations by name, processes going live in phase 1.
- Sort every supplier proposal line into nine budget lines: software, services, customisation, integration, data migration, environments, change and training, internal backfill, post go-live support. Mark each included, excluded or silent.
- Name the internal team and arrange backfill.

**Exit gate**

- Scope document signed.
- No "silent" lines remain.
- Budget exists as a range with named drivers.

## Stage 1: Discovery and design

Commercially, run this as a fixed-price phase. It is cheap relative to its influence. A few weeks of workshops on how the business really operates, as opposed to what the procedure manual says, decide most of the downstream cost.

**Do**

- Process workshops per area. Record each gap against standard.
- For each gap choose: change process, configure, extend, or build outside the ERP. Price every customisation twice: build cost and five-year ownership cost.
- Build the interface inventory: system, objects, direction, latency, owner of record.
- Start data profiling now. Completeness, duplicates, dead records.
- Decide what gets migrated. Default: open transactions and current master data. History goes to an archive.

**Exit gate**

- Design signed off by process owners.
- Customisation list approved with both prices.
- Data profiling report reviewed by finance and operations.
- Build phase priced as fixed or capped, now that both sides know what is being built.

**Payment trigger:** design sign-off.

## Stage 2: Configure and build

**Do**

- Configure standard processes.
- Build approved extensions and reports.
- Build interfaces one inventory row at a time, each with error handling, replay and a reconciliation report.
- Build the migration pipeline as versioned code and config. Store cleaning decisions as data so reruns do not need re-review.
- Use AI where it has a measurable effect: draft field mappings, duplicate candidates with confidence scores, test scripts from process documents, first drafts of role-based training content. All output is reviewed by a person before use.

**Exit gate**

- Unit-level checks pass for each process and interface.
- Migration pipeline loads a clean non-production environment end to end.

## Stage 3: Trial migration 1 and integration test cycle 1

**Do**

- Run the first full trial migration into a test environment.
- Produce reconciliation reports: record counts, open receivables and payables, stock quantities and values, trial balance.
- Run integration test cycle 1 on migrated data, not demo data.
- Log defects by source: configuration, data, interface, requirement.

**Exit gate**

- Reconciliation differences explained and assigned.
- Defect trend understood. Requirement-type defects go to steering as change requests.

**Payment trigger:** successful trial migration.

![Hand touching a virtual ERP interface surrounded by business resource icons](https://cdn.sanity.io/images/563mnkns/production/34cd7e239ff8e9fac9fecf24bccb7eed8cc1f94b-1600x861.jpg)

## Stage 4: Trial migration 2, integration test cycle 2 and UAT

Testing is the phase that gets cut when time runs short. That is exactly when it should not be. The minimum is two full integration cycles and one user acceptance cycle.

**Do**

- Rerun the full migration with fixes. Time it end to end.
- Integration test cycle 2, including month-end close and failure scenarios for every interface.
- User acceptance testing by the people who will do the jobs, using their own data.
- Deliver role-based training. Stand up the super-user group.

**Exit gate**

- Reconciliation reports signed off by finance.
- UAT signed off by process owners.
- Migration run time fits the cutover window with room for one rerun.

**Payment trigger:** completed user acceptance testing.

## Stage 5: Cutover

**Do**

- Pick a date away from peak season and year end.
- Freeze legacy changes. Run the migration as rehearsed.
- Reconcile before opening the system to users.
- Keep a written rollback decision point with a named decision maker.

**Exit gate**

- Opening balances reconciled and signed.
- Interfaces live with monitoring and alerting on.

Go-live weekend should be a repeat performance, not a first attempt.

## Stage 6: Hypercare

**Do**

- Floor support in each function for the first weeks.
- Temporary staff where a slowdown cannot be tolerated.
- Daily triage of issues. Watch interface logs for silent failures.
- Hold back the second wave of reports until the first close is done.

**Exit gate**

- A stable month-end close on the new system.
- Support handed to the long-term owner.

**Payment trigger:** stable month-end close.

## Stage 7: Next phase

Repeat stages 0 to 6 for the next slice: an additional site, advanced planning, or cross-system automation. Automations that span systems, such as handling emailed purchase orders from receipt to order confirmation, are good candidates for [agentic workflow development](https://techcirkle.com/agentic-workflow-development) on the ERP's APIs once the core is stable and the data is clean.

## Cost notes

- A month of data profiling and cleansing during design routinely saves more than it costs at cutover.
- Cutting a test cycle or squeezing day rates is a false economy. Structural choices (phasing, standard processes, less migrated history) are the reductions that hold.
- If AI features are in scope, raise the data cleansing budget. Models produce confident nonsense from messy master data.
- Non-production environments for stages 3 and 4 are often charged separately. Confirm the count and the price in stage 0.

## References

The budgeting logic behind these gates, with planning ranges and licensing notes, is in [the full line-by-line guide to the cost of ERP implementation](https://techcirkle.com/blog/cost-of-erp-implementation). For help scoping a rollout, [contact the team](https://techcirkle.com/contact-us).

## Frequently Asked Questions

### What should phase one of an ERP rollout contain?

Finance and core operations. Advanced planning, additional sites and secondary modules follow once the foundation is stable.

### How many test cycles does the runbook require?

Two full integration test cycles and one user acceptance cycle, all on your own migrated data.

### Which milestones should supplier payments follow?

Design sign-off, a successful trial migration, completed user acceptance testing and a stable month-end close after go-live.

### When should data profiling start?

During design. Leaving it until a month before cutover is one of the most common causes of late cost.

### How is contingency controlled in a phased rollout?

It is held by the steering committee, sized at 15 to 25 per cent of the total, and released only against documented change.
