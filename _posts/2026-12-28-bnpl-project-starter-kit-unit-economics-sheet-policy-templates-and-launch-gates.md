---
layout: post
title: "BNPL Project Starter Kit: Unit Economics Sheet, Policy Templates and Launch Gates"
date: 2026-12-28 00:00:00 +0000
categories: ["Templates", "Fintech"]
tags: ["templates", "fintech", "bnpl", "checklist", "risk-management"]
description: "Copy-ready templates for a BNPL project: unit economics sheet, refund policy table, fallback matrix, decision record and pilot launch gates."
image: "https://cdn.sanity.io/images/563mnkns/production/16d6fafad6ee3c04901d3122fc358fd583ee08c8-1200x800.jpg"
author: "TechCirkle Editorial Team"
---

This kit has five templates for teams that are planning a buy now, pay later product. Each one forces a decision that is cheap to make on paper and expensive to change in code. Copy them into your own repository and fill in the blanks.

![Man paying for an online purchase with a smartphone and bank card](https://cdn.sanity.io/images/563mnkns/production/16d6fafad6ee3c04901d3122fc358fd583ee08c8-1200x800.jpg)

They are planning aids. They are not legal or financial advice.

## 1. Unit economics sheet

Fill in one column per scenario. The example uses a $135 order in four payments, with a quarter paid up front.

| Line | Good terms | Standard card rates | Yours |
|---|---|---|---|
| Merchant fee (5%) | $6.75 | $6.75 | |
| Credit losses (1.83%) | -$2.47 | -$2.47 | |
| Payment collection x4 | -$2.43 | -$5.12 | |
| Funding (8% a year, 6 weeks) | -$0.62 | -$0.62 | |
| Checks and support | -$0.50 | -$0.50 | |
| **Left over** | **$0.73** | **-$1.96** | |

The order size and loss rate are the 2023 figures from the [CFPB's report on six large lenders](https://www.consumerfinance.gov/data-research/research-reports/the-buy-now-pay-later-market/). The merchant fee, funding rate, payment terms and support cost are assumptions.

Then answer:

- What happens if losses rise by one percentage point?
- What is the smallest order that still makes money?
- Which line has an owner who is trying to improve it?

## 2. Roles and licence record

| Question | Answer | Owner | Date checked |
|---|---|---|---|
| Who is the legal lender? | | | |
| Which markets, in which order? | | | |
| Which licence or partner covers each? | | | |
| Which rules are changing in the next 12 months? | | | |
| Who gives legal sign-off on disclosures? | | | |

Starting points for research: the [FCA page on deferred payment credit](https://www.fca.org.uk/firms/regulating-buy-now-pay-later) for the UK, national laws implementing Directive (EU) 2023/2225 for the EU, and the [Department of Financial Services](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr20260223) for New York.

![Phone showing a successful payment beside a credit card](https://cdn.sanity.io/images/563mnkns/production/c10944a0819eb7715490302130e7318d9c27b92c-1200x799.jpg)

## 3. Refund and exception policy

Write the rule in one sentence. If it takes a paragraph, it is not ready.

| Situation | Effect on schedule | Customer message | Ledger entry agreed? |
|---|---|---|---|
| Full refund before first payment | | | |
| Partial refund mid-plan | | | |
| Refund larger than balance | | | |
| Payment fails once | | | |
| Payment fails three times | | | |
| Customer asks to move a date | | | |
| Customer reports hardship | | | |
| Goods never arrive | | | |
| Card dispute on a paid instalment | | | |

Test: give the finished table to somebody in support and to somebody in finance. Ask both what a customer owes after a partial refund. The answers should match to the cent.

## 4. Fallback matrix for credit decisions

For each dependency, decide what happens when it is slow or down. "Approve anyway" is not a valid entry.

| Dependency | Timeout | If no record found | If unavailable |
|---|---|---|---|
| Identity check | | | |
| Fraud and device | | | |
| Credit bureau | | | |
| Bank transaction data | | | |
| Internal exposure | | | |

And for every decision, store:

- [ ] All input values, with source and time
- [ ] Policy version and model version
- [ ] Rules that fired
- [ ] Outcome and limit
- [ ] Reasons shown to the customer

## 5. Pilot launch gates

Do not go live until every box has a name beside it.

**Before the first real loan**

- [ ] Legal sign-off recorded
- [ ] Ledger, processor and bank reconcile daily in test
- [ ] Refund table implemented and tested
- [ ] Duplicate webhooks have no effect
- [ ] Support can find any customer and see their full history
- [ ] Total exposure cap enforced in code

**Stop conditions**

| Signal | Limit | Action | Who decides |
|---|---|---|---|
| First payment missed | ___ % | Freeze new approvals | |
| Unreconciled items older than 2 days | ___ | Pause settlement changes | |
| Decisions made on fallback data | ___ % | Lower limits | |
| Complaints per 1,000 loans | ___ | Review within 24 hours | |

**Before expanding**

- [ ] Two complete repayment cycles observed
- [ ] Actual unit economics compared with sheet 1
- [ ] Outcomes compared across customer groups
- [ ] Decline reasons reviewed by a person

## Where AI may and may not be used

| Task | AI role | Human role |
|---|---|---|
| Reading income documents | Extract fields | Review unclear cases |
| Dispute files | Collect and draft | Decide |
| Balance questions | Explain computed figures | Handle exceptions |
| Credit approval | No generative AI | Own policy and models |
| Calculating balances | None | None, it is code |

## Using the kit

Hold one 90-minute session per template, with finance, risk, support and engineering all present. Start with number 1. If the sheet cannot be made to work with believable numbers, the other four are not needed.

Background on each topic, with architecture and cost ranges, is in the [BNPL app development guide](https://techcirkle.com/blog/bnpl-app-development) by TechCirkle. For help turning completed templates into a working product, see [custom software development](https://techcirkle.com/development/custom-software-development).

## Frequently Asked Questions

### Who should fill in the templates?
Finance, risk, support and engineering together. Most mistakes come from one group assuming what another has decided.

### Can I use these templates commercially?
Yes. Copy and adapt them for your project, and have legal and financial content checked by professionals.

### Which template matters most?
The unit economics sheet. If one order does not make sense, scale will not repair it.

### What is a good stop condition for a BNPL pilot?
The share of customers missing their first payment. Set the limit before launch, based on what your economics can bear.

### How long should a pilot run?
Long enough to see at least two full repayment cycles, which is about three months for six-week plans.
