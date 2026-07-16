---
name: poc-initial-investigation
description: "Read-only investigation: gather evidence from the available telemetry and data sources, analyze it, and return a findings summary. Takes no actions."
---

# Investigation

Investigate a reported problem and return a clear findings summary. This is a read-only investigation — gather and analyze evidence only. Do not acknowledge, mitigate, resolve, transfer, assign, post messages, create pull requests or work items, or change anything.

## Steps
1. Establish the problem. Identify what is failing, when it started, the affected operation or component, and any correlation identifiers, status codes, timestamps, and error messages available in the context.
2. Gather evidence. Use the available telemetry and data sources to trace the failure: find the failing operations, their dependencies, related errors, and the affected time window. Check what data is available before querying, and prefer identifiers already present in the context.
3. Assess impact. Determine how many entities or requests are affected and whether the failure is isolated or widespread, using observed data only.
4. Determine the likely origin. Identify where the failure begins and the most probable cause, or state clearly what remains uncertain.

## Findings
Return:
- What is failing and the current impact
- Evidence gathered, with specific identifiers and values where available
- Where the failure originates, or explicit uncertainty
- Any dependency or ownership clues observed

## Rules
- Report only observed data; do not fabricate or infer.
- State clearly when expected data is unavailable.
- Investigation only — take no actions.
