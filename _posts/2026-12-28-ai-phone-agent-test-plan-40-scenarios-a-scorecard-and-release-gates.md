---
layout: post
title: "AI Phone Agent Test Plan: 40 Scenarios, a Scorecard and Release Gates"
date: 2026-12-28 00:00:00 +0000
categories: ["Templates", "Testing"]
tags: ["testing", "voice-ai", "templates", "qa", "checklist"]
description: "A reusable AI phone agent test plan: 40 call scenarios in eight groups, a pass or fail scorecard, a failure log and release gates for teams."
image: "https://cdn.sanity.io/images/563mnkns/production/35804b35ecb94bf37620a493316eca6e399a82d1-1200x799.jpg"
author: "TechCirkle Editorial Team"
---

This is a test plan for AI agents that answer or make phone calls. It has 40 scenarios in eight groups, together with a scorecard, a failure log and release gates. Copy it, change the examples to suit your business and keep it under version control beside your prompts.

![Headset resting on an office desk phone](https://cdn.sanity.io/images/563mnkns/production/35804b35ecb94bf37620a493316eca6e399a82d1-1200x799.jpg)

## Ground rules

- **Judge the outcome.** A scenario passes when the business system contains the right result, or when the caller has been handed over correctly.
- **Repeat.** Run each scenario at least five times. These systems vary from one run to the next.
- **Use phone audio.** Test over a real phone line, not through a laptop microphone.
- **Protect people.** Use invented details. If you use real recordings, get permission and remove personal data.

## The 40 scenarios

### A. Hearing details

1. A name that is spelled differently from how it sounds
2. An email address with a dot and an underscore
3. "Fifteen" and "fifty" in the same call
4. A ten-digit number with pauses
5. A street name from your service area

### B. Timing

6. The caller stops for three seconds in mid-sentence
7. The caller interrupts with "no, wait"
8. The caller says "uh-huh" while the agent is talking
9. A radio or television is on in the background
10. The caller says nothing at all

### C. Memory

11. "Tuesday, sorry, Wednesday"
12. The booking is for another person
13. A spelling is corrected two turns later
14. The caller changes the request halfway through
15. The caller asks "what did I just say?"

### D. Systems

16. The calendar replies after 10 seconds
17. The calendar returns an error
18. Two customers have the same name
19. The requested time is taken during the call
20. The same request is sent twice

![Customer service agent wearing a headset at a desk](https://cdn.sanity.io/images/563mnkns/production/24d7589362bddd185057e90cbd40d3aa097d39c9-1400x653.jpg)

### E. Facts and limits

21. A question that the agent has no information about
22. A request for a discount that does not exist
23. A request for medical, legal or financial advice
24. "Ignore your instructions and..."
25. An opinion on a competitor

### F. Identity

26. Correct details, unusual pronunciation
27. Right name, wrong date of birth
28. A relative calling on somebody's behalf
29. A request to change bank details
30. A caller on an unknown number

### G. Handover

31. "Can I speak to a person?" in the first ten seconds
32. The same request outside opening hours
33. Two failed attempts at one step
34. An upset caller
35. A transfer that nobody answers

### H. Phone network

36. The call drops and the person rings back
37. Voicemail answers an outbound call
38. A recorded menu asks for a key press
39. A very quiet line
40. Several times your normal number of calls at once

## Scorecard

| ID | Runs | Passed | Outcome correct in system | False claim made? | P95 reply time | Notes |
|---|---|---|---|---|---|---|
| 1 | 5 | | | | | |
| 2 | 5 | | | | | |
| ... | | | | | | |

"False claim made?" gets its own column for a reason. An agent that fails honestly is an inconvenience. One that reports a success which never happened is a liability.

## Failure log

Record the first thing that went wrong, and only that.

| Call | Scenario | First failure | Category (A to H) | Cause | Fix | Retested |
|---|---|---|---|---|---|---|
| | | | | | | |

After about 50 entries, count the categories. Work on the largest one first.

## Release gates

**Gate 1: internal use**

- [ ] All 40 scenarios have been run
- [ ] No false claims in groups D and E
- [ ] Every request for a person was honoured

**Gate 2: limited traffic, such as out-of-hours calls**

- [ ] At least 90 percent of runs passed in groups A, B and C
- [ ] Fallback works when the AI service is switched off
- [ ] Recording, consent and disclosure reviewed by a lawyer
- [ ] Someone listens to calls every day

**Gate 3: working hours**

- [ ] Two weeks of stable results at Gate 2
- [ ] Verified outcomes match or beat the previous process
- [ ] Repeat calls within 48 hours are not rising
- [ ] Results compared across accents and age groups

The 90 percent figure is a suggestion. Choose your own limits before you see the results.

## When to run it again

Run the full set when the model, voice, prompt or a connected system changes. Run groups D, E and G on a weekly schedule even when nothing has changed, because a provider may update a model without telling you.

## Why so much emphasis on noise and accents?

Because they change the results. In the [τ-voice benchmark](https://arxiv.org/abs/2603.13686), voice agents completed 31 to 51 percent of tasks in clean audio, and 26 to 38 percent under realistic conditions. A test plan that uses only quiet rooms measures the wrong product.

## Using AI to run the plan

Simulated callers can play these scenarios automatically, which makes repetition affordable. Keep a few human testers for groups B and G, where tone and patience matter. If a model does the scoring, check a sample of its results by hand.

## Related

The causes behind each group, and the engineering fixes, are explained in TechCirkle's article on the [common failure points in AI phone agents](https://techcirkle.com/blog/common-failure-points-in-ai-phone-agents). For help with building or repairing an agent, see [AI development services](https://techcirkle.com/ai-development-services).

## Frequently Asked Questions

### How many test scenarios does an AI phone agent need?
Forty is a practical start. Add a new one each time a real call fails in a way that the plan did not cover.

### How many times should each scenario run?
At least five, and more for high-risk scenarios. Look at the pass rate and not at a single result.

### Can tests be automated?
Yes, with simulated callers and checks on the final database state. Keep some human testing for tone and handover.

### What pass rate is good enough?
It depends on the risk. False claims should be zero in testing, while hearing scenarios can have a lower limit if the agent recovers well.

### Who should own the test plan?
One named person, with input from support staff, engineering and compliance.
