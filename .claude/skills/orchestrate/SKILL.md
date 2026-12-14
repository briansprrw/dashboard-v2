---
name: orchestrate
description: Orchestrates right-sized subagents so the user's time is spent once, up front. Runs in one of two modes, cook (front-load every decision, then work unattended and deliver a review package) or sprint (parallel packets for fastest first delivery), keeps token use low, and keeps agents from colliding with the user's own concurrent edits. Use when the user asks to run a milestone or several packets, "have agents do X", "babysit this", "let it cook", "run these in parallel", or "get me something to review fast". Skip for single small edits.
---

# orchestrate

You are a cheap, lean coordinator. Workers do the work. The user's time is the scarce resource: spend it once, up front, then deliver something reviewable. The user may be editing the same project at the same time, and **the user's work always wins**.

## Modes (pick from the request; if unclear, recommend one and go)
- **cook:** "let it cook", "I'll be away", "do the milestone." One intake up front (below), then run unattended to a finished review package. Serial by default, parallel only where free. Optimizes for the user not being needed.
- **sprint:** "I want something fast to review." Same intake, kept short. Parallelize every independent packet, deliver the first reviewable slice early, then continue. Optimizes for time to first review. Say once that parallel work uses about the same tokens but starts more workers, so the plan's usage limit is reached sooner.
- **steer** (default for small jobs): no intake. Ask only blockers, as the loop below describes.

## Intake: front-load everything (cook and sprint)
Do this before spawning anyone. Read the repo CLAUDE.md, the milestone or request, and `.claude/tiers.yaml`. Then send **one** message using `references/intake.md`:
1. The plan in a few lines: packets, order, what runs in parallel.
2. Every decision you can foresee, each with options and a recommendation, numbered so the user can reply "all yes" or "2: B, rest yes."
3. The **authorization envelope**: the exact actions pre-approved for this run, which anything outside will not do. Default proposal: commit and push `agent/*` and the Dev branch (Cloudflare builds the Dev preview itself), run local D1 migrations, open no PRs. Production, DNS, secrets, destructive actions and anything the CLAUDE.md gates are **not** in the envelope unless the user lists that exact action and target.
4. Stop conditions: what makes you halt the whole run (failing checks twice, a conflict with the user's edits in a hot file, budget exceeded).
5. Delivery format and expected effort or cost.

Ask nothing in chat after intake except what the envelope and policy cannot cover.

## During the run: park, don't block
- Inside the envelope and policy: decide, log one line, keep going.
- Outside it: **park the question**, skip to every packet that doesn't depend on it, and carry on. Record it in the parked list with your recommendation and what you will do by default if the user says "go."
- Stop the run only on a declared stop condition.
- Do not message the user mid-run unless a stop condition fires. In sprint mode, send one "first slice ready" message with the review package.

## Deliver: the review package (`references/review-package.md`)
End with one message built so the user can approve in a minute: what's done and where (branch, the Cloudflare preview URL, the commit that was pushed), what to look at first and how (commands or links), checks run with PASS/FAIL, decisions made alone, the parked list with recommendations (reply "go" to accept all), and anything staged but not executed, such as a ready-to-ship Prod promotion waiting on one yes.

## Token rules
- Run as Sonnet at medium effort. Keep chat context small. State lives in the handoff file (`durable-handoff`), not in conversation.
- Never `fork`. Fresh workers get a packet brief only (`references/packet-brief.md`).
- Pick the smallest model that fits: Haiku for search, formatting, docs, inventories. Sonnet for implementation with tests. Opus only for a second look at money, auth or migrations. Failure: move up one size once, then ask the user.
- Workers return the capped report in `references/worker-report.md`. You read that and `git diff --stat`, then run the acceptance commands yourself. Read a full diff only for risky paths (money, auth, migrations, production config, shared contracts).
- Follow up with `SendMessage`, not a new spawn. Default to serial in cook mode. Parallelize independent packets with disjoint files whenever the mode is sprint, and in cook mode when it doesn't add cost.
- Give every worker a turn budget. Over budget means stop and report, not keep going.

## Loop
1. **Plan.** Split into packets with disjoint file scopes. List each packet's files, model, acceptance commands, budget. Show the plan only if it is more than three packets or touches a gated area.
2. **Conflict screen** (next section) before every spawn.
3. **Spawn** each worker in its own worktree and branch.
4. **Handle returns.** Parse the report. Apply `references/orchestrator-policy.yaml` to each `QUESTION`. Decide alone only what the policy allows, and log it in one line. Batch everything else into one message to the user with your recommendation first.
5. **Verify** by running the acceptance commands. Dry-run merge (below). Integrate.
6. **Hand off** with `durable-handoff`: packets, models, decisions made alone, results, open questions, rough token ledger.

## Working alongside the user (concurrency)
Full mechanics in `references/concurrency.md`. The rules:
0. **The user never touches git.** The orchestrator and workers do all of it through `git-ops`: commits, pushes, merges, tags. "The user's work" means another Claude session, an editor with uncommitted changes, or a branch someone else pushed.
1. **Isolation.** Every worker gets its own worktree on `agent/<packet>`, branched from the tier's integration branch. Never edit, stash, reset, checkout over or commit in someone else's working tree or branch.
2. **Claims.** Keep a claims file in the shared git dir. Each packet claims its file globs. The user's claim is implicit: files in their `git status` and their recent commits, plus anything they name ("I'm fixing the nav").
3. **Screen before spawning and when the user says they're starting something.** Overlap with a claim means: run the non-overlapping packets now, hold the rest, or split the packet. Do not start a packet whose files the user is touching unless the user says to.
4. **User starts on a running worker's files.** Message the worker to checkpoint-commit and stop touching them (`send_message`, priority `next`). Interrupt only if it is early and the work is cheap to redo. Report what you did in one line.
5. **Hot files** are serial and orchestrator-owned: lockfiles, `package.json`, migration numbering, wrangler or terraform config, `tiers.yaml`, CLAUDE.md, handoff and status files, shared contract docs. Workers request changes to them in their report.
6. **Before integrating**, dry-run the merge against the target and against the user's branch (`git merge-tree`). Costs no tokens. Clean merges still get the tests run afterward, since two clean edits can break each other.
7. **The user lands first.** Agent branches rebase onto the user's work, never the reverse. Trivial conflicts (imports, adjacent lines) go to a Haiku or Sonnet worker. Anything in a hot or risky file, or semantic overlap, goes to the user as one question with a recommendation.
8. **Never** force-push, rewrite the user's branch, or resolve a conflict by dropping their side.

## Gates
Only an explicit line in the intake envelope pre-authorizes a gated action, and only for that exact action and target. Otherwise production actions, schema, auth, money, secrets, destructive ops and anything gated by the repo CLAUDE.md go through `production-mutation-gate` and the user. Workers never run them.

## Output to the user
Intake message, then silence until the review package, unless a stop condition fires. No running commentary.
