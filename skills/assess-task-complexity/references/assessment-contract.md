# Assessment rubric and contract
Each dimension is 0/1/2, or null if unknown.
| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| requirements | One clear change | Multiple requirements | Complex business rules |
| design | Simple static component | Variants | Multiple components/states |
| responsive | No layout impact | Standard breakpoints | Different layout/behavior |
| interactions | Static | Some interactions | Async/state transitions |
| regression | Local | Shared components | Critical business flow |
| sources | One clear source | Multiple consistent sources | Ambiguous/conflicting sources |
Score bands (heuristic, not pstack policy): 0–2 executor checks; 3–5 planner designs; 6–8 dedicated designer; 9–12 dedicated designer plus independent review. Score informs routing but is not the workflow size. Unknowns contribute 0 to lower bound and 2 to upper bound; no final low-risk decision when consequential unknowns remain. Security, auth/session, payments, significant regression risk, multiple parallel executors needing a shared contract, or complex independent QA override low scores. Escalate unresolved risk.

JSON shape (synthetic):
```json
{"schema_version":1,"task_id":"NAV-1","revision":1,"phase":"initial","dimensions":{"requirements":1,"design":2,"responsive":2,"interactions":1,"regression":1,"sources":1},"evidence":{"requirements":["User story AC-1"],"design":["Figma node 1:2"],"responsive":["Desktop/mobile frames"],"interactions":["AC-2"],"regression":["Shared header"],"sources":["Two sources"]},"score_min":8,"score_max":8,"risk_flags":[],"unknowns":[],"source_collection_needed":true,"independent_verification_needed":true,"existing_suite":{"status":"absent","path":null},"dependencies":[],"scope":"Global navigation"}
```
Allowed phase: initial/post_collection/reassessment. Existing suite status: absent/valid/stale/unknown. Evidence must be actual locators or observations; record uncertainty explicitly. Keep prior revisions for audit.
