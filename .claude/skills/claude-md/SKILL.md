---
name: claude-md
description: Sets up or refreshes a project's Claude configuration so it uses the shared skills repo. Creates or updates CLAUDE.md with the managed skills block, vendors the right skills into .claude/skills, drafts .claude/tiers.yaml, then commits and pushes. Use for "set up this project", "onboard this repo", "add the shared skills", "refresh the skills", "update CLAUDE.md", when starting a brand new repo, or when .claude/skills/.claude-skills-source is missing or out of date.
---

# claude-md

Goal: any repo is one request away from the full workflow. The user never runs git. Do all steps, report plainly.

## Modes
- **new**: no CLAUDE.md yet. Create a short one from `references/new-claude-md.md`, plus the managed block.
- **onboard**: CLAUDE.md exists. Keep every existing repo-specific line. Add or replace only the managed block.
- **refresh**: skills already vendored. Re-sync, update the block if the template changed, bump nothing else.

## Steps
1. **Find the skills repo.** Use a local checkout (`/home/user/claude-skills` or a sibling directory) if present. Otherwise attach `briansprrw/claude-skills` with `add_repo` and clone it. If it cannot be reached, stop and say so. Do not recreate skills from memory.
2. **Inspect the target.** `git status` must be clean or the changes understood. Read the whole CLAUDE.md. Note visibility (`gh api repos/<owner>/<repo> --jq .visibility`), default branch, `wrangler*` configs, `.github/workflows`, existing `.claude/`.
3. **Pick the profile.** `profiles/<repo-name>.txt` in the skills repo, else `_default.txt` (the `min` group). If this repo needs a new profile, add one in the skills repo first, and commit and push it there.
4. **Vendor the skills:** `<skills-repo>/scripts/sync.sh <target-dir>`. It copies only the profile's skills into `.claude/skills/` and writes `.claude/skills/.claude-skills-source` (source rev and profile).
5. **Write the managed block** from `references/claude-md-block.md` between the `claude-skills:begin` and `claude-skills:end` markers. Replace the block if the markers exist, else append at the end. Never edit text outside the markers in onboard or refresh mode, except to flag conflicts below.
6. **Draft `.claude/tiers.yaml`** from `env-tiers`' template, filled from what you can verify in the repo. Mark everything else `TODO: verify`. Set `git.visibility` and `git.history` (private means messy is fine, public means clean). Add a `boundary:` list if the repo or CLAUDE.md names resources it must not exceed. Do not invent URLs, IDs or bindings.
7. **Flag conflicts** between the existing CLAUDE.md and the shared skills (for example "ask before every commit" in a private repo, or a milestone flow that duplicates `milestone-lifecycle`). List them for the user. Do not delete them. Public repos keep their stricter rules.
8. **Check for leaks in public repos:** grep the vendored `.claude/skills/` for names of other projects, account IDs and hostnames. Remove the offending skill from that repo's profile if found.
9. **Commit and push** per `git-ops`: one coherent commit ("Add shared Claude skills and project config"), on the session branch, no `main`, repo-specific trailer rules respected.
10. **Report** in five lines or fewer: skills added, files created or changed, conflicts flagged, `TODO: verify` items, and the one decision the user needs, if any.

## Rules
- Preserve existing CLAUDE.md content. The managed block is the only part this skill owns.
- Never put secrets, tokens or account IDs in CLAUDE.md, `tiers.yaml` or skills.
- Skills in `.claude/skills/` are copies. To change a skill, change the skills repo and refresh. Never hand-edit the copies.
- A new skill or profile change goes into the skills repo first.
