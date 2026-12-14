# Packet brief (give a worker exactly this, nothing else)

```
Packet: <short-name>        Model: <haiku|sonnet|opus>      Budget: <N tool calls>
Worktree: <path>   Branch: agent/<short-name>   Base: <integration branch @ sha>
Outcome: <one observable result>
May touch: <file globs>
Must not touch: hot files, anything outside "may touch", the user's working tree
Acceptance: <exact commands that must pass>
Repo rules: <2 to 4 lines from CLAUDE.md that apply>
If blocked or unsure: do not guess. Stop and return a QUESTION block.
If a file you need is outside scope: ask for it in the report. Do not edit it.
Return: the report format in worker-report.md, 150 words max, no transcript.
```

Rules: no conversation history, no whole-doc dumps. Link file paths, not contents. Say "read X first" only for files the worker truly needs.
