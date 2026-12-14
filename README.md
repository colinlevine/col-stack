# col-stack

Agent skills distilled from large-scale multi-agent engineering work.

Every skill in this repo is modular and tool-agnostic. Use it in Cursor, Claude Code, Codex, Antigravity, or any agent that reads `SKILL.md` files.

## Skills

| Skill | Use it when |
|---|---|
| [`/megaplan`](./skills/megaplan/SKILL.md) | You are starting a new project, rewriting a subsystem, or planning a multi-phase change that benefits from a dependency graph, parallel worker waves, verification gates, and bloat tripwires. |

## Usage

Copy or symlink `skills/<name>/` into your agent's skills directory, install with a skills CLI such as `npx skills add colinlevine/col-stack`, or load this repository in any tool that reads `plugin.json`.

Invoke a skill by name at the start of a task:

```text
/megaplan plan the migration of src/parser/ to the new typed engine. keep the public API unchanged and verify parity against the existing golden suite.
```

```text
/megaplan we are starting a new local-first note sync CLI in this empty repo. plan the architecture, workspace layout, test gate, and delivery waves.
```

```text
/megaplan audit bloat across Phases 1 to 3 and produce a Phase 3.5 cleanup plan.
```

## License

MIT
