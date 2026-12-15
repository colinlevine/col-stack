# Phase <N>: <Phase title>

> Back to master plan: [`PLAN.md`](PLAN.md) (adjust path if stored in a subdirectory)
>
> **Status.** Planned (`0/<M>` modules, `<F>` active files, `<D>` deferred)

---

## Dependency graph

State the total files or components in this phase, how many are active, how many are dead stubs to delete, and how many are deferred.

```mermaid
flowchart TD
    P<N>_0["P<N>.0 Layer 0: Baseline or Test Runner, Verify Script, Smoke Check"]

    %% Layer 1 (Parallel wave, file-disjoint modules)
    P<N>_0 --> P<N>_1["P<N>.1 <module-a> (<scope summary>)"]
    P<N>_0 --> P<N>_2["P<N>.2 <module-b> (<scope summary>)"]

    %% Layer 2 (Next wave after Layer 1 merges)
    P<N>_1 --> P<N>_3["P<N>.3 <module-c> (<scope summary>)"]
    P<N>_2 --> P<N>_3

    %% Convergence: Verified Milestone and Bloat Audit
    P<N>_3 --> P<N>_DONE["Phase <N> Audit (record verified SHA, audit tripwires, cleanup if needed)"]
```

---

## Module order and status tracker

### Layer 0: Foundations and verification gate (coordinator solo, 0 workers)

| # | Module | Boundary or seam | Scope and deliverables | Depends on | Wave | Status |
|---|---|---|---|---|---|---|
| `P<N>.0` | `<foundation-slug>` | `<package, config, or optional toggle>` | `<pinned versions, baseline or test runner, verify script, smoke module>` | `<prior phase or none>` | Solo | **Pending** |

### Layer 1: <Layer title> (<K> workers, parallel wave)

| # | Module | Boundary or seam | Key files or scope | Depends on | Wave | Status |
|---|---|---|---|---|---|---|
| `P<N>.1` | `<module-a>` | `<package, module, or optional flag>` | `<exact file list or new package scope>` | `P<N>.0` | Wave A (2-way) | **Pending** |
| `P<N>.2` | `<module-b>` | `<package, module, or optional flag>` | `<exact file list or new package scope>` | `P<N>.0` | Wave A (2-way) | **Pending** |

### Layer 2: <Layer title> (<K> workers, parallel wave)

| # | Module | Boundary or seam | Key files or scope | Depends on | Wave | Status |
|---|---|---|---|---|---|---|
| `P<N>.3` | `<module-c>` | `<package, module, or optional flag>` | `<exact file list or new package scope>` | `P<N>.1`, `P<N>.2` | Wave B (Solo) | **Pending** |

### Sub-module granularity notes

Name any large module above that should land in multiple incremental, independently verified commits instead of one large commit.

---

## Shared-file ownership and worker contract

- **Concurrency.** Graph-driven (all ready, file-disjoint modules in a wave may run in parallel; replace with an explicit cap and reason if host resources or build contention require throttling).
- **Coordinator-only shared files (workers must never edit):**
  - `<root build file>`
  - `<workspace manifest>`
  - `<feature toggle registry (if used)>`
  - `<entrypoint registry>`
  - `<plan files (PLAN.md, phase<N>-<slug>.md)>`
- **Worker-owned paths.** Only the assigned module directory, its unit tests, and its single local boundary file.
- **Commit messages.** Describe the actual subsystem and change, never plan IDs, phase numbers, layer labels, wave tags, or `Checkpoint`.

### Worker kickoff block

Copy this block into each worker brief, filling in the module row:

```text
Goal: Implement module <P<N>.X> (<module-name>) per <phase-doc-path>.
Allowed paths: <module dir>, <module tests>, <local boundary file>.
Forbidden paths: Do not edit any coordinator-only shared file listed in <phase-doc-path>.
Bloat rules: Follow every upfront prevention rule and carry-forward standard in <master-plan-path>.
Local checks: Run <module unit test and lint command with warnings as errors>.
Report back: Files changed, tests run with pass counts, and any wiring edits the coordinator must make.
```

---

## Deferred and out-of-scope inventory

List every file or feature in this subsystem that is intentionally skipped, disabled, or blocked on an unavailable environment or external dependency. Never leave files unaccounted for.

- **<path or feature> (<N> files).** `<reason deferred, target phase, and whether untested locally>`.

---

## Architectural notes

Record phase-specific boundary rules, determinism requirements (such as fixed seeds, frozen clocks, or reproducible test fixtures), and external dependency boundaries.

---

## Checkpoint and bloat audit checklist

- [ ] All modules in this phase are wired, verified, and marked **Done**.
- [ ] Record the latest verified commit SHA in `PLAN.md` (keep plan IDs and `Checkpoint` labels out of commit messages).
- [ ] Run every bloat audit command from `PLAN.md` and compare against tripwires (plus the repeatable measurement check if used).
- [ ] If this phase used temporary migration toggles or replaced legacy files, remove them in a dedicated cleanup commit and run a clean rebuild and full verification (`<exact verify command>`).
- [ ] If small clutter or dead code turned up, remove it in one dedicated cleanup commit and re-verify.
- [ ] If a structural bloat tripwire fired across modules, trigger a `Phase <N>.5` cleanup plan before moving on.
