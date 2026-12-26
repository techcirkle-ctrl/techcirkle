---
layout: post
title: "Web Development Billing Templates: Contract Checklist, Change Note, Invoice and Reminders"
date: 2026-12-26 00:00:00 +0000
categories: ["Templates", "Web Development"]
tags: ["templates", "billing", "web-development", "freelancing", "checklist"]
description: "Copy-ready billing templates for web development: terms checklist, payment schedule, change note, invoice wording, AI clause and reminder emails."
image: "https://cdn.sanity.io/images/563mnkns/production/7f03b29170d0b57a86b8c0a5018f40ef10549a36-1600x1066.jpg"
author: "TechCirkle Editorial Team"
---

Advice on billing is easy to find. Templates you can actually paste into a document are harder to come by. This page collects the ones that web teams need most, in plain text so that you can keep them in a repository and improve them over time.

![Woman at a desk reviewing an invoice beside an open laptop](https://cdn.sanity.io/images/563mnkns/production/7f03b29170d0b57a86b8c0a5018f40ef10549a36-1600x1066.jpg)

They are starting points and not legal advice. Have a lawyer in your country check anything that goes into a contract.

## 1. Terms checklist

Before work begins, confirm that the agreement answers each question.

- Which billing model applies: fixed, time and materials, capped, milestone or retainer?
- What are the rates, and when can they be reviewed?
- When are invoices sent, to whom and through which channel?
- How many days does the client have to pay, and in which currency?
- Is a purchase order required, and who raises it?
- How long does the client have to query an invoice?
- What happens if payment is late?
- When does ownership of the code transfer?
- Which costs are excluded, such as hosting, licences and AI usage?
- How can either side end the agreement?

## 2. Milestone payment schedule

```text
Project total: 60,000

M1  25%  Agreement signed, team reserved
M2  20%  Technical design and prototype accepted in writing
M3  25%  Core user journeys working on staging
M4  20%  Acceptance test list passed
M5  10%  30 days after launch, critical defects closed

Acceptance: a milestone is accepted when confirmed in writing, or when
no specific written objection is received within 10 business days.
```

Check each trigger with this question: could someone outside the project tell whether it has happened? If not, rewrite it.

## 3. Change note

```text
Change no:        CR-___
Requested by:     ____________   Date: ________
What changes:     (one or two sentences)
Why:              (business reason)
Cost:             ____ (fixed / estimated hours at agreed rate)
Schedule effect:  ____ working days
Other effects:    (dependencies, running costs, removed scope)
Approved by:      ____________   Date: ________

Work starts after approval.
```

Aim to return it within two working days of the request. Slow answers push people back to informal agreements.

![Close-up of a person using a calculator next to a laptop](https://cdn.sanity.io/images/563mnkns/production/523406953aa8e7fff2f0a0d2e1a38233808f9c0c-1600x1068.jpg)

## 4. Invoice line wording

Use this pattern: **deliverable + evidence + reference**.

```text
Weak:    Development, 38 hours
Better:  Checkout redesign, milestone 3 of 5: guest checkout and saved
         cards live on staging, accepted 4 March (SOW 2.3)

Weak:    Extra work
Better:  CR-007 CSV export for orders, approved by J. Lee, 12 March

Weak:    (nothing shown)
Better:  Additional language toggle, 6 hours, no charge
```

## 5. AI disclosure clause (plain-language draft)

```text
The supplier may use AI-assisted development tools. Client confidential
data and personal data will not be entered into these tools without prior
written consent. A qualified engineer reviews all generated code before it
is merged. Ownership of deliverables follows clause __. A list of the tools
in use is available on request.
```

Ask the client whether their own policies add restrictions. Regulated organisations often have them.

## 6. AI and third-party running costs

```text
Service        Account owner   Monthly estimate   Hard limit   Alert at
Hosting        Client          ____               ____         ____
Email          Client          ____               ____         ____
LLM provider   Client          ____               ____         70%
Monitoring     Supplier        ____               ____         ____
Handling fee on supplier-paid items: ____ %
```

Fill in the estimate before the feature is built. Usage-based costs should never sit inside a fixed fee.

## 7. Retainer summary

```text
Month: ________     Reserved: __ days   Used: __   Rolled over: __ (max __)
Completed:
Found and fixed:
Planned next month:
Decisions needed from you:
```

Attach it to the retainer invoice. The budget owner may read nothing else.

## 8. Reminder sequence

```text
3 days before due:  "Invoice 1042 is due on Friday. Do you have everything
                     you need from us to process it?"
1 day after:        "Invoice 1042 was due yesterday. Could you confirm the
                     payment date?"
7 days after:       Phone call to the project lead
14 days after:      Formal written notice citing the payment clause
```

Ask a question in each message, because questions get answers. Statements get filed.

## 9. Monthly review

- Average days from invoice to payment
- Percentage of invoices paid on time
- Percentage queried, with reasons
- Approved work not yet billed
- Estimated versus actual effort by task type

## Using the set

Keep the files in a private repository with a short changelog. When a dispute happens, ask which template would have prevented it, and edit that one. After a year, you will have terms that reflect your real projects and not somebody else's.

The reasoning behind each template is explained in the full article: [Best Practices for Billing Clients for Web Development Services](https://techcirkle.com/blog/best-practices-billing-clients-web-development-services). To automate the flow between your board, contracts and accounting tool, see our [agentic workflow development](https://techcirkle.com/agentic-workflow-development) page.

## Frequently Asked Questions

### Can I use these billing templates in my own contracts?

Yes, as drafts. Adapt them to your services and have a local lawyer review the legal terms, particularly payment, ownership and late fees.

### What is the most useful template to start with?

The change note. Unpriced scope changes cause many invoice disputes, and a one-page note prevents them.

### How should I word a milestone?

State something an outsider could verify, along with the evidence. Name the user journeys, the environment and the acceptance method.

### Do I need an AI clause in a web development contract?

It is strongly advisable. It should cover tool use, data handling, human review and ownership, and it should leave room for the client's own policies.

### Why keep billing templates in version control?

You get a history of what changed and why, everybody uses the current version, and improvements after a dispute are easy to record.
