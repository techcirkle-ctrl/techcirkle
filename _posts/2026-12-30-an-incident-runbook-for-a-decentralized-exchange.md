---
layout: post
title: "An Incident Runbook for a Decentralized Exchange"
date: 2026-12-30 00:00:00 +0000
categories: ["Operations", "Security"]
tags: ["incident-response", "defi", "security", "runbook", "devops"]
description: "A working incident runbook for a DEX: severity levels, first-hour actions, pause authority, evidence, user messages and a rehearsal plan to copy."
image: "https://cdn.sanity.io/images/563mnkns/production/b632cbf5f18bc2db044abf490c66a0c84ea4cff6-1600x966.jpg"
author: "TechCirkle Editorial Team"
---

On a normal web service, an incident costs you availability. On a decentralized exchange, it can cost your users their deposits within minutes, and nothing can be rolled back. You won't write a good plan during the event. This post offers a runbook to copy and adapt.

![Laptop on a table showing a decentralized finance screen](https://cdn.sanity.io/images/563mnkns/production/b632cbf5f18bc2db044abf490c66a0c84ea4cff6-1600x966.jpg)

Remove what doesn't fit your protocol. In particular, if your contracts have no pause function, the containment section must describe what you *can* do.

## 1. Severity Levels

Define severity by consequence, so that nobody has to debate it.

- **SEV-1:** user funds are leaving, or could leave, in a way that breaks a protocol rule.
- **SEV-2:** the interface, domain or signing keys may be compromised, with no confirmed loss.
- **SEV-3:** wrong or stale data, failed transactions, degraded service.

When unsure between two levels, choose the higher one. Record that lowering it later is normal and carries no blame.

## 2. Detection

Alerts should be tied to protocol rules and not only to infrastructure.

```
alerts:
  - name: pool_balance_mismatch
    check: abs(onchain_balance - accounted_balance) > tolerance
    severity: SEV-1
  - name: large_outflow
    check: outflow_10m > 5% of pool_value
    severity: SEV-1
  - name: tiny_withdraw_burst
    check: count(withdraw < dust_limit, same_sender, 10m) > 10
    severity: SEV-2
  - name: admin_action_unscheduled
    check: privileged_call and not in change_calendar
    severity: SEV-1
  - name: site_digest_changed
    check: served_digest != released_digest
    severity: SEV-2
```

The thresholds are examples, so tune them with your own history. The third alert exists because of Bunni, where the attacker used 44 very small withdrawals. Remember that a determined attacker may do everything in one transaction. In that case monitoring tells you what happened, and only limits in the contracts reduce the damage.

## 3. Roles

- **Incident lead:** makes decisions and does not investigate.
- **Investigator:** reads transactions and contracts.
- **Signers:** enough people to reach the threshold, in at least two time zones.
- **Communicator:** the only person who posts publicly.
- **Scribe:** writes down times and decisions.

In a small team one person can hold two roles, but the lead shouldn't also be the investigator.

## 4. The First Hour

**Minutes 0 to 5.** Acknowledge the alert. Open the incident channel and a call. Name the lead. Confirm the signal from a second source.

**Minutes 5 to 15.** Decide on containment. Use this rule: if there is a credible chance that funds are at risk, contain first and understand later. Before you sign, simulate the containment transaction, because attackers sometimes hope for a rushed signature.

**Minutes 15 to 30.** Publish the first message. Check other pools, chains and forks that use the same code.

**Minutes 30 to 60.** Contact your auditors and outside responders. Notify integrators, since aggregators may still be sending trades to you. Save evidence.

![Software developer reviewing code on two monitors in an office](https://cdn.sanity.io/images/563mnkns/production/470a28c52990d783a50233443173f8407b83165f-1600x900.jpg)

## 5. Pause Authority

Write this down before launch, and publish it.

- Which functions can be paused. Withdrawals should stay open unless the withdrawal path itself is the problem.
- Who can pause, and how many signatures are needed.
- How long a pause can last before it ends or needs a public vote.
- Who can unpause. Require more signatures than for pausing.

Fast to stop and slow to restart is a good default.

## 6. First Public Message

Prepare it now:

```
We are investigating a problem affecting [pools].
[Deposits and swaps] are paused. [Withdrawals are open / closed].
Do not interact with links from anyone offering refunds.
Next update by [time, UTC].
```

Don't estimate losses. Don't promise repayment. Don't name a cause before you've confirmed it. Scammers will impersonate you within minutes, so the third line matters.

## 7. Evidence

Save transaction hashes, block numbers, contract state, alert history, access logs, deployed site files and the scribe's notes. Keep a copy away from the affected systems. Speak to counsel early about duties to notify authorities or users. Those duties depend on where you operate.

## 8. Recovery

Don't resume because the attack has stopped. Resume when the cause is understood, the fix has been reviewed by somebody outside the team, a test reproduces the original attack and fails against the new code, and caps are back at launch levels.

Then publish a report. Say what happened, when you knew, what you did, what was lost and what will change.

## 9. Rehearsal

Run a drill every quarter with a fork of the chain. Give one engineer the job of attacker and keep the scenario secret. Measure time to detect, time to decide and time to contain.

AI tools can help you prepare. An agent can propose attack scenarios against your current code, and it can summarise unusual transactions for the person on call. Don't give it signing rights or let it decide on a pause.

## 10. What a Runbook Can't Fix

It can't replace prevention. Deposit caps, tested invariants and independent audits decide how bad the worst day can be. The runbook decides how well you behave on it.

For the wider picture, including design choices, audits and budgets, see TechCirkle's guide to [DEX development services](https://techcirkle.com/blog/dex-development-services). If you would like help to build monitoring around an existing protocol, [get in touch](https://techcirkle.com/contact-us).

## Frequently Asked Questions

### What should a DEX do first during an exploit?
Confirm the signal, name an incident lead and contain the problem if funds are credibly at risk. Investigate the cause afterwards.

### Should a DEX pause withdrawals?
Normally no. Users should be able to leave, unless the withdrawal function is the part under attack.

### Who should control the pause function?
A group of signers in different places, with published rules, a time limit and a higher threshold for restarting.

### How often should incident drills run?
Every quarter is a reasonable rhythm, and before each major launch or upgrade.

### Can monitoring stop an attack?
Sometimes, if it happens over several transactions. Single-transaction attacks can only be limited by the contracts themselves.
