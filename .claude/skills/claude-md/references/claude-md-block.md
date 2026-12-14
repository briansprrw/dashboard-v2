# Managed block (copy exactly; fill the bracketed value)

```
<!-- claude-skills:begin (managed block. Change it in the claude-skills repo, then run the claude-md skill's refresh) -->
## Shared skills

Skills are vendored in `.claude/skills/` from `briansprrw/claude-skills` (see `.claude/skills/.claude-skills-source`). Do not edit them here.

- Tiers, URLs, bindings, git policy: `.claude/tiers.yaml` (skill `env-tiers`). Repo visibility: [private|public].
- Git is handled by agents (`git-ops`). The user does not run git. Commit and push with every production deploy.
- Production changes go through `production-mutation-gate`. Deploys come from Cloudflare Git builds where connected.
- Multi-part work: `orchestrate` (cook, sprint or steer). Handoffs: `durable-handoff`. Out-of-scope findings: `defer-to-issue`.
- To set up, update or refresh this config: `claude-md`.

Where this file's repo-specific rules and a shared skill disagree, this file wins.
<!-- claude-skills:end -->
```
