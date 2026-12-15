---
name: megaplan
description: "Build a graph-driven, multi-agent execution plan for a new project, rewrite, migration, or large change. Maps dependency graphs, parallel worker waves, strict shared-file ownership, verification gates, upfront bloat tripwires, and final cleanup checks. Use for /megaplan or when planning complex or multi-agent work."
disable-model-invocation: true
---

# Megaplan

You own the plan, not the implementation. Write and validate the plan files, then stop. Execution starts only after the user approves the plan.

## Start

Open a todo list with one entry per step below before doing any work. If your agent has no todo tool, keep this list in your replies and update it at each step.

1. Ground and classify
2. Map dependencies and waves
3. Set verification, invariants, and bloat tripwires
4. Write the plan files
5. Validate the plan

## 1. Ground and classify

Detect the workspace mode before planning:

- **New project.** The directory is empty or has no application code yet. Read any spec, brief, or design doc already in the directory first. Settle the core data types, external boundaries, toolchain versions, and package or module layout before drawing waves. If an architectural question can be answered by a small experiment, place that experiment in Layer 0 instead of guessing across downstream layers.
- **Existing codebase.** Inspect the real repository before planning. Read existing documentation, architecture notes, plan files (including active files in `.megaplan/`, ignoring `.megaplan/archive/` unless the user asks for historical context), and build or test configs to assess current infrastructure and where the project stands. Inherit existing standards, protected paths, and verification commands that still apply, and determine whether the task starts a new effort, extends an in-progress plan, or runs a bloat audit. Inventory every file in scope from disk, build files, and real import or dependency edges. Do not guess structure from memory. Count files and lines per area, and classify each file into active work, dead code or stubs to delete, or deferred items (disabled flags, environment-blocked code, optional integrations).

If MCP servers or documentation tools are available (such as Mintlify or similar doc sources), check them first for current framework, API, or internal platform docs. When those do not cover a library, version, breaking change, or unfamiliar domain pattern, use web search (when available) to verify official documentation before locking in architecture, toolchains, or dependencies.

Before moving to Step 2, check whether anything important is still unclear or contradictory (such as product goals, scope cuts, target stack, confusing or conflicting parts of the repository, or unclear user intent). If so, pause and ask one focused batch of clarifying questions before mapping the dependency graph. Never ask what reading the codebase or docs can answer, include a recommended default for each question, and use the agent's structured question tool if available (or a short numbered list in plain text). Skip asking when the prompt and repository leave no meaningful ambiguity.

Record environment limits up front. If a target OS, hardware environment, or external service cannot build or run on the current host, put those files in the deferred inventory or mark their runtime checks explicitly as untested on that host.

## 2. Map dependencies and waves

Split large efforts into phases with clear milestone boundaries. Split any phase that introduces a heavy build dependency or separate subsystem into sub-phases (such as `4A` and `4B`) so earlier work stays fast to build and verify.

Inside each active phase, build an acyclic dependency graph from the ground up and draw it as a Mermaid `flowchart TD`:

- **Layer 0 (Coordinator solo, zero workers).** Pin toolchains and upstream versions, capture deterministic baselines (or set up the test runner in a new project), build the single repeatable verification script, add coexistence feature toggles only if migrating an existing system side by side, and land one tiny end-to-end smoke module. Never spawn parallel workers until Layer 0 passes.
- **Layer 1 and above (Topological waves).** Put a module in a wave only after every module it depends on is verified and merged.
- **Graph-driven concurrency.** Run as many concurrent workers in a wave as the dependency graph allows, provided every module in the wave edits disjoint files and directories. Set an explicit numeric concurrency cap in the plan only when host CPU or RAM, heavy shared build caches, external rate limits, or coordinator review bandwidth require throttling (for example, capping memory-heavy builds or integration test suites at 2 workers on a 16 GiB machine).
- **Sub-module commits.** When a single module is large or risky, split its landing into smaller commits inside the same module so every commit on `main` stays reviewable and verified.

Enforce strict shared-file ownership in every wave:

- **Workers** edit only their assigned module directory, its unit tests, and its local boundary file. Workers never edit shared build configs, workspace manifests, toggle registries, entrypoint exports, or plan docs.
- **The coordinator** owns every shared file. Even when multiple workers finish in parallel, the coordinator wires, verifies, commits **one module at a time**, and updates the plan tracker (on disk in `.megaplan/` when local, or in the same commit when the plan is committed).
- **Keep plan notation out of git commits.** Write commit messages describing the real subsystem and change (for example, `feat(roads): add junction pads and bridge deck smoothing`), never internal plan IDs, phase numbers, layer labels, wave tags, or the word `Checkpoint` (no `Phase 2`, `W2`, `L0`, `P1.2`, or `v2.1-1.3`). Git history outlives the plan file.

