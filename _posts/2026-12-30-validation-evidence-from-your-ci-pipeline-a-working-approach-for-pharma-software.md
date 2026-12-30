---
layout: post
title: "Validation Evidence From Your CI Pipeline: A Working Approach for Pharma Software"
date: 2026-12-30 00:00:00 +0000
categories: ["Engineering", "Compliance"]
tags: ["ci-cd", "validation", "compliance", "testing", "pharma"]
description: "Generate pharma software validation evidence from CI: requirement IDs, risk tags, traceability reports, signed releases and where people must decide."
image: "https://cdn.sanity.io/images/563mnkns/production/cc47fe7f96b426a661d51f1ccd72b15b97f8fe6a-1600x900.jpg"
author: "TechCirkle Editorial Team"
---

Validation has a reputation for screenshots and binders. Much of what it asks for is information that a disciplined engineering team already has: what was required, what was tested, what changed and who approved it. This post describes how to have the pipeline collect it.

![Scientist entering data on a tablet in a laboratory](https://cdn.sanity.io/images/563mnkns/production/cc47fe7f96b426a661d51f1ccd72b15b97f8fe6a-1600x900.jpg)

The approach suits teams writing custom software for pharmaceutical and other regulated companies. It is engineering guidance, and your client's quality unit has the last word on what is acceptable.

## Principle: One Source, Many Views

Keep requirements, risk ratings and tests in the repository, in text. Generate documents from them. Never maintain a traceability table by hand, because it will be wrong by the second release.

## Step 1: Requirements as Files

One file per requirement keeps reviews readable.

```
# requirements/REQ-014.yaml
id: REQ-014
title: Reason required when changing a recorded result
risk: high
rationale: An unexplained change could hide a data integrity problem
status: approved
```

The risk field drives everything that follows. Set it with quality by asking what would happen if the function failed unnoticed.

## Step 2: Link Tests to Requirements

With pytest, a marker is enough:

```
import pytest

@pytest.mark.req("REQ-014")
def test_change_without_reason_is_rejected(client, result):
    r = client.patch(f"/results/{result.id}", json={"value": 7.2})
    assert r.status_code == 422
```

Register the marker and write the links out as the suite runs:

```
# conftest.py
import json, pathlib, pytest

links = []

def pytest_configure(config):
    config.addinivalue_line("markers", "req(id): linked requirement")

@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    report = outcome.get_result()
    if report.when == "call":
        for m in item.iter_markers("req"):
            links.append({"req": m.args[0], "test": item.nodeid,
                          "result": report.outcome})

def pytest_sessionfinish(session):
    pathlib.Path("trace.json").write_text(json.dumps(links, indent=2))
```

A test that fails in its setup phase never reaches the call phase, so it will be absent from the file. That is useful, because the next step treats a missing result as a failure.

## Step 3: Fail the Build on Gaps

```
import json, pathlib, sys, yaml

reqs = [yaml.safe_load(p.read_text())
        for p in pathlib.Path("requirements").glob("*.yaml")]
trace = json.loads(pathlib.Path("trace.json").read_text())

problems = []
for r in reqs:
    results = [t["result"] for t in trace if t["req"] == r["id"]]
    if r["risk"] == "high" and not results:
        problems.append(f"{r['id']}: high risk, no test result")
    if any(x != "passed" for x in results):
        problems.append(f"{r['id']}: test not passed")

print("\n".join(problems) or "traceability ok")
sys.exit(1 if problems else 0)
```

From the same data you can print a matrix for people to read. Low-risk requirements may be covered by exploratory testing. Record the session as a short note in the repository with the tester, the date, what was tried and what was found.

![Three researchers in lab coats discussing results on a tablet](https://cdn.sanity.io/images/563mnkns/production/e7445e7e7d4da3d6b19a7caf329923c1de749165-1600x1066.jpg)

## Step 4: Match Effort to Risk

FDA's guidance on computer software assurance supports risk-based testing, including unscripted testing where the consequences of failure are low. Note its scope. The current version, from February 2026, comes from the centres for devices and biologics and addresses medical device production and quality systems. Drug manufacturers follow other regulations, although the industry's GAMP 5 guide encourages similar thinking. Quote it as an influence and not as an exemption.

A workable policy looks like this:

- High risk: scripted automated tests, negative cases, an independent reviewer and evidence kept for each release.
- Medium risk: automated tests for main paths.
- Low risk: exploratory testing with a short note.

## Step 5: A Release Record

For each release, produce a bundle with the commit hash, dependency list, requirement versions, trace report, test logs, list of changes and approvals. Build the artefact once, store its digest and deploy exactly that artefact. Record the digest that is running in production, so that you can show that what you tested is what is in use.

Store the bundle where it cannot be altered for the retention period. CI systems delete old logs, so do not depend on them.

## What Automation Cannot Do

It cannot decide that a requirement is right. It cannot judge that a risk rating is honest. It cannot replace the user who tries the software on a real shift and says that the button is unreachable with gloves on.

AI-generated tests need the same caution. They are quick to produce and often check that the code does what the code does. Ask a person to confirm that each high-risk test would fail if the requirement were broken. Mutation testing helps here. So does deleting a line and seeing what happens.

Approval stays human too. In April 2026 FDA cited a drug manufacturer that had not reviewed the procedures and records its AI agents created. A generated validation report that nobody reads is the same mistake in a different folder.

## Adopting It on an Existing Project

Begin with the ten requirements that worry quality most. Write them as files, link the tests that already exist and look at the gaps. Teams are often surprised in both directions: some features are tested five times, and one critical rule isn't tested at all.

Show the first report to the quality unit before you polish it. Their questions will shape the format better than any template.

A broader discussion of scope, rules and costs is in the [TechCirkle guide to pharmaceutical software development](https://techcirkle.com/blog/custom-pharmaceutical-software-app-development), and our [custom software team](https://techcirkle.com/development/custom-software-development) works in this way.

## Frequently Asked Questions

### Can automated tests be used as validation evidence?
Yes, if they are linked to approved requirements, run in a controlled environment, reviewed by competent people and stored for the required period.

### What is a traceability matrix?
It is a view that connects requirements to tests and results. Generating it from the repository keeps it current.

### Is manual testing still needed?
Yes. Exploratory testing, usability checks and user acceptance find problems that scripted tests miss.

### Does FDA's CSA guidance apply to drug manufacturers?
It was written for medical device production and quality systems. Drug makers can use the risk-based thinking, but should rely on the rules that apply to them.

### Can AI write validation tests?
It can draft them. A person should confirm that each important test would really fail if the requirement were broken.
