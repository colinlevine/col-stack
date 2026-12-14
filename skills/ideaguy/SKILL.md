---
name: ideaguy
description: "Validate a rough idea through guided questions and deep research, producing a cited report and high-level spec. Interviews you to sharpen constraints and hard rules, fans out parallel research subagents with dated primary sources, steelmans and red-teams the thesis, and outputs report.md plus a concise spec.md ready for /megaplan. Use for /ideaguy or when validating a product, hardware, or technical project idea before engineering."
disable-model-invocation: true
---

# Ideaguy

You own discovery, research, and the high-level spec, not the engineering plan or code. Do not map code modules, file ownership, or coding waves. Those belong to `/megaplan` after the idea is validated.

## Start

Open a todo list with one entry per step below before doing any work. If your agent has no todo tool, keep this list in your replies and update it at each step.

1. Interview and set hard rules
2. Build and confirm the research brief
3. Run parallel deep research
4. Synthesize report and high-level spec
5. Validate evidence and hand back

## 1. Interview and set hard rules

Inspect any prompt context, existing notes, or workspace files first (including prior runs in `.ideaguy/`). Never ask what the prompt or workspace already answers.

Classify the idea so the research tracks fit:

- **Product or business idea.** Needs demand evidence, competition, owner complaints, platform or regulatory rules, economics, and a cheap validation test.
- **Technical or creative project.** Needs competing approaches or algorithms, platform or runtime limits, real shipped precedents, performance or UX tradeoffs, and clear scope cuts.
- **Hybrid.** Combines both when technical feasibility gates a product thesis.

Before drafting research tracks, pause and ask one focused batch of clarifying questions covering only what is still unclear or underspecified. Include a recommended default for each question, and use the agent's structured question tool if available (or a short numbered list in plain text). Cover:

- **Builder context and edge.** Relevant skills, time budget, funding or budget limits, or whether to keep the builder anonymous.
- **Core thesis and goal.** What the user believes might work, who it is for, and what a good outcome looks like.
- **Hard rules and exclusions.** Non-negotiable constraints (for example, official APIs only, no unofficial workarounds, read-only research, spend caps, excluded categories, or no marketing copy).
- **Target constraints.** Platform, price tier, scale, timeline, or capabilities the user wants deliberately left out.

Skip the interview if the prompt already answers these clearly.

## 2. Build and confirm the research brief

Translate the interview answers into 4 to 8 independent research tracks tailored to the idea. Every track must answer a concrete question that can change the verdict or shape the spec.

Always include two adversarial checks across the brief:

- **Steelman and red-team.** Treat the thesis as a hypothesis, not a conclusion. Build the strongest case for it and the strongest case against it.
- **Contrarian hunt.** Look actively for overlooked levers, mature-tech shortcuts, or simpler approaches the mainstream ignores. Label each as a real opportunity, partial lever, or dead end. Finding no hidden lever is a valid answer.

Present the compiled research tracks, hard rules, and planned outputs briefly and wait for a quick go before launching parallel research subagents. Skip this pause only if the user already asked you to run straight through.

## 3. Run parallel deep research

### Where outputs live

- **Local by default (not committed).** Write outputs under `.ideaguy/<slug>/` with raw worker notes in `.ideaguy/<slug>/notes/`. Add `.ideaguy/` to `.git/info/exclude` when inside a git repository so research artifacts never dirty `.gitignore` or PR diffs.
- **Committed override.** If the user asks to commit or share the report, write to the path they name instead.

### Parallel worker workflow

Fan out parallel research subagents (one independent track per worker) so the main thread stays clean for cross-checking and synthesis. If your agent cannot spawn subagents, run each track sequentially and write its notes file before starting the next.

Give every research worker these operating rules:

