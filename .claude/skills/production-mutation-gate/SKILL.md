---
name: production-mutation-gate
description: Mandatory checkpoint before any action that changes a live system, such as wrangler deploy, wrangler secret put, remote D1 writes or migrations, R2 writes or deletes, DNS or zone changes, terraform apply, Access or OAuth changes, pushing to a deploy-triggering branch, or running a workflow_dispatch that writes to production. Use whenever one is about to happen, including inside promote-to-prod and hotfix-backport.
---

# production-mutation-gate

Granting a task does not grant its production mutations. Stop here first.

With Cloudflare Git integration, the mutation is usually **the merge or push to the production branch**, not a wrangler command. The gate applies to that. Every production deploy ends with a commit, a push, and a clean `git status` (see `git-ops`).

## Gate procedure
1. **Name the action exactly**, as the command or workflow, in plain words.
2. **Resolve the target** from `.claude/tiers.yaml` and the config actually used: tier, account/zone, Worker or Pages project, D1/R2/KV names, hostname. Show names, never secret values or tokens. If the target cannot be resolved, stop.
3. **Run `cf-resource-boundary`** for the command. A boundary failure ends the gate.
4. **Classify** reversibility: reversible by redeploy, reversible with restore, or irreversible. Irreversible requires a backup or export first and a second confirmation.
5. **Show the evidence**: current deployed version or commit, what will change (diff or dry run: `wrangler deploy --dry-run`, `terraform plan`, migration list), checks run with exit results, rollback steps.
6. **Ask once, plainly**, ending the message with the question on its own line, naming the action and target. Example: "Want me to deploy the `<app>-qa` Worker to qa.<domain> using wrangler.qa.jsonc?"
7. **Proceed only on an explicit yes for that exact action.** Approval for one action, tier or session does not carry over to the next.
8. After: verify the result (status, version id, smoke check) and log it with `durable-handoff`.

## Standing rules
Read the repo CLAUDE.md and `tiers.yaml` for repo-specific gates (unattended-session limits, workers that must not be deployed from a branch, shared-account boundaries, forbidden resource sets). They apply on top of this gate.

## Never
- Never put a secret in chat, a command line, a log, or a commit.
- Never default `--remote` into a script.
- Never retry a refused production action by another route.
