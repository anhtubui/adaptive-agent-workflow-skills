---
name: select-workflow
description: Select an adaptive S/M/L/XL engineering workflow and activate only necessary agent roles from task complexity, source context, risk and test suite freshness.
---
# Select workflow
Read `references/routing-policy.md`. Coordinator owns routing; Advisor challenges consequential decisions. Verification is mandatory; dedicated agents are conditional.
1. Read task instructions and latest task assessment. If absent, invoke assess-task-complexity if available or perform its equivalent rubric. Never assume unavailable capabilities.
2. Select provisional workflow level, source collection strategy, and test design ownership. If sources are incomplete, request targeted collection and reassess before finalizing. Preserve user-imposed constraints.
3. Reuse a valid suite if scope and sources match; update affected tests if stale. Apply risk overrides and consult Advisor when uncertain. Require independent suite review for high-risk work; if unavailable, record blocked or explicitly authorized alternative, not fictitious approval.
4. Produce `.workflow/workflow-decision.json` using the routing contract. Include roles, dependencies, reasons, gates, artifacts, model profiles, and exclusions. Use distinct sessions for independent review; never claim independence when roles share one session.
5. Dispatch only authorized and available roles using host tools; otherwise provide handoff prompts. Do not implement code or silently skip verification. Reassess when scope, source revision, risk, or evidence changes.
