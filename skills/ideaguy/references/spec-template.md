# <Project or product name> spec

> Source research: [`report.md`](report.md)
>
> High-level spec only (what to build, what to leave out, and hard constraints). Hand this file to `/megaplan` when ready to design the engineering plan.

---

## Problem and thesis

Two to three sentences stating the user problem, the chosen angle, and why this version is worth building.

---

## Target user

Name the specific primary user and the concrete scenario where they use this. Exclude secondary audiences for v1.

---

## Chosen approach

State the winning platform, architecture, or core design decision from `report.md` and the one-line reason it beat alternatives. Do not re-litigate rejected paths here.

---

## Core v1 capabilities (in scope)

List the 3 to 7 capabilities required for a credible first version:

1. `<capability 1>`
2. `<capability 2>`
3. `<capability 3>`

---

## Explicit non-goals (deliberately left out of v1)

List every tempting feature, platform, or integration cut from v1 so downstream planning does not smuggle it back in:

- `<non-goal 1 and one-line reason>`
- `<non-goal 2 and one-line reason>`

---

## Hard constraints and rules

List every non-negotiable rule from the interview and research:

- `<legal, API, platform, or policy boundary>`
- `<performance, latency, battery, budget, or cost ceiling>`
- `<durability, privacy, offline, or compatibility requirement>`

---

## Success criteria

Define the observable outcomes that prove v1 works for the target user (not internal code details):

- `<observable criterion 1>`
- `<observable criterion 2>`
- `<observable criterion 3>`

---

## Open questions before engineering

List any product or preference call still waiting on the user before running `/megaplan` (or write `None` if settled).
