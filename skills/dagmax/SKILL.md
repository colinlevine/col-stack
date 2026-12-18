---
name: dagmax
description: "Extend /megaplan to maximize parallel worker fan-out over the dependency graph with zero file overlap. Keeps architecture and Layer 0 minimal, schedules every independent module in its earliest valid wave, and removes conservative concurrency caps. Use for /dagmax when you want maximum safe multi-agent parallelism."
disable-model-invocation: true
---

# Dagmax

Follow [`/megaplan`](../megaplan/SKILL.md) (and its templates under `../megaplan/references/`), applying the execution-scheduling overrides below. You still own the plan, not the implementation. Write and validate the plan files, then wait for user approval before execution.

## Missing `/megaplan` fallback

Check whether `../megaplan/SKILL.md` exists on disk before planning. If it is missing, tell the user that `/dagmax` extends `/megaplan` and ask which option they want (using the agent's structured question tool if available, or a short numbered list):

1. **Install `/megaplan` for you now** (run `npx skills add colinlevine/col-stack --skill megaplan`), then continue with the full `/dagmax` workflow.
2. **Pause so you can install it yourself** and re-run `/dagmax` once installed.
3. **Continue without `/megaplan`**, building a standalone DAG-maximized plan using only the rules below (minimal architecture, solo Layer 0 verification gate, ASAP parallel waves, exclusive file ownership, and a final audit).

## DAG-maximization overrides

These rules override only the wave-scheduling and concurrency defaults in `/megaplan`. Keep all other `/megaplan` rules intact (grounding, solo Layer 0 verification gate, shared-file coordinator ownership, bloat tripwires, clean git commit messages, and plan wrap-up).

- **Keep the architecture and Layer 0 minimal.** Design the codebase layout, module boundaries, and solo Layer 0 the exact same clean, minimal way you would under `/megaplan`. Never split cohesive code into extra files, registries, or wrapper shells just to manufacture more parallel workers.
- **Schedule every module as early as possible (ASAP leveling).** Over that natural architecture, assign each module to the earliest wave where its real compile, type, or behavioral dependencies are met (including modules that can be authored against existing headers, interfaces, or contracts). Never hold an independent module back in a later wave for conceptual grouping.
- **Only split a bottleneck when the seam is real.** Extract a shared core into an earlier wave only when multiple downstream subsystems genuinely reuse it and would otherwise serialize on a single large critical-path module, never for cosmetic parallelism.
- **Spawn one worker per independent module, with zero artificial throttling.** Do not throttle concurrency for "coordinator review bandwidth" or convenience, and never cap a wave at 1 when two or more file-disjoint modules are ready. Launch every non-overlapping module in a wave concurrently. Set a numeric cap only for a proven physical ceiling (host OOM, exclusive hardware lock, or hard API rate limit), and record that exact limit in the plan.
- **Parallelize investigation before wave planning.** When diagnosing bugs, performance regressions, or unfamiliar subsystems in an existing codebase, fan out parallel read-only subagents across independent angles instead of investigating sequentially.
- **Prove zero overlap in every wave.** Include an explicit **Exclusive file ownership** column (exact files or directories) in each wave's module table. Verify before replying that no two modules in the same wave share any path, and that every shared manifest, build config, toggle registry, and entrypoint remains coordinator-only.
- **Report the wave shape up front.** State the exact wave fan-out sequence and critical-path depth in both the plan header and your reply (for example, `3 waves (5 -> 4 -> 2), 11 parallel workers, max depth 3`, or `2 waves (8 -> 4), 12 parallel workers`).
