---
name: next-milestone-briefing
description: After a milestone is committed and reported, produces the next-milestone briefing with offline prep, model selection, budget guidance, and a paste-ready launch prompt. Use at the end of every milestone in a repo that has a PLAN.md with milestones (or similar), even if the user does not ask. Does not start the next milestone.
---

# next-milestone-briefing

Output only. Do not begin the next milestone.

## Inputs
The just-finished milestone's final context usage, the next milestone in `PLAN.md` (or the repo's milestone index) and its prompt file, and the model guidance in the plan (for example `PLAN.md` section 3.1).

## Four parts, always in this order
1. **Offline prep.** Start a fresh session. Check a clean tree and `.dev.vars` present but uncommitted. Local DB reset, migrate, seed commands. Say explicitly what is **not** needed yet (console actions, live credentials, secrets).
2. **Model selection.** Model, effort and thinking mode from the plan, plus required review steps (for example `/security-review`), written as the exact `/model` choice.
3. **Budget and context guidance.** Token estimate relative to the finished milestone, using its final context usage as the baseline. Will it fit one fresh window? If not, a checkpoint or split point. End with a clear "start now" or "wait for a fresh session or budget" recommendation.
4. **Paste-ready launch prompt.** The repo's standard launch wrapper pointing at `prompts/milestone-XX.md`, any milestone-specific step (such as `/security-review` before commit), and a checkpoint clause if part 3 called for one.

## Tier note
If the repo uses `env-tiers`, add one line saying which tier the next milestone targets and whether it will need a `promote-to-qa` afterward.
