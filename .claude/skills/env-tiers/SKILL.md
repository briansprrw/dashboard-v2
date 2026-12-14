---
name: env-tiers
description: Defines and looks up the Dev / QA / Prod tier map for a repo (branch, hostname, Cloudflare Worker or Pages project, D1/R2/KV bindings, data source, feature set). Use when any task involves deploying, promoting, testing against an environment, or asking "which tier is this", and before invoking promote-to-qa, promote-to-prod, dev-drift-check or hotfix-backport. Also use to create or repair a repo's tier map.
---

# env-tiers

Single source of truth for the three-tier model. Every other pipeline skill reads this one.

## The model

| Tier | Contains | Stability | Data |
| --- | --- | --- | --- |
| **Dev** | Everything: all features, including ones far from ready | Lowest. Breakage is normal | Synthetic or fixtures only |
| **QA** | Only the subset of Dev scheduled to ship to Prod next | Medium. Frozen except for fixes | Prod-shaped, never prod data |
| **Prod** | Smallest set, most vetted | Highest. Fewest iterative changes | Real |

Invariants:
1. Prod is a subset of QA, and QA is a subset of Dev, by feature. Never the reverse.
2. Code flows only Dev -> QA -> Prod. Fixes that start in Prod go through `hotfix-backport`.
3. Each tier has its **own** database, bucket, KV and secrets. A tier never holds another tier's binding.
4. Tiers differ by **config and feature set, not by divergent file trees**. (A past QA tier that differed from preview by one exclusion was removed as pointless. If QA and Dev would be identical, say so and do not create a tier.)

## Prefer what Cloudflare and GitHub already do
Before inventing anything, map each tier onto native features, and confirm details against current Cloudflare docs the first time:
- **Pages:** production branch deploys to production. Every other branch gets a preview deployment and a stable branch alias URL. A `qa` or `dev` branch therefore already is a tier. Point a custom domain at the branch alias if a friendly URL is wanted. Per-environment variables cover config differences. Preview branch include rules limit builds.
- **Workers with Git builds:** the production branch deploys. Non-production branches build and upload a version with a preview URL. Versions and rollback are built in.
- **Separate Worker, D1, R2 or KV per tier** only when data must be isolated (apps with real data, auth or money). Static or read-only sites usually do not need it. This is why `ceremony: light` repos can use branch previews alone.
- **GitHub:** protected branches or rulesets, required checks, Environments with required reviewers for any manual deploy workflow, PRs as the promotion record.
Custom scripts and workflows are a last resort and are recorded in `tiers.yaml` with the reason.

## The tier map file

Each repo keeps `.claude/tiers.yaml` (committed, no secrets). Template: `references/tiers.template.yaml`. Add a `boundary:` block listing the only Cloudflare and GitHub resources this repo may touch (used by `cf-resource-boundary`).

Each repo also sets `ceremony: light | full`. Light is for simple sites with one deployer: two tiers are fine, promotion is checks plus a yes, and no manifests. Full is for apps with data, auth or money. Default to light and ask before adding tiers or steps. Add a `git:` block (`visibility`, `history: messy|clean`, `promotion: pr|merge`, `auto_push: true`). Set `deploy_trigger: cloudflare-git` by default. Fields per tier: `branch`, `url`, `deploy` (Worker/Pages name + config file), `bindings` (D1/R2/KV names, never IDs of another tier), `data`, `gate` (access control such as a review password or Access app), `deploy_trigger` (auto on push, manual workflow, or manual command), `features` (list of feature ids present).

## How to use

1. Read `.claude/tiers.yaml`. If missing, build it from the repo (wrangler configs, `.github/workflows`, DEPLOYMENT.md, CLAUDE.md), mark anything unverified `TODO: verify`, and show it to the user before saving.
2. When a task names an environment, restate the resolved tier: branch, URL, bindings. Wrong-tier mistakes are the main failure this prevents.
3. Check each tier's bindings do not overlap another tier's. Report any overlap as a defect.
4. Never run a deploy from this skill. Deploys go through `production-mutation-gate`.

## Feature registry

`features:` in the map lists each feature id with the tier it has reached (`dev`, `qa`, `prod`), its branch or flag name, and whether it touches schema. `promote-to-qa` and `promote-to-prod` update it. A feature touching schema must use a flag or an expand/contract migration so tiers can hold different feature sets on one database shape.
