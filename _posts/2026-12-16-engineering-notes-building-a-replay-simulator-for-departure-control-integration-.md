---
layout: post
title: "Engineering Notes: Building a Replay Simulator for Departure Control Integration Testing"
date: 2026-12-16 00:00:00 +0000
categories: ["Engineering Notes", "Testing"]
tags: ["testing", "simulation", "integration-testing", "aviation", "event-driven"]
description: "Engineering notes on building a replay simulator to integration-test a departure control system against real airport message traffic and edge cases."
image: "https://cdn.sanity.io/images/563mnkns/production/9b42607eda31bd81556f7ba8fb44277643d94a6e-1600x900.jpg"
author: "TechCirkle Editorial Team"
---

![A traveller at a self check-in kiosk, one of the channels a DCS replay simulator must reproduce](https://cdn.sanity.io/images/563mnkns/production/9b42607eda31bd81556f7ba8fb44277643d94a6e-1600x900.jpg)

These notes cover one component of a departure control system (DCS) programme that teams consistently skip and later regret: the replay simulator. The short version is that without one, the first realistic test of your system is a full departure bank on a live morning.

## Context

A DCS handles check-in, seating, bags, weight and balance, boarding and flight close. It integrates with a long list of external systems:

- reservation systems sending PNL and ADL passenger lists
- government APIS and iAPI interfaces
- CUPPS and CUSS common-use platforms
- baggage handling via BSM and BPM messages
- the airport operational database (AODB)
- weight-and-balance and flight operations
- payment providers, loyalty and the airline app

Each has its own message timing quirks. Many have no usable test environment. Mocking them by hand produces tests that pass against the mocks and fail against reality.

## Goal

Replay a real day of station traffic, with original timing and ordering, against any build of the system, and assert on outcomes.

## Design

### 1. Capture

- Record every inbound and outbound message at the gateway boundary: raw payload, source, receive timestamp, sequence.
- Record channel actions (counter, kiosk, web, mobile, bag drop, gate scans) as the API calls they produced.
- Strip or tokenise personal data before it leaves production. Passport numbers and names do not belong in a test corpus. Generate consistent synthetic identities so relationships between passengers, bags and bookings survive.

### 2. Store

- One immutable bundle per station per operating day.
- Index by flight so a single flight can be replayed in isolation.
- Keep the raw form. Parsing is part of what you are testing.

### 3. Replay engine

- Feeds messages and API calls into the system under test in recorded order.
- Supports real-time, accelerated and step modes. Accelerated mode is the default in CI; real-time is for latency and load work.
- Injects faults on demand: drop a link for N minutes, delay a feed, reorder messages.

```text
replay --station XYZ --date 2026-07-14 --speed 20x \
       --fault "link-down@06:10 for 12m" \
       --assert flight-close,bag-reconciliation,loadsheet-inputs
```

(Illustrative CLI; flags are examples, not a real tool.)

### 4. Assertions

Compare the system under test against the recorded outcome or a known-good baseline build:

- boarded passenger counts per flight
- bags reconciled against boarded passengers
- inputs sent to weight and balance (passenger counts, bag weights)
- outbound messages produced (for example BSM and LDM) and their content
- flight close times relative to schedule

Diff, do not just pass or fail. A changed loadsheet input is something a human should look at.

![Passengers at airport check-in counters, the real traffic a replay simulator reproduces](https://cdn.sanity.io/images/563mnkns/production/7f03ff867630251536bb440ee59b3c864b4e3199-1600x1067.jpg)

## The ugly cases

Collect these deliberately. They are the reason the simulator exists:

- duplicate PNLs for the same flight
- ADLs arriving out of order
- bags tagged before the passenger is recorded as checked in
- a passenger offloaded after their bag is loaded
- gate and stand changes from the AODB mid-boarding
- a station losing connectivity mid-bank and reconciling later (fallback mode)

When production surfaces a new one, add the bundle to the corpus as a regression case.

## Where it plugs into the pipeline

- Every pull request runs a small, fast corpus of single-flight replays.
- Every release candidate runs full-day replays for representative stations, including at least one outstation with poor connectivity.
- Releases go out outside peak banks, behind per-station flags, with single-station rollback.

## Why event sourcing helps

If the DCS core stores each flight as an append-only event stream, comparing runs becomes comparing event sequences and projections. It also makes the fallback scenario testable, since reconciliation is a replay of local events into the central stream.

## Also useful for AI work

The same corpus is a clean, time-ordered dataset for training and backtesting advisory models such as no-show prediction or bag-weight forecasts. Models run beside the core, never inside it, and the simulator can confirm that flights close correctly with every model disabled.

## Effort

In a phased programme, building the simulator belongs in the first discovery phase, typically 6-10 weeks alongside station and message-flow mapping. It is cheap relative to the cost of an integration failure in production.

## References

- Full background, architecture and costs: [Airport DCS System: How Modern Departure Control Is Built](https://techcirkle.com/blog/airport-dcs-system)
- Help building event-driven test tooling: [custom software development](https://techcirkle.com/development/custom-software-development)

## Frequently Asked Questions

### What is a DCS replay simulator?

It is a tool that captures real station message traffic and channel actions, then replays them in order against a build of the departure control system to check outcomes before release.

### Why not just mock external systems?

Hand-written mocks reflect what you expect, not what partners actually send. Replaying captured traffic exposes duplicates, ordering problems and timing quirks that mocks miss.

### How is personal data handled in replay bundles?

It should be stripped or tokenised before leaving production, with consistent synthetic identities so links between passengers, bags and bookings remain intact.

### What should a replay assert on?

Boarded counts, bag reconciliation, inputs sent to weight and balance, outbound messages and flight close timing, ideally shown as a diff against a known-good baseline.

### When should the simulator be built?

In the first discovery phase of the programme, alongside mapping stations and message flows, so every later release can be tested against it.

### Can the simulator test fallback mode?

Yes. Inject a link outage during replay and verify that the station keeps operating locally and reconciles correctly when the connection returns.
