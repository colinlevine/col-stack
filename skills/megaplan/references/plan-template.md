# <Project or task name>

One sentence stating what this plan delivers, whether it targets a new directory or an existing codebase, and what stays unchanged.

---

## Context and environment

- **Mode.** New project | Existing codebase change, migration, or rewrite
- **Pinned stack or baseline.** Toolchain versions, runtime versions, upstream commit SHA (if applicable), and key build or test flags
- **Host limits.** OS, CPU architecture, RAM, and any platform or external dependency that cannot build or run locally
- **Verification command.** `<exact single command built or confirmed in Layer 0>`
- **Measurement command (optional).** `<exact repeatable before-and-after command if speed or artifact size matters>`

---

## Architecture and ground rules

1. **Protected paths and invariants.** List paths that must stay unchanged (or architectural rules such as layering and forbidden dependencies) plus the command that checks them.
2. **Module boundaries.** Name where core logic lives, where adapters or external boundaries live, and what lint, typecheck, or warnings-as-errors flags apply.
3. **Coexistence toggles (optional; omit unless migrating an existing system side by side).** Name the toggle file and flag pattern.
4. **Parallel waves and shared-file ownership.**
   - **Layer 0.** Coordinator runs solo (zero workers) to pin versions, set up the verification script and baseline or test runner, and land one tiny end-to-end smoke check.
   - **Layer 1 and above.** Run up to as many concurrent workers as the current wave has independent, file-disjoint modules (add a numeric cap only if host CPU, RAM, build contention, or rate limits require throttling).
   - **Wire one module at a time.** Integrate one finished module, run the verification command, commit on the working branch, and update this plan's status tracker (on disk if local in `.megaplan/`, or in the same commit if committed). Do not run bloat audits on individual module commits.
   - **Commit messages.** Describe the actual subsystem and change (such as `feat(parser): add streaming lexer`), never plan-internal IDs, phase numbers, layer labels, wave tags, or `Checkpoint` (no `Phase 1`, `W2`, `L0`, `1.2`, or `P1.1`). Git history outlives this plan file.
5. **End-of-plan checkpoint and bloat cleanup.** After all modules pass verification, record the verified commit SHA, run the bloat audit commands below, clean up small drift in one dedicated cleanup commit, or launch a structured cleanup pass if a structural tripwire fires.

---

## Bloat risk register and tripwires

Instantiate concrete rules, tripwires, and audit commands for this repo's stack from these four categories before Layer 1 starts.

| Bloat category | Upfront prevention rule | Numeric tripwire | Audit command |
|---|---|---|---|
| **Glue and translation layers** | `<stack-specific rule for adapters, wrappers, mappers, or boundary shims>` | `<e.g., glue LOC <= 25% of core LOC>` | `<exact check command>` |
| **Duplicated contracts and boilerplate** | `<stack-specific rule for generating or sharing types, schemas, configs, or module setup>` | `<e.g., 0 hand-copied contract definitions>` | `<exact check command>` |
| **Transitional and dead code** | `<stack-specific rule for removing compatibility shims, temporary flags, unused helpers, or replaced files>` | `<e.g., 0 expired flags or unused files>` | `<exact check command>` |
| **Build, artifact, and dependency inflation** | `<stack-specific rule for dependency approvals, build or test speed, bundle or binary size, or runtime overhead>` | `<e.g., build time and artifact size <= baseline + 10%>` | `<exact measurement command>` |

---

## Dependency graph

State the total files or components in scope, how many are active, how many are dead stubs to delete, and how many are deferred.

```mermaid
flowchart TD
    M0["0.0 Layer 0: Baseline or Test Runner, Verify Script, Smoke Check"]

    %% Layer 1 (Parallel wave, file-disjoint modules)
    M0 --> M1["1.1 <module-a> (<scope summary>)"]
    M0 --> M2["1.2 <module-b> (<scope summary>)"]

    %% Layer 2 (Next wave after Layer 1 merges)
    M1 --> M3["2.1 <module-c> (<scope summary>)"]
    M2 --> M3

    %% Convergence: Verified Milestone and Bloat Audit
    M3 --> DONE["Audit and Wrap-Up (record verified SHA, audit tripwires, cleanup if needed)"]
```

---

## Module order and status tracker

### Layer 0: Foundations and verification gate (coordinator solo, 0 workers)

