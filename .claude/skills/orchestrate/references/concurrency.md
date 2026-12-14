# Concurrency mechanics (user and agents in one project)

## Setup per packet
```
git worktree add ../<repo>-agents/<packet> -b agent/<packet> <integration-branch>
```
Remove the worktree after merge. In cloud sessions use `agent/<packet>` branches only and push as the session rules allow (the user's branch rules still apply).

## Claims file
Path: `$(git rev-parse --git-common-dir)/agent-claims.json` (shared by all worktrees, never committed).
```
[{"owner":"agent","packet":"nav-fix","branch":"agent/nav-fix","globs":["src/nav/**"],"since":"<UTC>"}]
```
User claims are derived, not stored: `git status --porcelain` and `git diff --name-only <base>..HEAD` of the user's checkout, plus anything the user names. Refresh before each spawn and before each integration. Cloud sessions cannot see the user's local checkout: ask the user for their files, or compare against their pushed branch (`git fetch`, then diff names).

## Overlap check (no model tokens)
Intersect each packet's globs with: running claims, user's dirty files, user's recent commits (`git log --name-only -n 20`). Treat the same directory as "near" and the same file as "overlap". Hot files always count as overlap.

## Responses by case
| Case | Action |
| --- | --- |
| No overlap | Spawn |
| Near, different files | Spawn, mention it, re-check at merge |
| Same file, user editing now | Hold the packet, run others, tell the user in one line. Offer to split |
| User starts on a running worker's files | Worker checkpoints and stops those files, or interrupt if early and cheap |
| Two agent packets overlap | Serialize, or split along the file boundary |

## Integration order
1. User's work lands (or is committed) first.
2. For each finished agent branch: `git merge-tree --write-tree <target> agent/<packet>` for a dry run. Clean: merge `--no-ff`, run the packet's acceptance commands on the merged tree. Conflict: rebase the agent branch onto the target in its worktree and let a worker resolve trivial hunks. Everything else becomes one question to the user.
3. Migrations: the orchestrator assigns numbers at merge time, so two branches never take the same one.
4. Lockfile or `package.json` conflicts: regenerate from the merged manifest, never hand-merge.

## What to tell the user (only when something happened)
"Worker <packet> was on <files>. You started on <file>. I <held it | had it checkpoint>. It will rebase on your work when you commit." Or: "Merged <packet> after your change to <file>: clean, tests pass."
