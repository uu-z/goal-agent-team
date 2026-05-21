# goal-agent-team

Agent skill for turning fuzzy work into a documented source of truth, then executing through goal planning, agent-team delegation, verification, and delivery.

This repo ships two installable skills:

- `goal-agent-team`: default two-phase workflow, with requirement alignment first and autonomous execution second
- `goal-agent-team-auto`: unattended variant for near-zero supervision, stronger defaults, tighter blocker policy, and explicit verification loops

## Install

Install the default skill:

```bash
npx skills add uu-z/goal-agent-team -g -y -a '*'
```

Install the unattended variant:

```bash
npx skills add uu-z/goal-agent-team -g -y -a '*' --full-depth --skill goal-agent-team-auto
```

List all skills in this repo:

```bash
npx skills add uu-z/goal-agent-team -l --full-depth
```

## Skills

### `goal-agent-team`

Use when Codex should:
- inspect code and docs first
- align requirements into one source of truth
- define the goal
- split work across agents where useful
- verify before claiming completion

Files:
- [SKILL.md](./SKILL.md)
- [REFERENCE.md](./REFERENCE.md)

### `goal-agent-team-auto`

Use when Codex should:
- avoid interactive grilling
- infer from repo context first
- document assumptions instead of asking by default
- run closed execution and verification loops
- interrupt only for a very small blocker set

Files:
- [goal-agent-team-auto/SKILL.md](./goal-agent-team-auto/SKILL.md)
- [goal-agent-team-auto/REFERENCE.md](./goal-agent-team-auto/REFERENCE.md)

## Example Prompts

Default mode:

```text
Use goal-agent-team to align this task, produce the source-of-truth docs, then plan and execute it end to end: [your objective]
```

Unattended mode:

```text
Use goal-agent-team-auto to infer context, document assumptions, plan the goal, coordinate the agent team, and execute until done: [your objective]
```

## Design

The workflow is built around a few hard rules:

- one source of truth
- no dual-track compatibility drift
- clarify before coding
- reuse before invention
- verify before declaring done
- keep agent ownership disjoint

## License

MIT
