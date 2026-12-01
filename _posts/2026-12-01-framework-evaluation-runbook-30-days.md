---
layout: post
title: "Engineering Notes: A 30-Day Runbook for Evaluating a Mobile Framework"
date: 2026-12-01 00:00:00 +0000
categories: ["Engineering Notes", "Mobile"]
tags: ["runbook", "mobile", "architecture-decision-record", "flutter", "react-native", "kotlin-multiplatform"]
description: "Engineering notes on choosing between cross-platform frameworks in 30 days: week-by-week tasks, what to measure and a decision record template."
image: "https://cdn.sanity.io/images/563mnkns/production/363eec23e41cfe1f21af2fec2cffc633b7a6137c-1600x1067.jpg"
author: "TechCirkle"
---

These are working notes on how we run a framework evaluation for a mobile product. The goal is a decision backed by evidence from your own product and team, reached in about a month. That is far cheaper than discovering the answer in production.

The notes assume you are choosing among the usual options: Flutter, React Native, Kotlin Multiplatform, .NET MAUI, a web-based hybrid, or fully native.

![Developer holding a smartphone beside app wireframes and a monitor showing code](https://cdn.sanity.io/images/563mnkns/production/363eec23e41cfe1f21af2fec2cffc633b7a6137c-1600x1067.jpg)

## Ground rules

- Evaluate against the product and the team, not a generic ranking.
- Test the hardest feature, not the easiest. Every framework handles lists and forms.
- Use real devices, including a mid-range Android phone.
- Time-box it. Four weeks, two candidates.
- The output is a written decision record, not a slide deck.

## Week 1: Inventory

Produce three short lists. No code this week.

**1. The hardest three features.** The most demanding things the app must do. Typical entries: real-time video, Bluetooth devices, background location, on-device models, offline sync with conflict handling.

**2. Platforms over three years.** Mobile only, or also web and desktop? Shared web code favours React Native. One codebase across mobile and desktop favours Flutter or MAUI.

**3. Team skills, honestly.** A team's current language is the strongest single predictor of delivery speed. React developers ship fastest in React Native, Kotlin developers in KMP, C# developers in MAUI. Also record who has real native iOS and Android experience.

If the roadmap has AI features, add a fourth list: which run on the device and which in the cloud. Cloud features are framework-neutral. On-device features depend on native APIs and constrain the choice.

Exit criterion: the three lists are written and agreed by product and engineering.

## Week 2: Shortlist and slice

Pick two candidates from the inventory. Rough guide:

| Signal from week 1 | Leans toward |
| --- | --- |
| Existing React and TypeScript skills, web app sharing logic | React Native |
| Heavily branded, animated, identical-everywhere UI, new team | Flutter |
| Existing native apps or skills, platform fidelity required | Kotlin Multiplatform |
| Microsoft shop, line-of-business apps including Windows | .NET MAUI |
| Forms-driven internal tool or companion to a web product | Ionic with Capacitor, or a PWA |
| Product built around edge-of-hardware capability | Fully native |

For each candidate, build a thin vertical slice of the hardest feature. Rules for the slice:

- It runs on real iOS and Android devices.
- It includes the native integration the feature needs. Do not mock the difficult part.
- It goes through the real build and release path at least once.
- The team uses its normal tooling, including AI coding assistants, and notes how useful the suggestions were. Assistants are stronger in ecosystems with more public examples.

Exit criterion: two working slices, however rough.

## Week 3: Measure

Measure what matters for this product. A baseline set:

- Startup time
- Scroll performance on a mid-range Android device
- Build time and release time
- Time taken to build the slice
- Number and health of third-party packages the slice needed
- For on-device AI: whether maintained packages exist for the runtimes on both platforms, and how quickly they tracked the last operating system release

In the same week, review the hiring market for both options: how many candidates exist in your city or remote pool, and at what cost.

Record results in one table, side by side. Resist adding a weighted score. The numbers inform a judgement, they do not replace it.

![Designer sketching mobile app interface screens on paper](https://cdn.sanity.io/images/563mnkns/production/110c086aad34eecb15470d767e4a3aa11f50c343-1600x1067.jpg)

## Week 4: Decide and set the operating rules

Write the decision record (template below). Then settle two operational points before the first sprint:

- **Upgrade cadence.** Framework upgrades need scheduled time every few months, and each major operating system release needs a compatibility pass. Put both on the calendar.
- **Ownership of native expertise.** Name the person responsible for iOS and for Android. A cross-platform team with no native expertise is the most common cause of projects that stall at 90 per cent.

Exit criterion: decision record merged into the repository, cadence and owners assigned.

## Decision record template

Keep it to one page. Store it in the repo next to the code.

```markdown
# ADR-001: Mobile framework

Date:
Status: Accepted
Owners:

## Context
- Product summary (two sentences)
- Hardest three features
- Platforms required over three years
- Team skills today
- AI features: on-device vs cloud

## Options considered
1. <Candidate A>
2. <Candidate B>
3. Options ruled out early, with one line each

## Evidence
- Slice results for A and B (link to table)
- Hiring market notes
- Package and tooling observations

## Decision
We will use <framework> because ...

## Consequences
- What gets easier
- What gets harder
- Feature areas that will be native, and why

## Exit cost
What we would do if this proves wrong, and what it would cost.

## Revisit when
Conditions that should trigger a review of this decision.

## Operating rules
- Upgrade cadence:
- Native expertise owner (iOS):
- Native expertise owner (Android):
```

## Notes on exit cost

The exit-cost section is the one most often left blank. Fill it in. As a starting point: Kotlin Multiplatform leaves you with native apps. React Native and Flutter can host native screens, so a move can be gradual. A hybrid would need a rewrite.

## Notes on budget

If the record includes a cost comparison, use realistic figures. A cross-platform build costs 60 to 75 per cent of two separate native builds for the same scope, not half. Design, backend, product management and quality assurance are not reduced by the framework.

## Why the slice matters most

Two weeks of prototyping the difficult feature tells you more than any comparison article, because it tests the framework against your product and your team. If you cut anything from this runbook, do not cut that.

Background on each framework, and the reasoning behind this plan, is in the full article: [Cross-Platform Frameworks in 2026: How to Choose One You Won't Regret](https://techcirkle.com/blog/cross-platform-frameworks). If you would like experienced engineers to run the evaluation alongside your team, see our [mobile app development](https://techcirkle.com/development/mobile-app-development) practice or [get in touch](https://techcirkle.com/contact-us).

## Frequently Asked Questions

### Is 30 days enough to evaluate a mobile framework?

Yes, if the scope is two candidates and one hard feature. The point is evidence from a real slice, not a complete survey of every option.

### What is a vertical slice in this context?

A thin, working version of the hardest feature that runs end to end on real devices, including the native integration it depends on.

### Which metrics should the evaluation record?

Startup time, scroll performance on a mid-range Android device, build and release time, and how long the slice took to build. Add package health and hiring notes.

### What belongs in a framework decision record?

Context, options considered, evidence, the decision, consequences, exit cost, conditions for revisiting it, and operating rules such as upgrade cadence and native ownership.

### Why assign native expertise before the first sprint?

Because the hardest bugs appear at the boundary between shared code and the platform. Without a named owner for each platform, they tend to stall the project late.
