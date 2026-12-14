# <Idea title> research report

- **Date.** `<YYYY-MM-DD>`
- **Verdict.** `Go` | `Pivot / Narrow` | `No-Go`
- **Difficulty score.** `<1-10>` (`<one-line reason>`)
- **High-level spec.** [`spec.md`](spec.md) *(present only when verdict is `Go` or `Pivot / Narrow`; omit on `No-Go`)*
- **Raw notes.** `notes/`

---

## Executive summary

Three to five plain sentences stating the thesis tested, the verdict, the decisive piece of evidence, and the recommended next move.

---

## Context and hard rules

- **Builder profile and edge.** `<skills, time, budget, or anonymous>`
- **Thesis tested.** `<hypothesis framed neutrally>`
- **Hard rules and exclusions.** `<every non-negotiable constraint>`

---

## Research findings

One subsection per research track from the brief. Cite a source URL and date for every specific number, price, or policy claim. Label estimates clearly. Flag conflicting sources instead of quietly picking one.

### 1. <Track 1 title>

- `<key finding with [source](url) (YYYY-MM)>`
- `<conflicts, caveats, or labeled estimate>`

### 2. <Track 2 title>

- `<key finding with [source](url) (YYYY-MM)>`

*(Repeat for each track.)*

---

## Steelman and red-team

### Strongest case for the idea (steelman)

- `<concrete evidence-backed argument>`

### Strongest case against the idea (red-team)

- `<concrete evidence-backed failure mode or blocker>`

---

## Contrarian hunt

Evaluate non-obvious levers, mature-tech shortcuts, or simpler angles the mainstream ignores. If none hold up, say so plainly.

| Lever investigated | Verdict | Evidence and why |
|---|---|---|
| `<overlooked approach 1>` | `Real` / `Partial` / `Dead end` | `<quantified or sourced reason>` |
| `<overlooked approach 2>` | `Real` / `Partial` / `Dead end` | `<quantified or sourced reason>` |

---

## Uniqueness test and positioning

*(Include for product or public-facing ideas; replace with **Chosen approach vs. alternatives** for internal technical projects.)*

- **One-line reviewer description.** `<how an outside reviewer would summarize it>`
- **Closest competitor or precedent.** `<name and link>`
- **"X, but with Y" check.** `<what X is, what Y is, and whether Y is enough to win>`

---

## What would have to be true

List the 3 to 5 concrete conditions required for this idea to succeed, and mark each as `Met`, `Unproven`, or `Blocked` based on the evidence above.

1. `<condition 1>` (`Met` / `Unproven` / `Blocked`)
2. `<condition 2>` (`Met` / `Unproven` / `Blocked`)
3. `<condition 3>` (`Met` / `Unproven` / `Blocked`)

---

## Cheap validation test

*(Before writing production code or paying for tooling, what is the cheapest real test of the riskiest assumption?)*

- **Assumption tested.** `<the single riskiest unproven condition>`
- **Budget and time cap.** `<e.g., under $X or 1 weekend>`
- **Method.** `<concrete steps to run the test>`
- **Pass bar.** `<falsifiable number or observable outcome that justifies moving to /megaplan>`
