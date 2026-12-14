---
name: cf-resource-boundary
description: Pre-flight check that a Cloudflare, Terraform, Wrangler or GitHub Actions command touches only resources the current repo owns. Use before any wrangler, terraform, curl to the Cloudflare API, or gh workflow command, and whenever the Cloudflare account is shared between projects (it is, for bottom-line).
---

# cf-resource-boundary

Read-only check. Output is ALLOW or BLOCK with the reason.

## Steps
1. Read the allowed-resource list from the `boundary:` block in `.claude/tiers.yaml` and from the repo CLAUDE.md (account, zone, Worker and Pages names, D1/R2/KV names, hostnames, and anything explicitly off limits such as another system's bindings). If there is no list, stop and ask the user to define one. Do not guess.
2. Parse the command: which `--config`, `--env`, `--name`, account id, zone, database, bucket, route. Resolve what the config file would actually target, not just the flags.
3. Compare each resolved resource with the allowed list. Any resource not on it, any wildcard, any "list then modify" pattern over the whole account, is BLOCK.
4. Verify credentials: the right token is in use (for example the bottom-line `.env` token overrides OAuth). Do not print values.
5. Report ALLOW only when every resolved resource matched. Show the resolved list.

## Rules
- Listing is fine. Modifying or deleting anything you did not match is never fine.
- If unsure whether a resource belongs, treat it as not belonging and ask.
- Never rename repos, buckets, Workers or Pages projects as a drive-by.
