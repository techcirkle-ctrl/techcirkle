---
layout: post
title: "PSP Payout Reconciliation: Engineering Notes on Fees, Refunds and Chargebacks"
date: 2026-12-14 00:00:00 +0000
categories: ["fintech", "engineering"]
tags: ["payments", "reconciliation", "fintech", "data engineering", "ledger"]
description: "Engineering notes on reconciling PSP payouts: rebuilding net from gross, booking fees, refunds and chargebacks, and typing the breaks that remain."
image: "https://cdn.sanity.io/images/563mnkns/production/7202e95799978cb09757468b613c459c3321f9ff-1600x900.jpg"
author: "Shekhar Suman"
---

![Variance and reconciliation reports spread across a desk beside a laptop](https://cdn.sanity.io/images/563mnkns/production/7202e95799978cb09757468b613c459c3321f9ff-1600x900.jpg)

Of all the reconciliation flows a company runs, payment service provider (PSP) payouts are usually the one that generic tools handle worst. These notes describe how we approach the problem when building payout reconciliation into a product or finance platform. They assume a card or wallet processor that pays out daily, net of fees, refunds and disputes. The broader context, including other use cases like intercompany and AR cash application, lives in the [full article on account reconciliation software use cases](https://techcirkle.com/blog/account-reconciliation-software-use-cases).

## The shape of the problem

Three systems each hold part of the truth:

| System | What it knows |
|---|---|
| Billing / product DB | Gross charges and refunds, by invoice or order |
| PSP settlement report | Every balance movement, grouped by payout |
| Bank | One net credit per payout |

The settlement report is the only bridge between gross and net. If you reconcile billing directly against the bank with a "fees are roughly 3 percent" fudge, it will work until the first chargeback lands on an already-paid invoice. After that it will not.

## Three layers of matching

We treat a payout as three reconciliations stacked on each other:

1. **Payout to bank (1:1).** The payout ID, net amount and arrival date against one bank credit. Usually trivial, with a small date window for bank posting lag.
2. **Payout to settlement lines (1:many).** The sum of every balance movement tagged with that payout ID must equal the net amount exactly. No tolerance here: the PSP's own report should tie to the cent.
3. **Settlement lines to ledger (1:1 per line).** Each charge to an invoice, each refund to a credit note, each fee and dispute to the right expense or contra-revenue account.

Layer 2 is the control. If it fails, either the report is incomplete or you have parsed it wrong, and nothing in layer 3 should be trusted until it passes.

## Worked example

One daily payout of $47,861.85 arrives in the bank. The settlement report for that payout contains:

```text
type          count   amount (USD)
charge          412      50,240.00
refund            6      -1,180.00
chargeback        1        -640.00
dispute_fee       1         -15.00
processing_fee  412        -543.15
-----------------------------------
net                       47,861.85
```

Layer 2 checks that `50,240.00 - 1,180.00 - 640.00 - 15.00 - 543.15 = 47,861.85`. It does, so we move on.

Layer 3 posts, in principle:

```text
Dr Bank                      47,861.85
Dr Processing fees expense      543.15
Dr Refunds (contra-revenue)   1,180.00
Dr Chargeback losses            640.00
Dr Dispute fees expense          15.00
   Cr PSP clearing                     50,240.00
```

Debits total 50,240.00, which equals the gross charges that were booked into clearing when the invoices were paid.

In practice we route everything through a PSP clearing account: charges increase it as invoices are paid, the payout and its deductions clear it down. The clearing account should return to zero for each payout. A non-zero residual per payout ID is your cleanest single health metric.

![Analyst cross-checking settlement report lines against ledger entries on two screens](https://cdn.sanity.io/images/563mnkns/production/48215bd85b1e50649fdc1c38da2d7f46a9270efb-1600x1067.jpg)

## Where the breaks come from

Real payouts rarely tie perfectly at layer 3. The point is to label each break with a specific cause rather than forcing a match. The ones we see most:

- **Capture/settle timing.** A charge captured on the 31st settles on the 1st and appears in next month's payout. Type: `timing`. Resolves itself; should age out within days.
- **Cross-payout refunds.** A refund in today's payout relates to a charge from an earlier one. Link by original charge ID, not by payout. Type: `cross_payout_link`.
- **Chargeback on a paid invoice.** The ERP shows the invoice as settled; the PSP has pulled the money back. Needs the invoice reopened or a loss booked. Type: `dispute`. This is the one that needs a human decision.
- **Fee drift.** The effective fee rate jumps, say from 2.9 percent to 3.4 percent, because of card mix or a pricing change. Every line still ties, but the pattern is wrong. This is an anomaly signal, not a match failure.
- **Currency conversion.** Charges in EUR, payout in USD. Store original amount, original currency, the rate used and the rate source on every line, or FX differences become indistinguishable from errors.
- **Reserves and holds.** Part of the balance is held back and released later. Model reserves as their own movement type with their own clearing account.

## Data model notes

A few decisions that save pain later:

- **Integers in minor units** for every amount. Never floats.
- **Keep the PSP's IDs** (balance transaction, charge, refund, dispute, payout) as first-class columns. They are your join keys across all three layers.
- **Ingest both batch and webhooks** into the same event table. Reports are authoritative; webhooks are early warnings.
- **Append-only events.** A reversed refund is a new event, not an update.
- **Idempotent postings** keyed by the PSP movement ID, so re-running a day never double-books.

## Where AI fits

Once layers 1 and 2 are deterministic and layer 3 has typed exceptions, an agent can usefully work the `dispute` and `cross_payout_link` queues: pull the dispute record, find the invoice, check whether a response was filed, and draft the journal with evidence. It drafts into a queue; a person approves; plain code posts. Nothing an agent produces touches the ledger directly. This approve-first pattern is what we build in [agentic workflow development](https://techcirkle.com/agentic-workflow-development) engagements. If payouts are part of your product, for example a marketplace or payment facilitator, the engine itself is usually [custom software development](https://techcirkle.com/development/custom-software-development) rather than a packaged tool.

## Frequently Asked Questions

### Why reconcile against the settlement report instead of billing directly?

Billing records gross sales and the bank records net payouts. Only the settlement report lists every fee, refund, dispute and reserve movement that turns one into the other.

### Should the payout-to-settlement check allow a tolerance?

No. The PSP's own report should sum to the payout amount exactly. A difference means the report is incomplete or the parser has a bug, and it should block further matching.

### What is a PSP clearing account and why use one?

It is a ledger account that holds money owed to you by the processor. Charges increase it and payouts clear it. If it does not return to zero per payout, something is unexplained.

### How should refunds from earlier payouts be matched?

Link them by the original charge ID rather than by payout. Matching by payout alone will make every cross-payout refund look like an error.

### How do you detect a processor fee increase?

Track the effective fee rate per payout over time and alert when it moves outside its normal range. Every line may still tie, so this needs anomaly detection, not matching.

### Can webhooks replace settlement reports?

Not safely. Webhooks are useful early signals, but settlement reports are the authoritative record and should drive the final reconciliation.
