---
name: synthetic-data-guard
description: Scans staged changes, fixtures, tests, logs and prompts for real or private data before commit. Use before any commit or push in a repo whose CLAUDE.md restricts real data (financial, personal or private task content), before sharing output, and whenever a fixture, seed, test or log line is added.
---

# synthetic-data-guard

The repo CLAUDE.md names what counts as real or private data here and which files agents must not read. Those rules are the authority. This skill is the check.

## Procedure
1. `git status` and the staged or working diff. Stage explicit paths only.
2. Check file names and extensions against the repo's forbidden list (spreadsheets, CSV, PDFs, `.env`, `.dev.vars`, Terraform state, production exports).
3. Grep the diff for: realistic currency amounts, personal names, emails, phone numbers, long hex or base64 strings, `Bearer `, `sk-`, `token`, `secret`, cookie headers, and log lines near request bodies.
4. Confirm fixtures and seeds are obviously fake (round or placeholder values, `example.com`).
5. Output CLEAN, or a list of file, line, what it looks like, and the fix. Never print a suspected secret. Show at most its first 4 characters.

Block the commit on any finding until the user resolves it.
