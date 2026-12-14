---
name: promote-to-qa
description: Selects which Dev features move to QA next and promotes only those. Use when the user says "promote to QA", "what's ready for QA", "ship X to QA", "cut a QA build", or wants to choose the next production candidate set. QA is a subset of Dev. Not for QA to Prod (use promote-to-prod).
---

# promote-to-qa

Moves a chosen subset of Dev into QA. Read `.claude/tiers.yaml` via `env-tiers` first.

## Procedure

1. **Inventory.** Run `dev-drift-check` logic: list features on Dev not on QA, with branch, size, schema impact, test status and age. Present as a table.
2. **Recommend a subset.** Prefer features that are: complete, tested, independent, not schema-breaking, and wanted in Prod next. Keep the QA set small. Say what you left out and why. The user decides the final set.
3. **Check dependencies.** If feature B needs feature A, A comes too or B stays. Check for shared files and migrations. A migration must be applied to QA in order, and must be additive (expand/contract) if Prod will run older code against the same shape later.
4. **Promote only the selection.**
   - Flag-based features: set the flag on for QA config only. No code merge needed.
   - Branch-based features: merge each selected feature branch into `qa` (`git merge --no-ff`). Never merge `dev` wholesale into `qa`.
   - Never cherry-pick commits out of a feature branch unless the user asks. It hides dependencies.
5. **Verify on the QA tree, not Dev.** Run the repo's full check suite (typecheck, lint, tests, build, e2e if present). Do not report green unless commands ran and exit codes were seen.
6. **Deploy QA** through `production-mutation-gate` if the deploy touches anything shared or hard to reverse. QA deploys that only touch the QA Worker and QA D1 are lower risk, but still show the exact target first and confirm.
7. **Record.** Update `features:` in `tiers.yaml` (`reached: qa`, date, merged commit). Write a promotion entry via `durable-handoff` listing the features in, the features held back, checks and results, and the QA URL.
8. **Say what to look at.** One line on what to try on QA before promoting. No waiting period.

## Rules
- QA receives fixes after promotion, but no new features. Late additions are fine, just re-run the checks on what changed.
- If something fails on QA, fix on its feature branch, merge to Dev, then re-promote. Do not patch QA directly unless it is a QA-only config problem.
- Push only to branches you are allowed to push to in this session. Never push `qa` or `main` without being told to.
