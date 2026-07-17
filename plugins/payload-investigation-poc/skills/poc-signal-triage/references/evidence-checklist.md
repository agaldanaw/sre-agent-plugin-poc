# Evidence Checklist (reference)

The minimum read-only evidence to collect before classifying a signal. Collect only what the agent's connected data sources already expose. Skip any item whose data is unavailable and note the gap.

## From the signal/alert context (no querying required)
- [ ] What is reported (operation, component, or symptom)
- [ ] When it started, and whether it is ongoing or resolved
- [ ] Correlation identifiers already present (request/operation/trace IDs, resource identifiers)
- [ ] Status codes, error messages, and severity carried by the alert

## From the agent's connected telemetry (query minimally)
- [ ] Failure-rate / error-rate trend across the affected window
- [ ] Latency or duration trend for the affected operation and its dependencies
- [ ] Volume/throughput change (spike or drop) around the start time
- [ ] For async work: queue depth, processing lag, job state transitions, retry counts
- [ ] Downstream dependency health (failures, timeouts, throttling) correlated to the symptom
- [ ] Any recent change/rollout timeline overlapping the symptom start

## Quality bar
- Prefer identifiers already in the context over broad scans.
- Check what data is available before querying; do not fabricate telemetry.
- Stop once you have enough to classify — this is triage, not a full investigation.
