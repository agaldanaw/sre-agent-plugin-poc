---
name: poc-initial-investigation
description: "Generic first-pass incident investigation: extract alert evidence, query the agent's connected telemetry (Application Insights / Kusto) by connector, assess impact, and produce a triage summary. No service-specific resource names, no placeholders."
---

# Initial Investigation (Generic POC)

A **generic, placeholder-free** version of an initial-investigation skill. It is derived from the real `initial-investigation` skill but with every `{{...}}` token and service-specific name removed, to test whether a fully generic skill delivered by a plugin works across agents. It references telemetry **by connector role**, never by a hardcoded cluster / database / App Insights name.

## Goal
Complete a first-pass investigation for an incident: extract alert data, query the agent's connected telemetry, assess impact, and hand structured evidence back to the agent.

## Invocation
Read-only. Gather and summarize evidence only. Never acknowledge, mitigate, resolve, or mutate resources from this skill.

## Flow
1. **Alert data extraction (mandatory).** Parse the first alerting / AzureMonitor discussion entry and extract:
   - correlation IDs (e.g., `operation_Id`) from result rows
   - resultCodes, URLs, timestamps, durations
   - aggregated metrics: TotalCount, FailureCount, SuccessCount, AggregatedValue
   - target host / dependency name
   - the alert query, for reference
   Treat this as the seed evidence set; do not re-query telemetry to rediscover alert-provided data.
2. **Telemetry investigation using the agent's connected sources.**
   - Use the **connected Application Insights** (via the agent's App Insights tools) — do not assume a specific resource name; use the resource identified by the incident/alert context or the agent's configured App Insights connector.
   - If a **Kusto connector** is configured, use it to resolve entity identifiers. Discover tables/columns with the connector's table-list / schema tools before querying — do not assume table names.
   - Run independent queries in one batch using the extracted correlation IDs.
3. **Impact assessment.** Count entities that had at least one failure and zero successes for the same operation and time window.
4. Return structured findings.

## Output
- Incident symptoms and current impact
- Seed evidence (IDs + metrics)
- Telemetry findings: which sources / tables were checked and what was found in each
- Preliminary root-cause origin, or explicit uncertainty
- Clear next action and assignment rationale

## Rules
- Reference telemetry **by connector**, never by a hardcoded cluster, database, or App Insights name.
- Post only observed data. Do not fabricate or infer telemetry.
- State clearly when an expected field or source is unavailable.
