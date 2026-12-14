# Phase <N>.5: <Cleanup and consolidation title>

> Back to master plan: [`PLAN.md`](PLAN.md) (adjust path if stored in a subdirectory)
>
> **Status.** Planned (`0/<M>` checkpoints, triggered by bloat audit at checkpoint `<commit SHA>`)

---

## Baseline forensics

Record measured numbers before changing a single line. Every checkpoint targets a measured root cause from the bloat categories that tripped.

| Bloat category and metric | Baseline (`<commit SHA>`) | Root cause identified | Target | Achieved |
|---|---:|---|---:|---:|
| `<Glue and translation layers, e.g., adapter LOC ratio>` | `<measured value>` | `<concrete cause>` | `<target>` | *Pending* |
| `<Duplicated contracts and boilerplate, e.g., duplicate schema or config count>` | `<measured value>` | `<concrete cause>` | `0` | *Pending* |
| `<Transitional and dead code, e.g., leftover toggles or unused files>` | `<measured value>` | `<concrete cause>` | `0` | *Pending* |
| `<Build, artifact, and dependency inflation, e.g., build time, bundle or binary size, or dep count>` | `<measured value>` | `<concrete cause>` | `<target>` | *Pending* |

---

## Hard constraints

State what must not change during cleanup:

1. Protected paths, public APIs, and test suites remain byte-for-byte unchanged.
2. Architectural boundaries and forbidden-dependency rules remain enforced.
3. Every checkpoint passes the full verification script before landing on `main`.

---

## Dependency graph

```mermaid
flowchart TD
    P<N>5_0["P<N>.5.0 Layer 0: Build hygiene and shared generator or abstraction"]

    %% Layer 1: Independent high-ROI subsystem cleanup (parallel wave)
    P<N>5_0 --> P<N>5_1["P<N>.5.1 Clean up <subsystem-a> (<baseline> -> <target>)"]
    P<N>5_0 --> P<N>5_2["P<N>.5.2 Clean up <subsystem-b> (<baseline> -> <target>)"]

    %% Final layer: Dead-code pruning, full verify, measurements
    P<N>5_1 --> P<N>5_DONE["P<N>.5.3 Prune dead code, full verify, measurements, checkpoint commit"]
    P<N>5_2 --> P<N>5_DONE
```

---

## Checkpoint order and status tracker

### Layer 0: Build hygiene and structural automation (coordinator solo, 0 workers)

Automate away duplicated contracts and boilerplate first (such as schema or type generators, shared configs, or build-graph fixes) so every downstream cleanup wave deletes hand-written code instead of shuffling it.

| # | Checkpoint | Scope and deliverables | Depends on | Wave | Status |
|---|---|---|---|---|---|
| `P<N>.5.0` | `<build-hygiene-and-automation>` | `<fix build or dependency graph, add deterministic generator or shared module, verify full suite>` | `Phase <N> checkpoint` | Solo | **Pending** |

### Layer 1: High-ROI subsystem cleanup (<K> workers, parallel wave)

| # | Checkpoint | Target files and scope | Expected reduction | Depends on | Wave | Status |
|---|---|---|---|---|---|---|
| `P<N>.5.1` | `cleanup-<subsystem-a>` | `<exact files, generated contracts, collapsed glue>` | `<X -> Y LOC (-Z%)>` | `P<N>.5.0` | Wave A (2-way) | **Pending** |
| `P<N>.5.2` | `cleanup-<subsystem-b>` | `<exact files, removed shims or dead flags, simplified modules>` | `<X -> Y LOC (-Z%)>` | `P<N>.5.0` | Wave A (2-way) | **Pending** |

### Final layer: Pruning, verification, and measurements (coordinator)

| # | Checkpoint | Scope and deliverables | Depends on | Wave | Status |
|---|---|---|---|---|---|
| `P<N>.5.3` | `prune-verify-and-measure` | `<prune dead files and unused dependencies, run full verify, run before-and-after measurements, update forensics table, land checkpoint commit>` | `P<N>.5.1`, `P<N>.5.2` | Solo | **Pending** |

---

## Carry-forward standards locked in for Phase <N+1>

Copy these rules into `PLAN.md` once the final cleanup checkpoint commit lands so future phases never reintroduce the bloat:

1. `<Structural rule 1, e.g., every shared schema or contract comes from one source with a CI drift check>`
2. `<Structural rule 2, e.g., new features avoid extra translation layers and keep one clear owner for shared state>`
3. `<Structural rule 3, e.g., new dependencies, build flags, and bundle or artifact budgets are checked automatically in CI>`
