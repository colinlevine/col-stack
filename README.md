# col-stack

Agent skills distilled from large-scale multi-agent engineering work.

Every skill in this repo is modular and tool-agnostic. Use it in Cursor, Claude Code, Codex, Antigravity, or any agent that reads `SKILL.md` files.

## Skills

| Skill | Use it when |
|---|---|
| [`/megaplan`](./skills/megaplan/SKILL.md) | You are starting a new project, rewriting a subsystem, or planning a large change that benefits from a dependency graph, parallel worker waves, verification gates, and bloat tripwires. |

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

## Usage

Invoke `/megaplan` at the start of a task:

```text
/megaplan plan the migration of src/parser/ to the new typed engine. keep the public API unchanged and verify parity against the existing test suite.
```

## License

MIT