## 3. Set verification, invariants, and bloat tripwires

Every plan must specify four concrete guardrails before Layer 1 starts.

### Protected paths and invariants

List every path that must stay unchanged (read-only baselines, public API contracts, upstream test suites, vendored third-party libraries) and the exact shell command that verifies zero drift before every commit. In a new repository, state the hard architectural invariants instead (for example, forbidden dependencies, safety lints, or strict layering rules) and the command that enforces them.

### Single verification and measurement commands

- Specify one deterministic verification script built in Layer 0. Every module commit runs this script for unit tests, parity or golden checks, lint or compiler checks with warnings as errors, and protected-path checks.
- When runtime speed, build time, or artifact size matters, specify one repeatable before-and-after measurement script with fixed named profiles so every phase stays apples-to-apples. Forbid ad-hoc timing scripts.

### Upfront bloat risk register

Before Layer 1 begins, derive concrete bloat risks for the actual repository stack from these four universal categories:

- **Glue and translation layers.** Adapters, wrappers, mappers, or boundary shims growing faster than core logic.
- **Duplicated contracts and boilerplate.** Hand-copied types, schemas, configs, or repeated module setup that should come from one source or generator.
- **Transitional and dead code.** Compatibility shims, temporary toggles or flags, unused helpers, or replaced files left behind.
- **Build, artifact, and dependency inflation.** Dependency creep, slower builds or tests, larger bundles or binaries, or added runtime overhead.

Pick the 3 to 5 highest-risk instances for this project's real stack (whether web app, API, CLI, library, data pipeline, or native rewrite). For each risk, record:

- **Upfront prevention rule.** The concrete design rule every worker follows from day one (for example, generate shared schemas or types from one source of truth, keep one clear owner for shared state, or remove replaced callers in the same wave).
- **Numeric tripwire.** A measurable threshold tailored to the repo (such as glue-to-core line ratio, duplicate schema or config count, clean build or test time delta, bundle or binary size delta, or remaining temporary flag count) paired with the exact shell command that measures it.

### Bloat audit and cleanup cadence

Do not run a bloat audit or cleanup pass on every module commit. Per-module commits stay fast (wire one module, run tests and the verification script, update the tracker, and commit).

Run the bloat audit once at the end of the plan, or at the end of each major phase on a large multi-phase project. End the active dependency graph with one checkpoint and audit node:

1. Once all modules pass full verification, record the latest verified commit SHA in the plan tracker for easy bisecting (do not create a commit titled `Phase N Checkpoint` or prefix commits with plan IDs).
2. Run the upfront bloat audit commands and any repeatable measurement check. If the work used temporary migration toggles or replaced legacy files side by side, remove them in a dedicated cleanup commit and run a clean rebuild and verification.
3. Act on what the audit finds:
   - **Clean.** Record the passing audit and finish, or move to the next phase.
   - **Small drift.** Remove unused helpers, stale flags, or local duplication in one dedicated cleanup commit, then re-verify.
   - **Structural bloat across modules.** Insert a dedicated cleanup phase (`Phase <N>.5`) using [`references/cleanup-phase-template.md`](references/cleanup-phase-template.md). Measure baseline root causes, automate or fix the root pattern in Layer 0, clean up across parallel waves, and write **carry-forward standards** back into the master plan so later phases never recreate the bloat.

Prefer recording verified commit SHAs in the plan tracker over creating git tags so multi-branch and squash-merge workflows stay tidy. Add git tags only if the user explicitly wants milestone tags.

### Plan wrap-up (end of implementation)

Do not ask upfront what should happen to the plan file after the work lands. Include a wrap-up step at the end of the plan's final checkpoint checklist so the executing agent handles it once implementation and the bloat audit are complete.

Because deleting an untracked local plan is irreversible and adding a committed doc changes the repository, the executing agent must pause at the final checkpoint, recommend the best fit based on what shipped, and let the user pick one of three endings:

