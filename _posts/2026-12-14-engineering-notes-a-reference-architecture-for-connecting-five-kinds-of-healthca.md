---
layout: post
title: "Engineering Notes: A Reference Architecture for Connecting Five Kinds of Healthcare Systems"
date: 2026-12-14 00:00:00 +0000
categories: ["architecture", "healthcare"]
tags: ["healthcare software", "interoperability", "fhir", "architecture", "hl7"]
description: "Engineering notes on an interoperability reference architecture for the five types of healthcare software: layers, ownership, identity and audit."
image: "https://cdn.sanity.io/images/563mnkns/production/3ae69e808a5c2c15557a9cfa40f24698565d23be-1600x1064.jpg"
author: "Ayushi Nigam"
---

![Doctor typing on a laptop with digital patient record files floating above the keyboard](https://cdn.sanity.io/images/563mnkns/production/3ae69e808a5c2c15557a9cfa40f24698565d23be-1600x1064.jpg)

These are working notes on a reference architecture we keep returning to when a healthcare client asks us to "connect everything". They are not a product spec. They describe layers, responsibilities and the decisions we have learned to make early. Adapt freely.

## Context: the five source systems

Almost every estate we see is built from the same five types of healthcare software:

| # | Type | Typical systems of record for |
|---|---|---|
| 1 | EHR / EMR | Problems, medications, allergies, notes, orders, results |
| 2 | Practice management / RCM | Appointments, coverage, charges, claims, payments |
| 3 | Telehealth / RPM | Virtual encounters, device readings |
| 4 | Clinical decision support / imaging | Alerts, risk scores, studies, reports |
| 5 | Patient engagement | Contact preferences, forms, messages, patient-reported outcomes |

The architecture below assumes these will be a mix of commercial products and custom components, and that none of them will be replaced soon.

## The layers

```
+-----------------------------------------------------------+
|  Channels: clinician UI, patient app/portal, ops dashboards|
+-----------------------------------------------------------+
|  AI layer: retrieval, model gateway, policies, review UI   |
+-----------------------------------------------------------+
|  Canonical data layer: FHIR store + terminology + MPI      |
+-----------------------------------------------------------+
|  Integration layer: interface engine / API gateway / queue |
+-----------------------------------------------------------+
|  Source systems: EHR | RCM | Tele/RPM | CDS/PACS | Engage  |
+-----------------------------------------------------------+
        Cross-cutting: identity, consent, audit, monitoring
```

### Integration layer

Responsible for moving data between source systems and the canonical store. In practice this means:

- HL7 v2 listeners for admissions, orders and results feeds, with per-site mapping profiles.
- FHIR REST clients for systems that expose APIs.
- DICOM routing for imaging, usually kept separate from clinical data paths because of file size.
- A durable queue between every inbound and outbound adapter, so a slow EHR does not stall the portal.

Design note: treat integration as a product with an owner, a backlog, monitoring and versioned mappings. When it is a line item inside other projects, it decays.

### Canonical data layer

A FHIR-shaped store that holds the organisation's working view of each patient, plus:

- **Terminology services** for SNOMED CT, LOINC and ICD mappings, so "the same word means the same thing".
- **Master patient index (MPI)** for identity. Every adapter resolves identity against it before creating anything.
- **Provenance** on every write: source system, timestamp, and the user or process responsible.

This store is not necessarily the legal record. The EHR usually remains that. The canonical layer is the integration and analytics view.

### Ownership map

The single most valuable artefact in the design is not a diagram. It is a table:

```yaml
ownership:
  Patient.demographics: ehr
  Patient.communicationPrefs: engagement
  Appointment: practice_mgmt
  Coverage: practice_mgmt
  MedicationRequest: ehr
  Observation.home_device: rpm
  Claim: rcm
  DiagnosticReport.imaging: pacs
conflict_policy:
  default: owner_wins
  on_conflict: raise_worklist_item
```

The integration layer enforces it. Non-owners can propose changes, which go to a worklist rather than silently overwriting. Most interoperability incidents we see trace back to this table not existing.

![Doctor using a tablet surrounded by floating medical data icons, charts and a world map](https://cdn.sanity.io/images/563mnkns/production/f54828c103f057f4a4829c7f5cd5a9efa5e01845-1600x1067.jpg)

### AI layer

Vendor products now ship their own AI: scribes, coders, triage, chatbots. Left alone, each sees a different slice of the patient and logs in its own format. The AI layer sits above the canonical store and provides:

- **Retrieval** that assembles task-specific context from FHIR resources, filtered by consent and role.
- **Model gateway** that routes tasks to approved models and records which version served each request.
- **Policy** shared across use cases: prompt templates, safety rules, escalation paths to humans.
- **Draft-and-approve** output. AI results are written back as preliminary resources with provenance, and a human approves them.
- **One audit trail** for every model output, its inputs and its approver.

Vendor AI features can still be used. They integrate with the gateway and audit log rather than bypassing them. This is the area where our [LLM integration](https://techcirkle.com/llm-integration) work is concentrated.

### Cross-cutting concerns

- **Consent** is evaluated at retrieval time, not only at collection time.
- **Audit** is append-only and queryable by patient, user, system and model.
- **Data residency** is a first-week decision, especially for UAE deployments where storage location can be restricted.
- **Regulatory boundary**: any decision-support component whose output a clinician relies on for diagnosis may be Software as a Medical Device. Keep those components isolated, versioned and change-controlled.

## Decisions to make in week one

1. Which system owns each data type (the table above).
2. The identity strategy and MPI matching rules.
3. Hosting region and residency constraints per market.
4. Which compliance baselines apply: HIPAA and BAAs in the US; UK GDPR, DSPT and DCB0129/DCB0160 in the UK; emirate-level standards such as ADHICS in Abu Dhabi.
5. The first AI use case, chosen where a human already reviews output.

## Things we deliberately do not do

- Replace the EHR as the legal record.
- Let any adapter create patients without an MPI lookup.
- Allow AI output to reach a patient or a claim without a recorded human approval.
- Hide integration costs inside feature budgets.

## Further reading

The business-side companion to these notes, covering what each category does, build-versus-buy guidance and cost ranges, is the full guide to the [5 different types of software used in healthcare industry](https://techcirkle.com/blog/types-of-healthcare-software). For help building adapters, canonical stores or review tools, see TechCirkle's [custom software development](https://techcirkle.com/development/custom-software-development) or [get in touch](https://techcirkle.com/contact-us).

## Frequently Asked Questions

### Is the canonical FHIR store a replacement for the EHR?

No. The EHR usually stays the legal clinical record. The canonical store is an integration and analytics view that other systems and the AI layer read from.

### Why put a queue between every adapter?

Source systems have different speeds and maintenance windows. A durable queue stops a slow or offline system from blocking everything else and makes retries safe.

### How should conflicting updates be handled?

Let the owning system win by default and send conflicting proposals from other systems to a human worklist rather than overwriting silently.

### Where does imaging data live in this design?

Images stay in the PACS and move over DICOM. The canonical layer holds references and reports, not the image files themselves.

### Can vendor AI features fit this architecture?

Yes, provided they route through the model gateway or at least write their outputs and inputs into the shared audit trail.

### What is the minimum viable version of this design?

An integration engine with a queue, an ownership table, an MPI lookup and an audit log. The AI layer can be added once those exist.
