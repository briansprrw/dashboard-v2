---
name: durable-handoff
description: Writes the end-of-session or end-of-packet handoff in one standard format, with timestamps, exact commands and PASS/FAIL results, and the next action. Use before ending any substantial session, after a promotion or hotfix, at a milestone gate, or when the user asks for a handoff or status. Adapts to each repo's handoff location.
---

# durable-handoff

A chat summary alone is not a handoff. Write the file first, then summarize.

## Where it goes
Where the repo CLAUDE.md says. Common layouts: `.handoffs/M<N>-handoff.md` (replace only the current stage's section), `HANDOFF.md` at the root (current state only, about 120 lines), or `docs/status.md`. Default `HANDOFF.md`. Public repos may gitignore `.handoffs/`.

## Required content
- Date and time (UTC and local) of this update, and session start time if known.
- Milestone or packet, stage, status (`Ready for PM/QA`, `Blocked`, or `Partial`). Never self-mark `Accepted`.
- Outcome and what was deliberately left out of scope.
- Starting commit, ending commit if any, branch, and worktree state (`git status -sb`).
- Files changed and behavior changed.
- **Checks run**: exact command, then PASS, FAIL or NOT RUN with the reason. Never write "all tests pass" without the list.
- Manual verification and safe evidence paths.
- Decisions made within authority, and decisions still owed by the owner.
- Tier state if relevant: what is on Dev, QA, Prod now (`dev-drift-check` summary).
- Known gaps, risks, rollback notes. Unrelated changes preserved.
- Resolved model and effort used.
- Exact next action, and who owns it.

## Never include
Secrets, tokens, cookies, OAuth material, private task names or notes, real financial amounts or names, raw production records.

## Then
End the chat reply with a short summary and the file path. Open follow-ups go to GitHub through `defer-to-issue`, not into the handoff as to-dos.