1. **Delete (best for one-off features and routine changes).** Once merged, delete the local plan file in `.megaplan/`. Let the PR description and git commit history hold the record with zero stale files left behind.
2. **Distill into durable docs (best for big structural rewrites).** Drop all execution mechanics (waves, worker kickoff blocks, module status tables, and transient line counts). Keep only durable 6-month context that code, types, lints, and git history do not already capture (why this architecture won, hard invariants, deferred or untested gaps, and carry-forward rules). Scale output to what survives. Prefer adding a few concise lines to an existing doc over creating a new file or `docs/adr/` folder when the delta is small. If nothing clears the bar, say so plainly instead of writing filler docs and offer to delete the working plan instead. Otherwise, save the distilled note (plus any lints or checks) and delete the working plan in `.megaplan/`.
3. **Archive (when a full historical record is wanted).** For local history, move the finished plan to `.megaplan/archive/YYYY-MM-<slug>.md` so active `.megaplan/` stays clean for future agents. For a committed plan already tracked in the repo, skip asking and stamp `Status: Complete (<final SHA>)` at the top so future agents immediately recognize it as historical.

## 4. Write the plan files

### Where the plan lives

- **Local by default (not committed).** Write plans inside `.megaplan/` and add `.megaplan/` to `.git/info/exclude` when inside a git repository. Local exclusion keeps plans out of `.gitignore`, out of PR diffs, and out of the repo's real `docs/` folder.
- **Committed override.** If the user asks to commit or share the plan, or the repository already tracks plans in git (such as `PLAN.md`, `PORTING.md`, or `docs/plans/`), write to that committed path instead.
- **Never put plans in always-on agent files.** Do not dump execution plans into `AGENTS.md` or `CLAUDE.md`. Only promote a lasting repo-wide carry-forward rule into a lint, check, or project doc after the work proves it.

### Single file vs. multi-file threshold

- **Default to one file.** Use [`references/plan-template.md`](references/plan-template.md) and write `.megaplan/<slug>.md` (or the user's committed file path). One file holds the goal, invariants, bloat risk register, Mermaid dependency graph, module tracker, worker kickoff block, deferred list, and checkpoint checklist.
- **Split only past the threshold.** Split into a master plan plus per-phase files only when the plan spans **3 or more phases**, exceeds **15 modules (roughly 300+ lines)**, or the user asks for separate phase docs. When local, put them at `.megaplan/<slug>/PLAN.md` and `.megaplan/<slug>/phase<N>-<slug>.md` (or at the user's committed paths). Follow [`references/master-plan-template.md`](references/master-plan-template.md) and [`references/phase-doc-template.md`](references/phase-doc-template.md), writing full detail for the active phase and concise summaries for later phases. A single-file plan can also split later if it outgrows one file.
- **Cleanup phase doc (conditional).** Only when triggered by a structural bloat audit or requested by the user, write `phase<N>.5-<slug>.md` alongside the plan using [`references/cleanup-phase-template.md`](references/cleanup-phase-template.md).

Include a short, copy-paste worker kickoff block naming the worker's allowed paths, forbidden shared files, upfront bloat rules, and required local checks.

Write plain, concrete prose. Name real files, real commands, and exact counts. Leave zero template placeholders in the active plan.

## 5. Validate the plan

Audit the written plan file or files before replying. Fix every defect you find.

- Every node ID in the Mermaid graph appears in the module tracker table with matching dependencies, and the graph has no cycles.
- No module depends on a module in the same wave or a later wave.
- No two modules in the same parallel wave edit the same file or directory.
- Every shared build file, manifest, toggle file, and plan file has the coordinator listed as its sole owner.
- In existing codebases, every file in the active scope appears either in a module row or in the deferred inventory.
- Layer 0 builds the verification script and lands one smoke check before any parallel wave starts.
- The bloat risk register names concrete prevention rules, numeric tripwires, and runnable audit commands.
- The Mermaid graph ends in a checkpoint and bloat-audit node.
- Every markdown link in the plan points to a real file or an explicitly marked pending file.
- If the plan is local inside `.megaplan/` and the workspace is a git repo, `.megaplan/` is present in `.git/info/exclude`.

## Reply

Open by stating clearly that this reply is a high-level overview (not the full plan) and link directly to the full plan file or files (`Full plan: <path>`). When running inside WSL (`WSL_DISTRO_NAME` is set), format `file://` links as `file://wsl.localhost/<WSL_DISTRO_NAME>/<abs-path>` instead of `file:///<abs-path>` so they open on Windows regardless of editor. Do not paste the raw Mermaid graph inline.

Mirror the real plan specifics so the user can review and approve without guessing:

- The layout chosen (single-file or multi-file), storage mode (local in `.megaplan/` or committed), and workspace mode detected.
- The phase roadmap (if multi-phase) and a compact plain-text wave and module order for the active scope, including dependencies and any resource-based concurrency cap.
- The Layer 0 verification gate and protected paths or invariants.
- The upfront bloat tripwires and when cleanup triggers.
- Any deferred or locally untestable items and any open decisions waiting on the user.
- Confirmation that no implementation code was written and that execution waits for the user's go.
