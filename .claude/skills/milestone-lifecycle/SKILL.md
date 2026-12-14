---
name: milestone-lifecycle
description: Runs one milestone or work packet end to end under a repo's own rules, covering bootstrap, scope statement, implementation, verification, handoff and gate. Use when the user says "Implement M3", "Continue M2", "run milestone X", "start the next packet", or "verify M1". Works in any repo that uses milestones, each of which supplies its own roles and gate rules.
---

# milestone-lifecycle

One milestone per session. Never start the next one because the current one finished early.

## 1. Bootstrap
1. Resolve the milestone id and stage from the **current message**, not from recent conversation.
2. Read the repo CLAUDE.md, then the files it names in order (see table). Read only the docs the milestone names.
3. `git status -sb`. Preserve unrelated changes. Stop if the tree holds unrelated user changes you cannot separate.
4. Log session start time. Record resolved model and effort.
5. Confirm every blocking decision in the milestone's Decision Log is resolved. If not, stop and produce a decision brief (context, options, recommendation, consequences, decision needed).

The repo CLAUDE.md names the milestone index, the milestone document pattern and the handoff path. Typical layouts: `milestones/README.md` with `milestones/M<N>-*.md` and `.handoffs/M<N>-handoff.md`; or `PLAN.md` with `prompts/milestone-XX.md` and `HANDOFF.md`; or `docs/development-plan.md` with `docs/status.md`.

## 2. Work packet statement (before editing)
Milestone, packet name, outcome, in scope, out of scope, dependencies and decisions, model and effort, verification commands. Wait for approval if the repo requires it.

## 3. Implement
- Small reviewable increments. Read a file before editing. Match existing conventions.
- Tests first for core logic. At least one failure path for each mutation.
- No schema, dependency or architecture change outside the packet. Record out-of-scope findings with `defer-to-issue`.
- Production-affecting steps go through `production-mutation-gate`. Never run them as part of "implement."

## 4. Verify
Run the repo's real check suite (see the repo CLAUDE.md for the exact commands) and record each result as PASS, FAIL or NOT RUN. Review the final diff for scope, secrets, debug output, generated files.

## 5. Hand off and gate
- `durable-handoff`.
- Highest self-assigned status is `Ready for PM/QA`. Do not mark `Accepted`.
- Git is handled by `git-ops`, not by the user. Private repos: commit and push per packet. Public repos: follow the repo CLAUDE.md (one coherent commit, its trailer rules, no commit to `main`). If the repo asks for it, commit at milestone end and record elapsed active time. After the gate, run `next-milestone-briefing` where the repo asks for it.
- A milestone command never implies a production deploy or starting the next milestone. Commit and push follow `git-ops`.

## Stage ownership
If the repo CLAUDE.md assigns a stage (such as Readiness, QA or Re-review) to another reviewer, say so and stop unless the user reassigns it.
