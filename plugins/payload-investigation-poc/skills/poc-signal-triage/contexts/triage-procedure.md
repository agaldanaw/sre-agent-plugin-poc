# Signal Triage Procedure (context)

A read-only procedure for classifying a reported signal. Gather and analyze only — take no actions.

## Steps

1. **Establish the signal.** Identify what is reported, when it started, the affected operation or component, and any correlation identifiers, status codes, timestamps, and error messages already present in the context. Prefer identifiers the alert already carries.
2. **Collect minimum evidence.** Work through `./references/evidence-checklist.md`. Query only the agent's connected data sources, and only enough to classify — this is triage, not a full investigation.
3. **Classify.** Match the evidence against the taxonomy in `./references/signal-categories.md`. Pick the single most likely category; keep a second category open only when the evidence is genuinely ambiguous.
4. **Route.** Recommend the next investigation direction implied by the category (which data source or evidence to pursue next). Do not perform that investigation here.
5. **Summarize.** Return the triage summary defined in `SKILL.md` → Output, including explicit uncertainty.

## Guardrails
- Read-only: no acknowledge / mitigate / resolve / assign / post / create.
- No fabricated telemetry; state clearly when expected data is unavailable.
- Connector-agnostic: reference telemetry by role, never by a hardcoded connector or resource name.
