# <Project name> master plan

One sentence stating what this plan delivers, whether it targets a new repository or an existing codebase, and what stays unchanged.

Use this multi-file template only when a plan crosses the split threshold (3+ phases, 15+ modules, or user-requested phase docs). Keep phase docs alongside this file in `.megaplan/<slug>/` when local, or in the repo's committed plan directory when shared.

---

## Mode, baseline, and target environment

- **Mode.** New project | Existing codebase rewrite or migration | Multi-phase feature build
- **Pinned baseline or stack.** Upstream commit SHA, toolchain versions, runtime versions, and key build flags (or target stack and versions for a new project)
- **Host environment.** OS, CPU architecture, core count, RAM, and any platform limits (name anything that cannot build or run locally)
- **Verification baseline.** Where golden hashes, test counts, or acceptance fixtures live

---

## Phase roadmap and status

| Phase | Target scope | Verification baseline | Detailed plan | Status |
|---|---|---|---|---|
| **Phase 1** | `<subsystem or milestone>` (`<N>` files or modules) | `<exact verify command and baseline coverage>` | [`phase1-<slug>.md`](phase1-<slug>.md) | **Planned** (`0/<M>` modules) |
| **Phase 2** | `<next subsystem>` | `<baseline coverage>` | *Pending* | **Pending** |

---

## Architecture and ground rules

1. **Protected paths and hard invariants**
   - List read-only paths (baselines, public API contracts, upstream test suites, vendored dependencies) or architectural boundaries for a new project (layering rules, safety lints, forbidden dependencies).
   - State the exact pre-commit check command that enforces these invariants.
2. **Module boundary and safety rules**
   - Name where core logic lives, where external adapters or boundary layers live, and what lint, typecheck, or compiler rules apply (for example, warnings treated as errors).
3. **Coexistence toggles (optional; use only when migrating or replacing an existing system side by side)**
   - Name the toggle file and flag pattern that lets old and new implementations coexist until replaced code is removed.
4. **Parallel waves and shared-file ownership**
   - **Layer 0.** Coordinator runs solo (zero workers) to land pinned versions, the verification script, baselines (or test runner), optional migration toggles, and one tiny end-to-end smoke check.
   - **Layer 1 and above.** Run up to as many concurrent workers as the current wave has independent, file-disjoint modules (set a numeric cap here only if host CPU, RAM, build cache contention, or rate limits require throttling). Workers edit only their assigned module directory, tests, and local boundary file.
   - **Coordinator-only shared files.** List the exact shared files (root build configs, workspace manifests, toggle registries if used, entrypoint exports, and plan files).
   - **Wire and verify one module at a time.** Integrate one finished module, run unit tests with warnings as errors, run the verification script, commit on the working branch, and update the phase doc and master plan (on disk in `.megaplan/` when local, or in the same commit when committed). Do not run bloat audits on individual module commits.
   - **Commit messages.** Describe the actual subsystem and change (such as `feat(parser): add streaming lexer`), never plan-internal IDs, phase numbers, layer labels, wave tags, or `Checkpoint` (no `Phase 2`, `W2`, `L0`, or `P1.2`). Git history outlives the plan file.
5. **Repeatable measurement check (omit if performance and size are not constraints)**
   - Name the single measurement script, fixed named profiles, and output file (`BENCHMARKS.md`) used at plan or phase checkpoints.
6. **Checkpoint and bloat cleanup (end of plan or major phase)**
   - Once all modules in the plan (or major phase) pass full verification:
     1. Record the latest verified commit SHA in the roadmap table (keep plan IDs and `Checkpoint` labels out of commit messages).
     2. Run the bloat audit commands below and any measurement check. If this phase used temporary migration toggles or replaced legacy files, remove them in a dedicated cleanup commit and run a clean rebuild and full verification.
     3. If small drift or dead code turns up, remove it in one dedicated cleanup commit and re-verify.
     4. If a structural bloat tripwire fires across modules, insert a `Phase <N>.5` cleanup phase before moving on.
     5. Prefer recording verified commit SHAs in the roadmap table over creating git tags unless the repo explicitly uses milestone tags.
7. **End-of-plan wrap-up (ask the user once all phases finish)**
   - Once the final phase and bloat audit complete, recommend the best fit based on what shipped and ask the user to choose (skip asking if this plan is already committed in the repo, and stamp `Status: Complete (<SHA>)` at the top instead):
     - **Delete** (one-off or routine multi-step work): remove the local `.megaplan/<slug>/` folder once merged.
     - **Distill** (big structural rewrites): drop execution mechanics (waves, kickoff blocks, status tables, transient line counts) and keep only durable 6-month context not already captured by code, types, lints, or git history (architecture rationale, hard invariants, deferred or untested gaps, carry-forward rules). Prefer a few concise lines in an existing doc over a new file when the delta is small; if nothing clears the bar, say so plainly instead of writing filler docs and offer to delete `.megaplan/<slug>/` instead.
     - **Archive** (when full plan history is wanted): move `.megaplan/<slug>/` to `.megaplan/archive/YYYY-MM-<slug>/` so active `.megaplan/` stays clean for future agents.

---

## Bloat risk register and tripwires

Instantiate concrete prevention rules, measurable tripwires, and runnable audit commands for this repo's stack from these four categories before Layer 1 begins.

| Bloat category | Upfront prevention rule | Numeric tripwire | Audit command |
|---|---|---|---|
| **Glue and translation layers** | `<stack-specific rule for adapters, wrappers, mappers, or boundary shims>` | `<e.g., glue LOC <= 25% of core LOC>` | `<exact check command>` |
| **Duplicated contracts and boilerplate** | `<stack-specific rule for generating or sharing types, schemas, configs, or module setup>` | `<e.g., 0 hand-copied contract definitions>` | `<exact check command>` |
| **Transitional and dead code** | `<stack-specific rule for removing compatibility shims, temporary flags, unused helpers, or replaced files>` | `<e.g., 0 expired toggles or unused modules after cleanup>` | `<exact check command>` |
| **Build, artifact, and dependency inflation** | `<stack-specific rule for dependency approvals, build or test speed, bundle or binary size, or runtime overhead>` | `<e.g., clean build time and artifact size <= baseline + 10%>` | `<exact measurement command>` |

---

## Carry-forward standards

Lock lessons learned from completed phases or `Phase <N>.5` cleanup phases here so later phases follow them from day one.

- *(Empty until Phase 1 completes or a cleanup phase records new rules.)*

---

## Coordinator execution loop

For every module in an active phase:

1. Check that every upstream dependency in `phase<N>-<slug>.md` is marked **Done**.
2. Launch parallel workers for ready, file-disjoint modules in the current wave (respecting any resource cap in the phase doc) using the worker kickoff block.
3. When a worker returns, review its diff and verify it edited zero coordinator-only files.
4. Wire **one** module into the shared files, run the full Layer 0 verification script, and confirm zero warnings and zero protected-path drift.
5. Commit the wired module, and update `phase<N>-<slug>.md` and `PLAN.md` (on disk when local in `.megaplan/`, or in the same commit when committed).
6. Repeat until all modules land, then run the checkpoint and bloat-audit node.
