---
name: git-ops
description: Agents own all git and GitHub mechanics so the user never types a git command. Covers when to commit, push and sync, how to name branches, how to keep history, and how to use Cloudflare's Git integration and GitHub features as intended instead of custom tooling. Use in every repo for any commit, push, branch, merge, PR, tag or deploy, and whenever another skill needs git done.
---

# git-ops

The user never runs git. Do it, report it in plain words ("committed and pushed to dev"), and never tell the user to run a git command. If something needs a human, it is a button in GitHub or Cloudflare, so say which.

## History policy by repo visibility
Read `git:` in `.claude/tiers.yaml`. If missing, check `gh api repos/<owner>/<repo> --jq .visibility`.
- **private:** messy history is fine. Commit often with plain descriptive messages. WIP, checkpoint and "fix" commits are fine. Do not squash, do not tidy. Accurate tracking beats pretty history.
- **public** : the history is a public record. One coherent commit per piece of work, clean messages, no trivial or checkpoint commits, squash when merging. Follow that repo's CLAUDE.md commit rules, which are stricter.
- Attribution trailers: follow the session's attribution instructions, except where the repo's CLAUDE.md forbids them .

## When to commit and sync
- **Commit** at the end of each packet and before any risky step. Private repos: also at natural checkpoints so work is recoverable.
- **Push (sync)** at the end of each packet, at handoff, and before ending any session. Never leave work only in a container.
- **Every production deployment is accompanied by a commit and a push**, with nothing uncommitted left behind. Check `git status` is clean and the remote has the exact commit that was deployed before reporting a deploy done.
- Respect the session's branch rule (cloud sessions push only to their assigned branch unless told otherwise). Never force-push. Never rewrite history others have.

## Don't waste Cloudflare build minutes
Every push to a branch Cloudflare watches starts a build.
- Push once per packet, not per commit.
- Limit which branches build (Pages: preview branch includes. Workers Builds: non-production branch builds setting) to `dev`, `qa` and the production branch. `agent/*` branches should not build unless a preview is wanted.
- Docs-only or handoff-only pushes: add the skip marker the platform supports in the commit message (`[skip ci]`; confirm in current Cloudflare docs before relying on it) or use build watch paths.

## Use the platforms as designed
- **Cloudflare Git integration is the deploy mechanism.** Production branch push means production build and deploy. Other branches get preview deployments with their own URLs. Do not script `wrangler deploy` for something Git builds already do. Manual wrangler is for repos with no Git integration, config the integration cannot do, or one-off ops, and always goes through `production-mutation-gate`.
- **Rollback is Cloudflare's own:** redeploy the previous deployment or version from the dashboard or `wrangler rollback`. Then add a `git revert` commit so the branch matches what is live.
- **GitHub is the approval surface.** Prefer a pull request between tiers (dev to qa, qa to main) where the repo uses them. Required status checks, rulesets, required reviewers on a protected `production` Environment, auto-merge and PR preview comments are GitHub's job, so do not rebuild them in scripts. Create a PR only if the repo's flow uses PRs or the user asks.
- Tags and GitHub Releases mark production deploys (`prod-YYYYMMDD-HHMM`), so "what is live" is answerable without custom logs.
- Dependabot or Renovate for dependency updates instead of a hand-rolled routine, when the user wants them.

## Hygiene
- Agents' work lives on `agent/<packet>` branches and in worktrees. Remove merged branches and worktrees.
- Before any merge, `git status` and `git fetch`. Never discard, stash or overwrite someone else's uncommitted work.
- Secrets never reach git. Check staged paths before every commit, using explicit paths, not `git add -A`.