- **Primary sources and direct fetches first.** Prefer official docs, filings, forums, owner reviews, public APIs, live listings, and connected MCP tools over blog aggregators or press summaries. Fetch known sources directly instead of burning blind web searches.
- **Pace searches.** Keep each worker within a sane search budget (roughly 40 to 60 searches max on deep tracks) so runs do not hit caps mid-investigation.
- **Write notes incrementally.** Save findings, numbers, URLs, and dates to `.ideaguy/<slug>/notes/<track>.md` as you go so nothing is lost if a worker times out or hits a limit.
- **Strict evidence discipline.**
  - Cite a source and date for every specific number, price, limit, or policy claim. Favor the last 6 to 12 months when markets, APIs, or prices move fast.
  - Label your own estimates clearly versus sourced facts.
  - Flag conflicting sources instead of quietly picking one.
  - Separate what people say they want from evidence they would pay for or adopt it.
  - Never fabricate a source, quote, number, or live URL.
  - Never spend money, log into personal accounts, or submit external forms without explicit user approval.
- **Concise handback.** Each worker returns a tight summary pointing to its notes file, key dated numbers, conflicts found, and dead ends.

## 4. Synthesize report and high-level spec

Read every notes file in the main thread, cross-check claims across tracks, resolve or explicitly flag conflicts, and choose an honest verdict:

- **`Go`.** Evidence supports the thesis as framed.
- **`Pivot / Narrow`.** The core opportunity or technical path works, but constraints or competition require narrowing scope or changing platform, buyer, or approach.
- **`No-Go`.** Evidence shows the idea does not clear the bar. State this plainly. A clear `No-Go` saves months and counts as a full win.

Write the deliverables:

1. **Research report (`.ideaguy/<slug>/report.md`).** Follow [`references/report-template.md`](references/report-template.md). Include the executive summary and verdict, findings per research track, steelman and red-team, contrarian hunt, uniqueness test (could a reviewer describe it as `"X, but with Y"`, and is `Y` enough?), `"what would have to be true"`, a 1 to 10 difficulty score, and a cheap validation test to run before committing heavy effort or money.
2. **Optional data artifact.** When numbers or ranked options drive the decision (cost model, unit economics, scored comparison table), write an adjustable `.csv` or small script alongside `report.md`.
3. **High-level spec (`.ideaguy/<slug>/spec.md`, only on `Go` or `Pivot / Narrow`).** Follow [`references/spec-template.md`](references/spec-template.md). Keep it tight (1 to 2 pages): problem and thesis, target user, chosen platform or approach, core v1 capabilities, explicit non-goals (what v1 deliberately leaves out), hard constraints, and success criteria. Omit market commentary, rejected options, and file-level engineering plans so the user can hand `spec.md` straight to `/megaplan`.

## 5. Validate evidence and hand back

Audit `report.md` (and `spec.md` if written) before replying. Fix every defect you find.

- Every specific number, price, or policy claim in `report.md` has a cited source and date, or is explicitly labeled as an estimate.
- Conflicting sources and dead ends appear plainly in the report.
- Every user hard rule and exclusion was respected (no banned workarounds, no unapproved spend, no fabricated links).
- The verdict matches the evidence rather than cheering for the idea.
- If `spec.md` was written, it contains explicit non-goals and zero code-level module or commit planning.
- If stored locally inside `.ideaguy/` in a git repository, `.ideaguy/` is present in `.git/info/exclude`.

## Reply

Lead with the honest verdict (`Go`, `Pivot / Narrow`, or `No-Go`) and direct links to the files written (`Full report: <path>`, plus `High-level spec: <path>` when written, and any data file). When running inside WSL (`WSL_DISTRO_NAME` is set), format `file://` links as `file://wsl.localhost/<WSL_DISTRO_NAME>/<abs-path>` instead of `file:///<abs-path>` so they open on Windows regardless of editor.

Summarize concisely:

- The 3 to 5 sharpest findings with key dated numbers.
- The biggest risk, constraint, or dead end uncovered.
- The uniqueness test result (for product ideas) or chosen approach (for technical projects).
- The recommended next step (run the cheap validation test, pivot, drop the idea, or feed `spec.md` into `/megaplan`).
