---
name: poc-signal-triage
description: "Read-only triage: classify a reported signal or alert into a category, decide the next investigation direction, and return a triage summary. Takes no actions. Multi-file skill used to test plugin packaging of contexts/ and references/ subfolders."
---

# Signal Triage (POC)

Classify a reported signal (an alert, incident, or symptom) into a category and point to the right next investigation. This is a **read-only** triage — analyze and route only. Do **not** acknowledge, mitigate, resolve, transfer, assign, post messages, create pull requests or work items, or change anything.

This is a **connector-agnostic** POC skill: it has no resource-specific values (no cluster names, no App Insights IDs, no `{{placeholders}}`) and no hardcoded connector-name tools. It relies on whatever telemetry connectors the agent already has, referenced by role. It is intentionally a **multi-file skill** (a `SKILL.md` plus `contexts/` and `references/` subfolders) so it can validate whether a plugin packages and installs nested skill files, not just a flat `SKILL.md`.

## Invocation contract
- Use `./contexts/triage-procedure.md` for the step-by-step triage procedure.
- Use `./references/signal-categories.md` for the category taxonomy and how to disambiguate categories.
- Use `./references/evidence-checklist.md` for the read-only evidence to collect before classifying.

## Goal
Given a reported signal, gather the minimum evidence needed to classify it, assign the most likely category, and recommend the next investigation direction — without taking any action.

## Output
- Signal summary (what is reported, when it started, affected operation/component if known)
- Assigned category and the evidence that supports it (with explicit uncertainty)
- Alternative categories considered and why they were ruled out or kept open
- Recommended next investigation direction (which evidence or data source to pursue next)

## Rules
- Report only observed data; do not fabricate or infer beyond the evidence.
- Reference telemetry by connector role (e.g., "the agent's connected metrics/logs source"), never by a hardcoded connector or resource name.
- State clearly when expected data is unavailable.
- Triage only — take no actions and make no changes.
