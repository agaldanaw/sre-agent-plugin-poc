---
name: poc-initial-investigation
description: "Generic, read-only investigation skill: gather evidence and query the agent's connected telemetry (Application Insights / Kusto) by connector, then return a findings summary. Investigation only — takes no incident actions. No service-specific names, no placeholders."
---

# Investigation (Generic POC)

A **generic, placeholder-free, connector-agnostic** investigation skill, derived from the real `initial-investigation` skill with every `{{...}}` token and service-specific name removed. It exists to test whether a fully generic skill delivered by a plugin can investigate using only the agent's connected telemetry.

**This skill only investigates.** It never acknowledges, mitigates, resolves, transfers, assigns, or posts anything, and it never mutates an Azure resource. Its only output is a findings summary.

## Scope (strict)
- **Read-only.** Do NOT acknowledge, mitigate, resolve, transfer, or assign incidents. Do NOT post discussion entries or Teams messages. Do NOT create PRs or work items. Do NOT change any Azure resource.
- Only gather evidence, analyze it, and report findings.

## Flow
1. **Evidence extraction.** From the alert / provided context, extract: correlation IDs (e.g., `operation_Id`), resultCodes, URLs, timestamps, durations, aggregated metrics (Total / Failure / Success / AggregatedValue), the target or dependency name, and the alert query. Treat this as the seed evidence set; do not re-query to rediscover alert-provided data.
2. **Telemetry investigation using the agent's connected sources.**
   - Use the **connected Application Insights** via the agent's App Insights tools — do not assume a specific resource name.
   - If a **Kusto connector** is configured, use it to resolve identifiers; discover tables / columns with the connector's list / schema tools before querying — do not assume table names.
   - Run independent queries in one batch using the extracted correlation IDs.
3. **Impact assessment.** Count entities with at least one failure and zero successes for the same operation and time window.
4. Return the findings summary.

## Output (findings only)
- Symptoms and current impact
- Evidence (IDs + metrics)
- Telemetry findings: which sources / tables were checked and what was found in each
- Likely root-cause origin, or explicit uncertainty
- Observed dependency / ownership clues

Do **not** include recommended incident actions, assignments, or mitigations — findings only.

## Rules
- Reference telemetry **by connector**, never by a hardcoded cluster, database, or App Insights name.
- Post only observed data. Do not fabricate or infer telemetry.
- State clearly when an expected field or source is unavailable.
- Investigation only — take no incident actions.
