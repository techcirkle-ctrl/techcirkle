---
layout: post
title: "An OT Security Checklist for Industrial IoT and Edge AI Deployments"
date: 2026-12-08 00:00:00 +0000
categories: ["security", "iiot"]
tags: ["ot-security", "iiot", "iec-62443", "edge-ai", "checklist"]
description: "A practical OT security checklist for industrial IoT: network zones, device identity, read-only edge, patching, signed models and AI agent controls."
image: "https://cdn.sanity.io/images/563mnkns/production/d591fb88ee4552b086d54bc21f7fad613cd37340-1600x967.jpg"
author: "Ayushi Nigam"
---

![Robotic arm with a vision sensor inside a connected factory](https://cdn.sanity.io/images/563mnkns/production/d591fb88ee4552b086d54bc21f7fad613cd37340-1600x967.jpg)

Industrial equipment was designed to live on isolated networks. Industrial internet of things solutions deliberately connect it to software, cloud platforms and now AI agents. That is where the value comes from — and where the risk comes from. Ransomware has shut down production lines, and a compromised controller can cause physical damage, not just data loss.

This page is a working checklist for teams designing or reviewing an IIoT deployment. It is based on the controls TechCirkle applies when building these systems. Use it as a starting point, not a substitute for your own OT security team, who should be involved from the first architecture workshop.

## 1. Network architecture

- [ ] OT and IT networks are separated using a zone-and-conduit model (for example, IEC 62443).
- [ ] An industrial DMZ mediates all data exchange between OT and IT.
- [ ] Site-to-cloud connections are **outbound-only**; nothing on the internet can initiate a connection into the plant.
- [ ] Edge devices sit in a defined zone with documented conduits to controllers and to the DMZ.
- [ ] Remote vendor access is brokered, time-limited and logged — never via standing VPNs.

## 2. Device identity and access

- [ ] Every gateway, edge node and sensor has a unique identity.
- [ ] Identities use certificates, not shared passwords.
- [ ] Certificates rotate automatically and can be revoked centrally.
- [ ] Human access uses individual accounts with multi-factor authentication.
- [ ] Least privilege is applied to both people and services.

## 3. Read versus write

- [ ] Edge devices are **read-only toward controllers by default**.
- [ ] Any capability to write setpoints is a separate service with its own approval workflow.
- [ ] Writes are logged with who or what requested them and who approved them.
- [ ] Safety systems are never writable from the IIoT stack.

![Engineer using a tablet to control an automated robot arm](https://cdn.sanity.io/images/563mnkns/production/8a72767f74eab707e759ce0687bf5c33d53fa61e-1600x602.jpg)

## 4. Asset inventory and monitoring

- [ ] An accurate inventory of OT assets is maintained (your IIoT asset registry should provide most of this).
- [ ] OT network traffic is monitored for unusual protocols, destinations and volumes.
- [ ] Alerts from OT monitoring reach a team that understands industrial context.

## 5. Patching and lifecycle

- [ ] Edge devices and gateways have a defined patch cadence.
- [ ] Updates are tested in a staging environment before reaching production lines.
- [ ] Rollout is staged by line and site, with rollback.
- [ ] End-of-life hardware is tracked and replaced before support ends.

## 6. Data protection

- [ ] Data is encrypted in transit (TLS) and at rest.
- [ ] Sensitive process parameters and recipes are classified and access-controlled.
- [ ] Data retention policies exist for raw and processed data.

## 7. AI-specific controls

AI introduces controls that traditional OT checklists do not cover.

- [ ] Models deployed to the edge are **signed** and verified before loading.
- [ ] Model versions are recorded on every inference event for traceability.
- [ ] LLM assistants retrieve only from approved document collections.
- [ ] Sensitive process data is not sent to external model APIs without review, or models run in a private environment.
- [ ] Prompts, retrieved sources and responses are logged.
- [ ] AI agents use narrowly scoped tools rather than broad credentials.
- [ ] Any agent action that stops production or commits spend requires human approval.
- [ ] Agent actions are fully auditable and, where possible, reversible.

For the design patterns behind these agent controls, see TechCirkle's work on [agentic workflow development](https://techcirkle.com/agentic-workflow-development).

## Common gaps we find in reviews

When we review existing IIoT deployments, the same weaknesses appear repeatedly:

- Gateways installed by a vendor with default credentials that were never changed.
- A "temporary" inbound remote-access path from the pilot that is still open years later.
- Edge devices with write access to controllers because it was convenient during commissioning.
- No inventory of which models are running on which edge devices, or which version.
- Language-model assistants indexing shared drives that contain recipes and supplier contracts nobody intended to expose.

None of these is exotic. All of them are cheaper to prevent at design time than to discover during an incident.

## 8. Governance

- [ ] OT security signs off the architecture before build begins.
- [ ] Incident response plans cover IIoT components and AI agents.
- [ ] Responsibilities between IT, OT, operations and any external partner are documented.

## Context

This checklist is one part of a broader approach to industrial IoT covering architecture, edge versus cloud, AI maturity, costs and rollout. The full guide is here: [Industrial Internet of Things Solutions: A CTO's 2026 Guide](https://techcirkle.com/blog/industrial-internet-of-things-solutions).

## Frequently Asked Questions

### What standard should IIoT security follow?

IEC 62443 is the most widely used framework for industrial automation security, particularly its zone-and-conduit model.

### Why should IIoT connections be outbound-only?

So that nothing on the internet can initiate a connection into the plant network, which greatly reduces the attack surface.

### Should edge devices be able to write to PLCs?

Not by default. Writing setpoints should be a separate, tightly controlled capability with approvals and logging.

### What new security risks does AI add to IIoT?

Tampered models, data leakage through language-model prompts and over-permissioned agents that can take damaging actions.

### Who should own IIoT security?

The OT security team, working jointly with IT security and the project team from the first architecture workshop.
