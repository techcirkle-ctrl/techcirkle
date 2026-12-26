---
layout: post
title: "Hospital IT Major Incident Runbook: Copy-Ready Templates"
date: 2026-12-26 00:00:00 +0000
categories: ["Templates", "Healthcare"]
tags: ["healthcare", "itsm", "runbook", "incident-response", "templates"]
description: "Copy-ready hospital IT templates: clinical priority matrix, incident roles, downtime notices, recovery checks, change form and AI triage rules."
image: "https://cdn.sanity.io/images/563mnkns/production/4aee6315ff33c82b3d2c20f7a48d0abc03645d94-1600x1067.jpg"
author: "Ayushi Nigam"
---

During a major incident, nobody wants to read a policy. People want a short page that tells them what to do next. The templates here are written for that moment. They are plain text, so you can keep them in version control, print them and change them after every review.

![Hospital clinician in blue scrubs typing on a desktop computer](https://cdn.sanity.io/images/563mnkns/production/4aee6315ff33c82b3d2c20f7a48d0abc03645d94-1600x1067.jpg)

Adapt them to your organisation and have clinical safety, privacy and emergency planning leads approve them before use.

## 1. Clinical priority matrix

```text
P1  Care stopped or unsafe in any clinical area, no safe fallback
P2  Care continues on a fallback, with added risk or delay
P3  Individual or team slowed, normal alternative available
P4  No effect on care or operations today

Rules
- Score clinical and operational impact separately. The higher one wins.
- Critical locations (ED, ICU, theatre, blood bank, pharmacy): raise one level.
- Unknown effect on care: treat as P2 until checked.
- The senior nurse or duty manager may escalate. Do not debate it. Log it.
```

## 2. Roles

```text
Technical lead      Restores service. Decides on technical action.
Clinical lead       Keeps care safe. Decides on downtime and diversion.
Communications      Sends updates on schedule. One voice only.
Scribe              Records times, decisions and who made them.
Vendor liaison      Opens and chases supplier cases.
```

Name a deputy for each. One person should not hold two of the first three roles.

## 3. First 15 minutes

- Confirm the fault from two independent sources.
- Identify the affected clinical workflows from the service map.
- Set the priority and name the leads.
- Open one conference line and one written channel.
- Ask the clinical lead: do we declare downtime?
- Freeze unrelated changes.
- Consider a security cause before restarting or wiping anything.

The final point is easy to forget. If the cause may be an attack, evidence matters and restoring too early can make things worse.

![IT engineer working on a laptop between server racks in a data centre](https://cdn.sanity.io/images/563mnkns/production/ab7a9288f4bf751d46865a04040d6f1fd0c22bbc-1600x1066.jpg)

## 4. Update message

```text
UPDATE 3, 14:30
Not working:   Medication administration record, all adult wards
Do this:       Use downtime form MED-2. Two-person check for all doses.
Still working: Lab results, imaging, phones
Next update:   15:00, even if nothing has changed
Questions:     Ext. ____ (not the service desk)
```

Leave out technical causes. Always give the time of the next update, and keep to it.

## 5. Downtime readiness check (quarterly, per clinical area)

- Printed forms present, current version, enough for 72 hours
- Read-only patient summary opens on the designated device
- That device works without the main network and main login
- Staff on today's shift can find both
- Contact list printed, with numbers tested
- Date of the last practice: ________

## 6. Recovery checklist

```text
[ ] Technical lead confirms the service is stable
[ ] Data integrity checked on a sample of records
[ ] Clinical lead approves return, area by area
[ ] Orders placed on paper entered and reconciled
[ ] Results and medication doses entered and double-checked
[ ] Paper records stored according to policy
[ ] End of downtime announced through every channel used
[ ] Review booked within 7 days, with clinical staff invited
```

## 7. Change form, clinical section

```text
Clinical workflows affected:   ________________
Clinical contact who agreed:   ________________
What staff will notice:        (one sentence, plain words)
Quietest suitable window:      ________________
Pilot area:                    ________________
Roll back if:                  (specific condition and time limit)
Floor support, first shift:    ________________
```

## 8. AI triage rules

```text
AI may:      extract facts, suggest routing, raise priority, group tickets,
             quote approved articles with a link
AI may not:  lower priority, close tickets, change access, answer clinical
             questions, act on systems without approval
Always:      redact identifiers first, log the input, output and human decision
If down:     tickets continue through the normal process, tagged "not triaged"
Review:      monthly, every ticket whose priority a person later raised
```

## 9. Service desk identity check

- Call back on the number held in the staff directory, not one that is offered.
- Use a second factor or manager confirmation for multi-factor resets.
- Apply the same check to senior staff. No exceptions for urgency.
- If a check fails, stop, report it to security and note the time.

## 10. Post-incident review questions

1. Who noticed first, and how?
2. Did the service map predict the impact?
3. When did staff have a safe way to continue?
4. Which message was late, wrong or missing?
5. What did people have to invent?
6. Which template on this page needs to change?

The final question keeps the runbook alive. If the answer is "none" after three incidents in a row, somebody isn't looking hard enough.

The thinking behind these templates, plus metrics and a 90-day plan, is in the full article: [Best Practices for IT Service Management in Healthcare](https://techcirkle.com/blog/best-practices-it-service-management-healthcare). For AI triage with approval gates and audit logs, see [agentic workflow development](https://techcirkle.com/agentic-workflow-development).

## Frequently Asked Questions

### What should a hospital IT runbook contain?

A clinical priority matrix, named roles, first actions, update templates, downtime and recovery checklists, and review questions. Each should fit on a page.

### Who declares downtime in a hospital?

A named clinical or operational lead, advised by the technical lead. Agree the authority and deputies in advance so no time is lost.

### How often should incident updates be sent?

At a fixed interval, commonly every 30 minutes for the most serious incidents, even when there is no news. Reliability matters more than detail.

### Why treat an unknown clinical effect as high priority?

An unclear report could be hiding a safety issue. It is safer to check quickly and lower the priority than to discover the problem later.

### Can these templates be used as they are?

Use them as a starting point. Local clinical safety, privacy and emergency planning leads should adapt and approve them first.
