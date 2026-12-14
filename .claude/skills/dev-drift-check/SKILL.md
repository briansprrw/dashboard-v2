---
name: dev-drift-check
description: Reports how far Dev, QA and Prod have diverged, which features sit in which tier, and whether any tier holds changes that cannot flow forward cleanly. Use before promote-to-qa or promote-to-prod, at the start of a milestone, or when the user asks "what's in QA", "what's different between tiers", or "is dev getting out of control".
---

# dev-drift-check

Read-only. Never merges, rebases or pushes.

## Steps
1. Read `.claude/tiers.yaml` (via `env-tiers`). Run `git fetch` for the tier branches, by name.
2. For each pair (Prod vs QA, QA vs Dev): commits ahead and behind, files changed, migrations present in one and not the other (`git diff --stat`, `git log --oneline A..B`, diff of `migrations/`).
3. Map commits to features using the `features:` registry and branch names. List unmapped commits as "orphans."
4. Flag problems:
   - **Reverse flow:** Prod or QA has commits Dev lacks (a fix that was never backported). High priority.
   - **Schema ahead:** Dev has a migration that QA or Prod code cannot tolerate.
   - **Stale features:** on Dev more than the configured age and not progressing.
   - **Config drift:** a binding, secret name, or env var present in one tier's wrangler config and missing in another.
   - **Tier overlap:** two tiers sharing a D1, R2, KV or hostname.
   - **Equal tiers:** QA identical to Dev (or to Prod) for a long time means the tier may not be earning its keep.
5. Output: a feature-by-tier table, the list of problems with severity, and the single next action recommended. Keep to one screen where possible.

## Rules
- Report facts from git and configs. Mark anything inferred as inferred.
- Do not "fix" drift. Hand it to `hotfix-backport` or to the user.
