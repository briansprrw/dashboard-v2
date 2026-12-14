---
name: promote-to-prod
description: Promotes the QA feature set to Production with a defect check, a rollback note and, where relevant, a live-contract check. Use when the user says "release", "ship to prod", "promote QA to main", "go live", or "cut a release". Prod must stay the smallest, most stable tier. Always runs production-mutation-gate before any production change.
---

# promote-to-prod

Prod is the tier with the fewest changes. Ship when the checks pass and you can say how to undo it. Time spent on QA is the owner's call, never a rule.

## Preconditions (all must hold; report each as PASS / FAIL / NOT CHECKED)
1. Every feature in the release is on QA (`reached: qa`) and someone, or an automated check, has looked at it there. A few minutes is enough.
2. No open P0 or P1 defects against those features (check GitHub issues in the right repo; use `defect-triage` severities).
3. QA checks pass on the exact commit being promoted: typecheck, lint, tests, build, e2e. Run them; do not rely on an earlier result.
4. Migrations in the release are additive, were applied to QA first, and have a restore note. Destructive migrations need an export and explicit human approval.
5. **Live-shape verification** if the repo consumes or publishes a cross-repo contract (for example a site and the data feed it consumes): run `contract-verify` and say explicitly whether the live shape was confirmed, not just documented.
6. Docs updated in the same change (README, API docs, contract doc, HANDOFF).
7. Release set is small. If it is large, propose splitting into several releases.

## Procedure
1. Read `tiers.yaml`. On `full` repos build a release manifest (on `light`, one line is enough): features, commits, migrations, config or secret changes needed, expected user-visible change.
2. State the **rollback**: Cloudflare's redeploy of the previous deployment or version (dashboard or `wrangler rollback`), then a revert commit so Git matches production, plus whether any data change is reversible. One line for light repos, a short written plan for full ones. Always have one.
3. Show the preconditions (and the manifest, on `full`). Stop for the user's go-ahead.
4. Invoke `production-mutation-gate`. The action is normally "merge `qa` into `<production branch>`," because Cloudflare's Git integration builds and deploys from that. Do not run `wrangler deploy` for a repo that has Git builds. Use the repo's GitHub Environment approval if it has one.
5. Promote: fast-forward or merge `qa` into `main` (no manual conflict resolution; if there is a conflict, the tiers drifted. Stop and run `dev-drift-check`). Respect repo rules about pushing to `main` and about workflows with required reviewers.
6. Post-deploy: run smoke checks against the Prod URL (status codes, one real read path, no console errors), compare to QA behaviour, and keep an eye on it for a few minutes.
7. **Commit and push everything**, confirm the remote holds the exact deployed commit, and tag it (`prod-YYYYMMDD-HHMM`). Then record via `durable-handoff`: release manifest, checks, deploy time, rollback plan, smoke results. Update `features:` (`reached: prod`).
8. Backport check: anything fixed only on QA or Prod must also exist on Dev (`hotfix-backport`).

## Rules
- Scale the ceremony to the repo's `ceremony` level in `tiers.yaml`: `light` needs checks, a one-line rollback and a yes. `full` adds the manifest and written rollback plan. A tiny change on a light repo should take one message.
- Never combine a release with unrelated cleanup.
- If any precondition is FAIL or NOT CHECKED, stop and report. Do not proceed on assumption.
