---
layout: post
title: "A Four-Question Framework for Sourcing IT: MSP, Project Provider or In-House?"
date: 2026-12-08 00:00:00 +0000
categories: ["Engineering Management", "IT Strategy"]
tags: ["framework", "managed services", "sourcing", "engineering management", "automation"]
description: "A practical four-question framework for deciding whether each IT function belongs with an MSP, a project-based provider or your own team."
image: "https://cdn.sanity.io/images/563mnkns/production/6a6318858033591f73f33c050c63a90ef0b1a832-1600x1067.jpg"
author: "Shekhar Suman"
---

![IT engineers working together in a network server room](https://cdn.sanity.io/images/563mnkns/production/6a6318858033591f73f33c050c63a90ef0b1a832-1600x1067.jpg)

Most sourcing decisions in IT are made one contract at a time, under deadline pressure, by whoever is holding the budget that quarter. The result is a patchwork: an MSP here, a consultancy there, a few internal heroes holding it all together. This page offers a repeatable alternative — a four-question framework you can apply to every function in your estate, then use to decide whether it belongs with a managed service provider, a project-based IT service provider or your own team.

## Background: The Three Options

- **Project-based IT service provider** — delivers a defined piece of work and leaves. Paid hourly, by time and materials or a fixed fee. Strong on specialist depth.
- **Managed service provider (MSP)** — a type of IT service provider that owns ongoing operation of systems under an SLA, typically billed per user or device. Strong on continuous, standard coverage.
- **In-house team** — your own staff, now considerably more capable thanks to AI-driven automation tools.

## Step 1: List Your Functions

Write down every distinct IT function. A typical mid-sized list:

```text
- Endpoint management
- Identity and access
- Network and VPN
- Cloud infrastructure operations
- Backup and disaster recovery
- Security monitoring and response
- Help desk (L1/L2)
- CI/CD and deployment
- Core product / custom applications
- Data platform
- Compliance evidence
- Upcoming projects (migrations, audits, implementations)
```

## Step 2: Ask Four Questions of Each

**Q1. Ongoing or bounded?**
Continuous operation points toward an MSP or internal team. A finish line points toward a project provider.

**Q2. Standard or distinctive?**
Commodity infrastructure and tools suit an MSP's repeatable processes. Systems that encode how your business is different — especially your product — suit your own team or a specialist partner.

**Q3. What does failure cost?**
If an hour of downtime is expensive, you need contracted accountability and 24/7 monitoring, from either an MSP or a well-equipped internal on-call rotation.

**Q4. How automatable is it?**
Routine, policy-driven work can increasingly be automated with AI agents. Either automate it in-house or insist your MSP does and shares the savings. Judgement-heavy work still needs experienced people.

![Technicians analysing data on a laptop in a server hub](https://cdn.sanity.io/images/563mnkns/production/27a8ca073539fe830fdf813b43b9db4fc12b2aa9-1200x675.jpg)

## Step 3: Score and Assign

A simple scoring grid helps make the conversation concrete:

| Function | Ongoing? | Standard? | Failure cost | Automatable | Assign to |
|---|---|---|---|---|---|
| Endpoint management | Yes | Yes | Medium | High | MSP (automation-heavy) |
| Security monitoring | Yes | Mostly | High | Medium | MSP/MDR |
| Help desk L1 | Yes | Yes | Low | Very high | In-house agent or automated MSP |
| Cloud migration | No | No | High | Low | Project provider |
| Core product | Yes | No | High | Low | In-house + dev partner |
| Compliance readiness | No | Mostly | Medium | Medium | Project provider |

The pattern most organisations end up with: an MSP for the baseline, project providers for bounded initiatives, and internal ownership of architecture and product.

## Step 4: Document the Boundaries

Once assigned, write a shared responsibility matrix. For every system, name who is responsible, who is accountable, who is consulted and who is informed — for both normal operation and incidents. Store it alongside your infrastructure code and review it whenever ownership changes.

Also agree:

- One incident commander per incident, across vendors.
- Shared access to the same telemetry.
- Rules for what automated agents may do in your environment.

## Common Pitfalls When Applying the Framework

- **Scoring by budget owner rather than by function.** Score the work, not the department that pays for it.
- **Treating "standard" as permanent.** A function becomes distinctive the moment it is tied to your product or a compliance obligation.
- **Ignoring the seams.** Two functions assigned to different parties need an explicit handoff, especially for certificates, DNS and deployment environments.
- **Forgetting exit.** For every function assigned to a provider, note how you would move it elsewhere and keep accounts and configuration in your own name.

## Step 5: Revisit Annually

The answers to Q4 are changing fast. A function that needed an outsourced help desk two years ago may now be handled by one engineer and a well-guarded agent. Re-run the framework at every major renewal.

If you want help building that automation, TechCirkle's [agentic workflow development](https://techcirkle.com/agentic-workflow-development) team designs internal IT agents with proper guardrails.

The full comparison — accountability, pricing incentives, contract questions and common mistakes — is in the original article: [IT service provider vs managed service provider differences](https://techcirkle.com/blog/it-service-provider-vs-managed-service-provider).

## Frequently Asked Questions

### How do I decide what to outsource to an MSP?

Outsource functions that are ongoing, standardised and costly to get wrong, such as endpoint management, backups and security monitoring.

### When should I use a project-based IT provider?

When work has a clear end state, such as a migration, implementation or assessment, or needs specialist depth.

### What should stay in-house?

Architecture, governance and your core product, plus increasingly automatable routine work if you have the tooling.

### How often should we revisit IT sourcing decisions?

At least annually or at each major contract renewal, because automation is changing the economics quickly.

### What is a shared responsibility matrix?

A document assigning responsibility and accountability for each system and incident type across all providers and internal teams.
