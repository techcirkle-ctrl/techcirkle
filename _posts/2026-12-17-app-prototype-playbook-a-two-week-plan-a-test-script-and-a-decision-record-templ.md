---
layout: post
title: "App Prototype Playbook: A Two-Week Plan, a Test Script and a Decision Record Template"
date: 2026-12-17 00:00:00 +0000
categories: ["Product Development", "Templates"]
tags: ["templates", "app prototype", "ux research", "product management", "playbook"]
description: "A copy-ready app prototype playbook: a day-by-day two-week plan, a moderated user test script and a one-page decision record template for teams."
image: "https://cdn.sanity.io/images/563mnkns/production/c5cd6e88aef4860bec96109491cb49df65856e03-1600x1067.jpg"
author: "TechCirkle Editorial Team"
---

![Product designer and developer working through paper mobile app wireframes for a prototype sprint](https://cdn.sanity.io/images/563mnkns/production/c5cd6e88aef4860bec96109491cb49df65856e03-1600x1067.jpg)

This page is a working playbook, not an essay. Copy it into your team's repo or wiki and adapt it. It contains three things:

1. A day-by-day **two-week plan** for a high-fidelity app prototype with user testing.
2. A **moderated test script** you can run with five to eight users.
3. A one-page **decision record** template to close the prototype.

Team assumed: a product lead, a designer and part of an engineer's time for anything coded or AI-powered.

## Part 1: The two-week plan

### Day 1–2: Assumptions and questions

- [ ] Run a 90-minute workshop. List every assumption the product depends on.
- [ ] Rank each by **risk** (how bad if wrong) and **uncertainty** (how little we know).
- [ ] Turn the top 3–5 into falsifiable test questions.
- [ ] Confirm each is a *prototype* question (comprehension, desirability, flow), not a feasibility question (proof of concept) or retention/pricing question (MVP).
- [ ] Define the target user and start recruiting 6–8 of them for days 8–9.

Example question format:

```text
Q1: Can a first-time user complete onboarding and reach <core action>
    in under 2 minutes without help?
    Pass: >= 4 of 5 users succeed unaided.
```

### Day 3–4: Flows and wireframes

- [ ] Map only the 2–3 critical journeys.
- [ ] Sketch on paper, then build grey-box wireframes with real labels.
- [ ] Run one quick internal hallway test to catch obvious confusion.
- [ ] Start a **"not yet solved" list**: integrations, data sources, permissions, compliance, error and empty states.

### Day 5–7: High-fidelity build

- [ ] Apply brand, typography and spacing.
- [ ] Generate realistic content with AI (names, transactions, messages, edge cases). No lorem ipsum.
- [ ] Link interactions for the critical journeys.
- [ ] Add at least one unhappy state per journey (error, empty, slow).
- [ ] If a journey depends on camera, location or a live AI response, build that piece as a small coded component.
- [ ] Label the prototype: what is real, what is simulated, what is not designed.

### Day 8–9: User testing

- [ ] 5–8 moderated sessions, 30–45 minutes each, recorded with consent.
- [ ] Use the script in Part 2.
- [ ] Log task success, time on task and hesitations or wrong taps per task.
- [ ] If testing an AI feature, inject at least one wrong or low-confidence answer.

### Day 10: Synthesis and decision

- [ ] Score every question: **validated / invalidated / unclear**.
- [ ] Use AI transcription and clustering to speed synthesis; a person makes the final interpretation.
- [ ] Decide: **iterate, proceed to MVP, pivot, or stop**.
- [ ] Fill in the decision record in Part 3.

![UX and UI design process with wireframe prototype sketches for a mobile app and website](https://cdn.sanity.io/images/563mnkns/production/b45766284bb5ab6dff3c15a378b869c1afc02db2-1600x900.jpg)

## Part 2: Moderated test script

Adapt the bracketed parts. Keep the facilitator's tone neutral throughout.

```text
INTRO (3 min)
"Thanks for joining. We're testing an early design, not you. There are
no wrong answers. Please think aloud as you go. I may not answer
questions during tasks, because I want to see how the design works on
its own. Is it OK if we record the screen and audio?"

CONTEXT (5 min)
- "Tell me about the last time you [did the job this app supports]."
- "What do you use for that today?"  <- current workaround
- "What's most annoying about it?"

TASKS (20-30 min) - one at a time, read aloud, then stay quiet
T1: "You need to [core action]. Show me how you'd do that."
T2: "[Something changed]. Show me how you'd update it."
T3: "[Find a specific piece of information]."
T4 (AI features): "Here's a suggestion from the app. What would you do with it?"
    -> facilitator has queued a wrong or low-confidence answer

For each task, note: success Y/N, time, hesitations, wrong taps, quotes.

If stuck > 60s: "What are you looking for?" (don't point)

WRAP-UP (5 min)
- "What, if anything, was confusing?"
- "If this existed tomorrow, would it replace what you use now? Why?"
- "Anything we didn't ask about that we should have?"
```

Testing tips:

- Recruit real target users, never colleagues.
- Tasks, not tours. Behaviour is evidence; opinions are colour.
- Five users per round surfaces most major issues. Two rounds of five beats one of ten.

## Part 3: Decision record template

```markdown
# Prototype Decision Record: <product / feature>
Date: <yyyy-mm-dd>    Owner: <name>    Fidelity: <wireframe | hi-fi | coded>

## What we set out to learn
| # | Question | Pass criterion |
|---|----------|----------------|
| Q1 |  |  |

## What we learned
| # | Result (validated / invalidated / unclear) | Evidence |
|---|---|---|
| Q1 |  | e.g. 4/5 completed in < 2 min |

## Decision
<iterate | proceed to MVP | pivot | stop> - one paragraph on why.

## Carry forward
- Validated flows:
- Design tokens / components:
- Prompts and evaluation examples (AI features):

## Discard
- Prototype code, mocked APIs, untested screens

## Backlog with explicit assumptions
- <feature> - assumes <...>; untested

## Not yet solved
- Integrations / data / permissions / compliance / offline
```

## Budget reference

Typical 2026 ranges for professionally run work:

| Fidelity | Cost (USD) | Duration |
|---|---|---|
| Low-fidelity wireframes | $2,000–$6,000 | ~1 week |
| High-fidelity clickable + user testing | $8,000–$25,000 | 2–4 weeks |
| Functional / coded (incl. live AI) | $20,000–$60,000 | 3–6 weeks |

Background and reasoning behind this playbook: read the full guide on TechCirkle at https://techcirkle.com/blog/app-prototype

If your prototype includes an AI feature, our [AI development services](https://techcirkle.com/ai-development-services) team can help design the failure-injection and evaluation parts.

## Frequently Asked Questions

### Can this two-week plan work for a web app as well as mobile?

Yes. The structure is the same; only the tools and device-specific checks change.

### What if we can't recruit users in time for day 8?

Start recruiting on day 1. If it still slips, move testing rather than replacing real users with colleagues, who know too much to be useful testers.

### How do I set a pass criterion for a test question?

Pick an observable threshold before testing, such as at least four of five users completing a task unaided within a set time.

### Do we need the decision record if the answer is obvious?

Yes. It takes under an hour and prevents months of later debate about scope and cuts.

### Should the test script change for AI features?

Add a task where the facilitator serves a wrong or low-confidence answer and observe whether users notice and can correct it.

### What should we do with prototype code after day 10?

Discard it by default. Carry forward validated flows, design tokens, findings, and prompts and evaluation examples for AI features.
