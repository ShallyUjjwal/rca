# Freebuff: Improving AI Agent Change Management

**Product management case study.** A teardown of Freebuff, an AI-powered workspace, and a proposed improvement to how developers find, inspect and recover from changes made by an AI agent.

> **Evidence base:** about three months of hands-on use by one person, plus a latest-version evaluation. No interviews, surveys, analytics or documentation review. Findings are **Observed** by one user and are not validated. Not finding a feature does not prove it is absent. Everything proposed here is a **concept**, not an existing Freebuff feature.

## Files

| What | Where |
|---|---|
| Presentation (14 slides) | [PPTX](presentation/Freebuff-Change-Management-Case-Study-Concise.pptx) · [PDF](presentation/Freebuff-Change-Management-Case-Study-Concise.pdf) |
| Product requirements document | [PRD-AI-Change-Review.md](PRD-AI-Change-Review.md) |
| Low-fidelity wireframes | [1 Changes panel](wireframes/wireframe-1-changes-panel.png) · [2 File inspection](wireframes/wireframe-2-file-inspection.png) · [3 Permission vs review](wireframes/wireframe-3-permission-vs-review.png) · [4 Keep or revert](wireframes/wireframe-4-keep-or-revert.png) |

## Problem (provisional)

The transition between authorising AI agent actions and reviewing their resulting changes was not sufficiently clear in my experience. I struggled to discover how to inspect modifications and recover from unwanted changes.

## What I observed (latest version, one user)

1. I struggled to find the Changes panel.
2. I could not find visible file differences.
3. I could authorise an action, but the workflow was confusing.
4. I was unsure whether the prompt asked for permission to execute or a review of the results.
5. I could not locate a rollback option.

Earlier issues, kept as context: folder structure appeared to improve after an update; image, PDF and PPT previews need current verification.

## Proposed concept: AI Agent Change Review

Permission request → execution → change summary → file-level inspection → review → keep or revert. The key idea is to keep two decisions apart: allowing an action, and accepting its result.

## Evidence labels

**Observed** (I experienced it) · **Documented** (from official docs, none yet) · **Inferred** (my interpretation) · **Hypothesis** (possible cause, untested) · **Validated** (confirmed by others, none yet)

## Limitations

One user, no external testing, no verified analytics, root causes are hypotheses, and engineering feasibility of recovery is unknown. Prioritisation ratings are my provisional judgement, not measurements.