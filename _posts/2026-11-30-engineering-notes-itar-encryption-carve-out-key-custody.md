---
layout: post
title: "Engineering Notes: The ITAR Encryption Carve-Out, Key Custody and Audit Logs"
date: 2026-11-30 00:00:00 +0000
categories: ["Engineering Notes", "Security"]
tags: ["itar", "encryption", "key-management", "logging", "cloud"]
description: "Working notes on 22 CFR 120.54 for cloud engineers: what the ITAR encryption carve-out covers, key custody patterns, and the logs that prove it."
image: "https://cdn.sanity.io/images/563mnkns/production/367af98b7686435f3aff27d96b1472278e854bbc-1600x1068.jpg"
author: "TechCirkle"
---

These are working notes on one narrow slice of ITAR cloud engineering: encryption, key custody and the logging that backs them up. They assume you already know roughly what ITAR is.

Status: engineering guidance, not legal advice. Anything involving classification, licensing or disclosure goes to your export compliance officer and counsel.

![An engineer with a clipboard auditing a server rack in a data center](https://cdn.sanity.io/images/563mnkns/production/367af98b7686435f3aff27d96b1472278e854bbc-1600x1068.jpg)

## 1. Context

- ITAR: 22 CFR Parts 120 to 130, administered by the State Department's Directorate of Defense Trade Controls (DDTC).
- Scope relevant here: technical data related to items on the United States Munitions List.
- Export includes release of technical data to a foreign person, including inside the US (deemed export).
- There is no ITAR certified cloud. Government regions cover the provider's half only.

## 2. The rule: 22 CFR 120.54

Added by the State Department in 2020. It says that sending, taking or storing unclassified technical data is **not an export** when the data is secured with end-to-end encryption that meets specific conditions.

Conditions, in summary:

| # | Condition |
|---|---|
| 1 | Encrypted before it leaves the originator, and stays encrypted until the intended recipient decrypts it |
| 2 | Cryptography uses FIPS 140 validated modules, or an equivalent at least as strong as AES-128 |
| 3 | Means of decryption (keys and other access information) not given to any third party |
| 4 | Not intentionally sent to or stored in certain proscribed countries |

Applies to unclassified technical data only.

## 3. What it does not cover

Two points that get missed.

**Provider-managed encryption at rest does not satisfy it on its own.** The provider's systems can decrypt the data, which conflicts with condition 3. The carve-out covers data the cloud cannot read.

**Plaintext processing ends it.** The moment a service needs plaintext to do its job, the data is no longer end-to-end encrypted within that service. That includes:

- indexing
- searching
- rendering
- running inference

At that point you are back to relying on the service being operated in the US by US persons.

Also worth writing down: encryption does nothing to stop an authorised user from releasing data to a foreign person. It is not a substitute for identity controls.

## 4. Pattern: two mechanisms, used deliberately

```text
storage / backup / file transfer / archival
    -> client-side encryption
    -> keys in own HSM or external key manager
    -> carve-out gives real flexibility

compute (plaintext unavoidable)
    -> keep workload in the enclave
    -> rely on regional + personnel controls
```

Do not try to stretch the first mechanism over the second category.

## 5. Key custody checklist

- [ ] Key administration limited to a small group of vetted US persons
- [ ] Separation of duties: key managers are not data managers
- [ ] Every key use logged
- [ ] Alert on any key request from outside the enclave
- [ ] Rotation on a schedule
- [ ] Revocation procedure rehearsed, not just documented

On the last item: the ability to cut off access quickly is the best response to a suspected spill. If revocation has never been exercised, assume it does not work.

## 6. Note on AI workloads

The carve-out does not help with LLMs. A model has to read the prompt, so prompts are plaintext by definition. Consequences:

- Inference on controlled data runs inside the enclave (models hosted within government cloud regions, or self-hosted open-weight models on enclave GPUs).
- Embeddings, fine-tuned weights, checkpoints and prompt logs are treated as controlled.
- Retrieval enforces the same document-level permissions as the source system.

More on how this is built in practice: [LLM integration in the US](https://techcirkle.com/llm-integration-usa).

![A computer scientist checking data center security on a laptop](https://cdn.sanity.io/images/563mnkns/production/e858125987d163c2bcffa2fe141ccb44208c40ca-1600x900.jpg)

## 7. Logging and evidence

ITAR requires registrants to keep records, generally for five years. In an investigation, the quality of evidence largely determines the outcome. Being compliant and being able to prove it on a given date are separate properties.

Log, immutably and centrally, inside the enclave:

- identity events
- data access
- key usage
- configuration changes
- network egress

Alert on export-relevant events:

- access from outside the US
- access by an identity without the US-person attribute
- bulk downloads
- new external sharing links
- resources created outside approved regions

Plus:

- continuous configuration monitoring (drift detected in minutes, not at the next audit)
- periodic automated attestation mapping each control to live evidence

## 8. Spill procedure, engineering side

Prepare in advance. It should cover:

1. How to isolate the affected system
2. How to revoke keys and sessions
3. How to determine which data was exposed, and to whom
4. Who makes the call on next steps

Target: a precise, evidence-backed account to compliance and counsel within hours.

ITAR has a voluntary disclosure process for reporting suspected violations to DDTC. The regulations state that voluntary disclosure may be treated as a mitigating factor. Whether and when to disclose is a legal decision, not an engineering one.

## References

- Full guide these notes are drawn from: [Best Practices for ITAR Compliance in Cloud Environments](https://techcirkle.com/blog/itar-compliance-in-cloud-environments)
- Help designing client-side encryption and enclave tooling: [TechCirkle custom software development](https://techcirkle.com/custom-software-development-usa)

## Frequently Asked Questions

### What is the ITAR encryption carve-out?

It is the provision at 22 CFR 120.54 stating that sending, taking or storing unclassified technical data is not an export when it is protected by end-to-end encryption meeting specific conditions.

### Does default cloud encryption at rest qualify?

Not on its own. The provider's systems can decrypt provider-managed data, and the rule requires that the means of decryption are not given to any third party.

### Which cryptography does the rule expect?

FIPS 140 validated modules, or an equivalent at least as strong as AES-128.

### Can ITAR data be stored in a commercial region under this rule?

In limited circumstances, for storage and transfer, when the conditions are met and keys are never shared. Workloads that need plaintext should run in an environment operated in the US by US persons.

### How long should logs and records be kept?

ITAR requires registrants to keep records, generally for five years.
