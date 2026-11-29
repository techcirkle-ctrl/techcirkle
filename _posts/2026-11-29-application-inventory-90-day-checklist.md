---
layout: post
title: "Application Inventory in 90 Days: A Working Checklist"
date: 2026-11-29 00:00:00 +0000
categories: ["Engineering Notes", "IT Operations"]
tags: ["checklist", "engineering", "operations", "ai", "governance"]
description: "A practical 90-day checklist for application inventory management: weekly tasks, exit criteria for each phase and the metrics to publish at the end."
image: "https://cdn.sanity.io/images/563mnkns/production/a60a40a136099efda34c1050b951337c2a96a38e-1600x1066.jpg"
author: "TechCirkle"
---

These notes are a working checklist for a team standing up application inventory management in one quarter. They assume a mid-sized company, a small core team (a portfolio owner, one engineer, part-time help from finance and security) and no existing trusted list.

Copy the checkboxes into your tracker. Each phase has exit criteria. Do not move on until they are met.

![An IT engineer with a laptop checking systems in a data center](https://cdn.sanity.io/images/563mnkns/production/a60a40a136099efda34c1050b951337c2a96a38e-1600x1066.jpg)

## Before day 1

- [ ] Name a portfolio owner in the CTO or CIO office. The inventory is a product and needs one accountable person.
- [ ] Get a sponsor to state the first use: cost reduction, audit readiness, migration planning or AI governance. It decides which fields matter.
- [ ] Agree the definition: an application is something the business names and makes decisions about. Not a VM, not a container.

## Phase 1: Scope and discover (days 1 to 30)

### Week 1: agree the minimum record

- [ ] Identity: stable ID, everyday name, one-line description, type (SaaS, self-hosted, custom, open source, AI model, AI agent)
- [ ] Ownership: business owner, technical owner, paying cost centre
- [ ] Business context: processes supported, user groups, criticality tier
- [ ] Technical context: hosting, stack, integrations, link to repo or admin console
- [ ] Data and risk: data classes, personal data flag, regions, AI features enabled, last security review
- [ ] Lifecycle and cost: status (planned, active, contained, retiring, retired), contract end and notice dates, annual cost
- [ ] Reject any field nobody can name a decision for

### Week 1: pick the home

- [ ] Under about 100 apps: a database or disciplined shared table is fine
- [ ] 100 to 1,000: evaluate a SaaS management or portfolio tool
- [ ] Larger or regulated: plan a join layer across existing systems

### Weeks 2 to 3: connect the three richest feeds

- [ ] Identity provider and SSO logs
- [ ] Finance: accounts payable, expenses, card feeds
- [ ] Cloud billing exports
- [ ] Read-only credentials for every connector
- [ ] Raw records stored untouched, with source and timestamp

### Week 4: reconcile

- [ ] Run AI-assisted matching to collapse duplicate names into one record per application
- [ ] Store the evidence for each match
- [ ] Human review of low-confidence matches
- [ ] Publish the first deduplicated list

**Exit criteria:** one list, one row per application, each traceable to at least one source record. Expect noticeably more applications than anyone estimated. That is normal.

## Phase 2: Assign and enrich (days 31 to 60)

### Ownership first

- [ ] Sort by criticality and by annual cost
- [ ] Get a business owner and technical owner named for the top tier
- [ ] Work down the list. Escalate anything with no owner after two attempts
- [ ] Record owners as people, not teams

### Confirm the drafts

- [ ] Send each owner their AI-drafted records to correct
- [ ] Owners confirm criticality and data classification personally. Never auto-fill these
- [ ] Record contract end and notice dates. Use a model to extract them from contract documents, then verify

### Widen discovery

- [ ] Add source control and CI/CD to catch custom and internal tools
- [ ] Add DNS or API gateway logs to catch unsanctioned AI endpoints
- [ ] Hold a 30-minute conversation with each department head. Ask about spreadsheets and small databases that run real processes
- [ ] For custom software, link each record to its software bill of materials

### Register AI assets

- [ ] Flag existing applications with AI features switched on
- [ ] Add model endpoints with allowed data classes
- [ ] Add agents with owner, tools they can call, credentials held and approver

**Exit criteria:** every tier-1 application has both owners, a criticality tier, a data classification and a contract date where one applies.

![A technician with an ID badge inspecting an open server cabinet](https://cdn.sanity.io/images/563mnkns/production/35e1b2e3b7316a9d90d8c9027b10b73eba088ebf-1600x1067.jpg)

## Phase 3: Decide and embed (days 61 to 90)

### First rationalization pass

- [ ] Score each application on business value and technical health with both owners present
- [ ] Assign a disposition: invest, migrate or modernize, tolerate and contain, eliminate
- [ ] List functional overlaps (project tools, e-signature, document storage)
- [ ] List orphans: cost with no users, users with no owner
- [ ] List concentration risks: one vendor or one unsupported framework under many critical processes
- [ ] Agree a short list of retirements and consolidations. Each needs an owner, a target quarter and a budget line

### Wire in the gates

- [ ] Procurement: no inventory record, no purchase order
- [ ] Deployment: no inventory record, no production deploy
- [ ] Decommissioning: not complete until the record is retired and access is revoked

### Turn on drift detection

- [ ] Alert: application seen in SSO with no record
- [ ] Alert: record with no activity in 90 days
- [ ] Alert: contract notice date approaching with no decision logged
- [ ] Alert: new outbound domain for a known AI provider

Running these checks as a scheduled [agentic workflow](https://techcirkle.com/agentic-workflow-development) works well: the agent drafts the record and asks the likely owner to confirm.

### Publish the scorecard

- [ ] Coverage: share of discovered applications with a complete minimum record
- [ ] Ownership: share with both owners named
- [ ] Freshness: share verified in the last six months
- [ ] Outcomes: applications retired, spend avoided, time to answer a vulnerability query

**Exit criteria:** a current list, named owners, funded decisions and gates that keep the record current without manual chasing.

## After day 90

- [ ] Schedule owner attestation once or twice a year. Keep it to a short review
- [ ] Review the scorecard quarterly
- [ ] Add fields only when a specific decision needs them
- [ ] Make the inventory queryable in natural language for leaders

## Anti-patterns to check for

- Tool bought, no owner assigned
- Template with dozens of empty fields
- Rows that are servers, not applications
- Custom and internal tools missing
- AI tools, models and agents out of scope
- Model output approved without human review
- Updates done as an annual audit

## Further reading

The reasoning behind each step, plus tooling trade-offs and security uses, is in our [full guide to application inventory management](https://techcirkle.com/blog/application-inventory-management). If you need the connectors or join layer built, see our [custom software development](https://techcirkle.com/development/custom-software-development) work.

## Frequently Asked Questions

### Is 90 days realistic for a first inventory?

For a mid-sized company, yes, if the record is kept small and the first three feeds are SSO, finance and cloud billing. Completeness comes later.

### Which feeds should be connected first?

Identity provider logs, finance data and cloud billing. Together they cover what people use, what is paid for and what is deployed.

### What are the exit criteria for the discovery phase?

One deduplicated list with one row per application, where each row can be traced back to at least one source record.

### Which fields must a person confirm?

Business owner, technical owner, criticality and data classification. AI can draft them, but they carry accountability.

### What should the first scorecard show?

Coverage, ownership, freshness and outcomes such as applications retired and time taken to answer a vulnerability query.
