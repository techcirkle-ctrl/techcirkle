---
layout: post
title: "Treat Driving Scenarios as a Test Suite: Notes on Validation"
date: 2026-12-13 00:00:00 +0000
categories: ["testing", "autonomy"]
tags: ["self driving ai", "testing", "simulation", "ci", "validation"]
description: "Validate self driving AI like software: scenario files, replay, simulation, hardware rigs, CI gates and the limits of each kind of evidence."
image: "https://cdn.sanity.io/images/563mnkns/production/ec75f0d33df09b9668197fef55a044fb316dd2c7-1600x1068.jpg"
author: "Shekhar Suman"
---

![A car driving in city traffic with radar and sensor overlays on surrounding objects](https://cdn.sanity.io/images/563mnkns/production/ec75f0d33df09b9668197fef55a044fb316dd2c7-1600x1068.jpg)

Software teams already know how to stop a fixed bug from returning: write a test. Autonomy programmes need the same reflex, applied to situations on a road or site. These notes describe how to organise it. File layouts and numbers are examples only.

## Why mileage alone cannot work

The distance needed to show statistically that a self driving AI system is safer than a person is far beyond what a normal programme can drive. Every software change would also reset part of that evidence. So validation has to be layered, and much of it has to run without a vehicle.

## The layers

| Layer | What it checks | What it misses |
| --- | --- | --- |
| Unit and integration tests | Components and interfaces | Emergent behaviour |
| Replay | New software against recorded sensors | How others react to new decisions |
| Scenario simulation | Many parameterised situations | Sensor and world realism |
| Hardware-in-the-loop | Real compute, timing, faults | Real physics and clutter |
| Closed course | Vehicle behaviour with targets | Variety |
| Supervised field operation | Reality | Rare events in useful numbers |

No row is sufficient. The value is in the overlap.

## A scenario as a file

```yaml
# scenarios/reversing_forklift_blind_door.yaml
id: forklift-blind-door
source: field-event
severity: critical
conditions:
  light: [day, dusk, night]
  floor: [dry, wet]
actors:
  - type: forklift
    motion: reversing
    speed_mps: {min: 0.5, max: 2.5, step: 0.5}
    reveal_distance_m: {min: 3, max: 8, step: 1}
expect:
  min_clearance_m: 1.0
  collision: false
```

One file expands into many runs. Keep it in version control next to the code, review changes to expectations carefully and never loosen a threshold just to turn a build green.

## Gates in continuous integration

```yaml
# .github/workflows/validate.yml - sketch
jobs:
  validate:
    runs-on: [self-hosted, sim]
    steps:
      - uses: actions/checkout@v4
      - run: make unit
      - run: make replay SET=critical
      - run: make simulate SUITE=scenarios/
      - run: make report
```

A practical arrangement is a fast critical set on every pull request, the full simulation suite nightly and hardware rigs before a release candidate. Any critical failure blocks the release. Aggregate pass rates are useful, but they must not hide a single dangerous regression.

![A self-driving electric shuttle bus on a city road bordered by trees](https://cdn.sanity.io/images/563mnkns/production/1d56c88bceebf7ff08a3fef771574620d04d52ce-1600x1067.jpg)

## Honest limits of replay and simulation

Replay is open loop: recorded pedestrians do not react to your new plan. If the new software would have braked later, the log cannot show what happened next. Flag those divergences and examine them in closed-loop simulation.

Simulators have their own simplifications. Generative tools can redraw a junction in rain or add a cyclist, which broadens coverage, but synthetic scenes should be checked against real data. Report simulated distance separately from road distance.

Some nondeterminism is normal. Seed what you can, run borderline scenarios repeatedly and treat flakiness as a finding, not noise to retry away.

## Traceability

Safety-related work expects a line from requirement to test to result. Tag scenarios with the requirement or hazard they cover, and store the software, model and dataset versions with every report. That archive feeds the safety case: the structured argument that the system is acceptably safe for its stated operating domain.

ISO 26262 (faults), ISO 21448 (shortfalls without faults) and UL 4600 (safety cases) are common reference points. Industrial machines have other standards. Ask a qualified adviser which apply.

## Field operation

Supervised driving needs a trained safety driver and a clear stop procedure. Log every takeover with a reason. Then close the loop: event, clip, scenario file, fix, release. Track how long that cycle takes, since it is a good measure of programme health.

## Coverage against the operating domain

A test count says little by itself. Lay your operating domain out as a grid of conditions (light, weather, floor or road surface, actor types, speed bands) and mark which cells have scenarios and which have recorded data. Empty cells are either work to schedule or conditions to exclude from the domain until there is evidence. Publish that grid with each validation report, so reviewers can see what was not tested as clearly as what passed.

## Starting small

You can begin with no autonomy at all: record sensor data, write ten scenario files from situations site staff already worry about and build the report page. As a rough planning figure, data and tooling work often runs 3 to 6 months at low to mid six figures, depending heavily on scope.

Background on the whole stack is in the original guide to [self driving AI](https://techcirkle.com/blog/self-driving-ai). TechCirkle builds simulation orchestration and review tooling as part of [custom software development](https://techcirkle.com/development/custom-software-development). Reach us through the [contact page](https://techcirkle.com/contact-us).

## Frequently Asked Questions

### What is scenario-based testing?

Running the system against defined situations with stated expected outcomes, often varied across many parameters.

### How is replay different from simulation?

Replay feeds recorded data to new software. Simulation creates a world that can respond to the software's actions.

### What is hardware-in-the-loop?

Running the real onboard computer against simulated sensors to check timing and fault handling.

### Where do new scenarios come from?

Incidents, near misses, takeovers, hazard analysis and the experience of people on site.

### Can simulation replace field testing?

No. It complements it, and its realism has to be checked.

### Who decides pass thresholds?

They should be agreed with a safety lead before results are seen, and changes should be reviewed.