| # | Module | Boundary or seam | Scope and deliverables | Depends on | Wave | Status |
|---|---|---|---|---|---|---|
| `0.0` | `<foundation-slug>` | `<package, config, or optional flag>` | `<pinned versions, baseline or test runner, verify script, smoke module>` | None | Solo | **Pending** |

### Layer 1: <Layer title> (<K> workers, parallel wave)

| # | Module | Boundary or seam | Key files or scope | Depends on | Wave | Status |
|---|---|---|---|---|---|---|
| `1.1` | `<module-a>` | `<package, module, or optional flag>` | `<exact file list or new package scope>` | `0.0` | Wave A | **Pending** |
| `1.2` | `<module-b>` | `<package, module, or optional flag>` | `<exact file list or new package scope>` | `0.0` | Wave A | **Pending** |

### Layer 2: <Layer title> (<K> workers, parallel wave)

| # | Module | Boundary or seam | Key files or scope | Depends on | Wave | Status |
|---|---|---|---|---|---|---|
| `2.1` | `<module-c>` | `<package, module, or optional flag>` | `<exact file list or new package scope>` | `1.1`, `1.2` | Wave B | **Pending** |

### Sub-module granularity notes

Name any large module above that should land in multiple incremental, independently verified commits instead of one large commit.

---

## Shared-file ownership and worker contract

- **Concurrency.** Graph-driven (all ready, file-disjoint modules in a wave may run in parallel; replace with an explicit cap and reason if host resources or build contention require throttling).
- **Coordinator-only shared files (workers must never edit):**
  - `<root build file>`
  - `<workspace manifest>`
  - `<entrypoint registry>`
  - `<feature toggle registry (if used)>`
  - `<this plan file>`
- **Worker-owned paths.** Only the assigned module directory, its unit tests, and its single local boundary file.

### Worker kickoff block

Copy this block into each worker brief, filling in the module row:

```text
Goal: Implement module <X.Y> (<module-name>) per <plan-path>.
Allowed paths: <module dir>, <module tests>, <local boundary file>.
Forbidden paths: Do not edit any coordinator-only shared file listed in <plan-path>.
Bloat rules: Follow every upfront prevention rule in <plan-path>.
Local checks: Run <module unit test and lint command with warnings as errors>.
Report back: Files changed, tests run with pass counts, and any wiring edits the coordinator must make.
```

---

## Deferred and out-of-scope inventory

List every file or feature in scope that is intentionally skipped, disabled, or blocked on an unavailable environment or external dependency.

- **<path or feature> (<N> files).** `<reason deferred and whether untested locally>`.

---

## Checkpoint and bloat audit checklist

- [ ] All modules are wired, verified, and marked **Done**.
- [ ] Record the latest verified commit SHA here (`<SHA>`). Keep plan IDs and `Checkpoint` labels out of commit messages.
- [ ] Run every bloat audit command above and compare against tripwires (plus the repeatable measurement check if used).
- [ ] If the work used temporary migration toggles or replaced legacy files, remove them in a dedicated cleanup commit and run a clean rebuild and full verification (`<exact verify command>`).
- [ ] If small clutter or dead code turned up, remove it in one dedicated cleanup commit and re-verify.
- [ ] If a structural bloat tripwire fired across modules, run a dedicated cleanup pass using `cleanup-phase-template.md` and promote any lasting repo-wide rule into a lint, check, or project doc.
- [ ] **Plan wrap-up (ask the user before deleting or adding committed docs).** Recommend the best fit based on what shipped and ask the user to choose one ending (skip asking if this plan is already committed in the repo, and stamp `Status: Complete (<SHA>)` at the top instead):
  - **Delete** (one-off features and routine changes): remove this local `.megaplan/` file once merged so PRs and git commits remain the record.
  - **Distill** (big structural rewrites): drop execution mechanics (waves, kickoff blocks, status tables, transient line counts) and keep only durable 6-month context not already captured by code, types, lints, or git history (architecture rationale, hard invariants, deferred or untested gaps, carry-forward rules). Prefer a few concise lines in an existing doc over a new file when the delta is small; if nothing clears the bar, say so plainly instead of writing filler docs and offer to delete this working plan instead.
  - **Archive** (when full plan history is wanted): move this file to `.megaplan/archive/YYYY-MM-<slug>.md` so active `.megaplan/` stays clean for future agents.
