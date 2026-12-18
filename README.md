# col-stack

Agent skills distilled from large-scale multi-agent engineering work.

Every skill in this repo is modular and tool-agnostic. Use it in Cursor, Claude Code, Codex, Antigravity, or any agent that reads `SKILL.md` files.

## Skills

| Skill | Description |
|---|---|
| [`/megaplan`](./skills/megaplan/SKILL.md) | Turn a known goal or spec into a detailed, graph-driven engineering plan for parallel coding agents. |
| [`/dagmax`](./skills/dagmax/SKILL.md) | Extend `/megaplan` to schedule maximum parallel worker fan-out over the dependency graph with zero file overlap. |
| [`/ideaguy`](./skills/ideaguy/SKILL.md) | Validate a rough idea through guided questions and deep research, producing a cited report and high-level spec. |

## Install

Install all skills (or pick interactively):

```bash
npx skills add colinlevine/col-stack
```

Install a single skill:

```bash
npx skills add colinlevine/col-stack --skill megaplan
```

Update installed skills:

```bash
npx skills update
```

You can also copy or symlink `skills/<name>/` into your agent's skills directory, or load this repository in any tool that reads `plugin.json`.

## License

MIT
