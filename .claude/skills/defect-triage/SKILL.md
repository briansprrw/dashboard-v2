---
name: defect-triage
description: Classifies a defect P0 to P3 and records reproduction, expected versus actual, environment tier, evidence, scope and regression test. Use whenever a bug is found or reported, before hotfix-backport, before filing with defer-to-issue, and when deciding whether a defect blocks promotion.
---

# defect-triage

## Severity
- **P0:** active data exposure or loss, auth bypass, production-wide outage, migration corruption. Stop affected work, contain, escalate to the user now.
- **P1:** launch or promotion blocker, broken core workflow, inaccessible primary experience, credible security or reliability risk.
- **P2:** important, has a safe workaround, does not block the milestone's main outcome.
- **P3:** polish, low-impact inconsistency, deferred improvement.

## Record for each defect
Tier where seen (Dev, QA or Prod), steps to reproduce, expected, actual, environment (browser, Worker version, commit), evidence (safe), severity with a one-line rationale, suspected scope, and the regression test that would have caught it.

## Routing
- P0: contain first, hotfix path (`hotfix-backport`) with the user's approval, then record.
- P1 found on QA: blocks `promote-to-prod` for that feature. Fix on its feature branch.
- P1 found on Prod: `hotfix-backport`.
- P2 and P3: `defer-to-issue` unless inside the current packet.

## Rules
- Do not fix unrelated defects without triage and scope approval, unless P0 and active harm must be contained.
- Every fix needs a test that failed before and passes after.
- Severity is not downgraded to unblock a release.
