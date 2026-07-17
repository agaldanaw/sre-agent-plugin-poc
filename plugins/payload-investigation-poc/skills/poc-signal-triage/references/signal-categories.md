# Signal Categories (reference)

A generic, service-agnostic taxonomy for triaging a reported signal. Use it to assign one primary category and, when ambiguous, one secondary category.

| Category | What it looks like | Typical first evidence |
|---|---|---|
| **Quality-of-service** | Latency, availability, error-rate, or throughput degradation on a live request path | Request/dependency latency and failure-rate trends over the affected window |
| **Background-processing** | Async / queue / job / scheduled work that is stuck, delayed, backing up, or failing | Queue depth, job state transitions, processing lag, retry counts |
| **Functional** | Wrong or unexpected result while the system is otherwise healthy (correctness/logic) | Specific failing operation, input/output mismatch, exception detail |
| **Dependency** | Failure originating in a downstream/external dependency rather than the service itself | Dependency call failures, timeouts, or throttling correlated to the symptom |
| **Deployment-correlated** | Symptom starts at, or shortly after, a recent change/rollout | Change/rollout timeline vs. the symptom start time |
| **Unclassified** | Evidence is insufficient to choose a category | Note what data was missing and what to collect next |

## Disambiguation rules
- Prefer the category whose **first evidence** most directly matches what you observed.
- If the symptom start aligns with a recent change, consider **Deployment-correlated** as a cross-cutting overlay on top of the functional category (record both).
- **Dependency** vs. **Quality-of-service**: if the failure originates downstream, classify as Dependency even when the surface symptom is latency/errors.
- When two categories remain equally supported, keep both and say why — do not force a single choice.
