---
name: hotfix-backport
description: Handles an urgent fix that must go to Production first, then carries it back to QA and Dev so tiers do not diverge. Use when something is broken in Prod, when a fix was made directly on QA or main, or when dev-drift-check reports reverse flow.
---

# hotfix-backport

The only sanctioned path where code flows against Dev -> QA -> Prod.

## Steps
1. **Triage.** Use `defect-triage` to assign severity. Only P0 and P1 (or an explicit user call) justify a hotfix. Everything else goes through the normal tiers.
2. **Reproduce** on the lowest tier that shows it, or from Prod read-only evidence. Write a failing test first where the repo allows it.
3. **Branch from Prod** (`main`), not Dev: `hotfix/<short-name>`. Make the smallest possible change. No cleanup, no refactor.
4. **Verify**: new test fails before and passes after, nearest regression suite, full checks.
5. **Deploy to Prod** by merging the hotfix to the production branch, through `production-mutation-gate`, with a rollback (as in `promote-to-prod` step 2). Commit, push and tag as in `git-ops`. Smoke test afterward.
6. **Backport immediately**, in this order: merge the hotfix into `qa`, then into `dev`. Resolve conflicts on the lower tier, because the feature sets there are larger. Re-run checks on each.
7. **Record** via `durable-handoff` and, if the root cause is a process gap, file an issue with `defer-to-issue`.

## Rules
- A hotfix is not finished until it exists on all three tiers. Verify with `dev-drift-check`.
- Never force-push. Never rewrite history on shared tier branches.
- If the fix needs a migration, treat it as a normal high-risk promotion and stop for the user.
