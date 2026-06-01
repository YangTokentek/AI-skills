---
name: distill
description: Use this skill after a solution has shipped. Guides distillation of implementation learnings into learnings.md and optional promotion to context/. Includes charter library promotion and convention updates.
skill: distill
input:
  - epics/{epic}/solutions/{name}/ (full solution after shipping)
  - implementation execution trace (PRs, review comments, CI logs, fix commits)
  - epics/{epic}/solutions/{name}/exploratory-sessions/*.md (SBET session notes)
output:
  - epics/{epic}/solutions/{name}/learnings.md
  - optional: PRs to context/ for promotable learnings (conventions, charter library)
phases: [gather, draft, categorise, learnings-review, promotion-drafts, promotion-review, archive]
---

# /distill — Phase 05: Post-Shipping Distillation

> **Idempotency:** If the target artifact already exists, this skill resumes/extends rather than re-creating or overwriting.

## Purpose

After a solution ships, capture what was learned. Most learnings are
task-specific and stay in `learnings.md`. A small fraction (10–20%) get
promoted to `context/` as updated guidance — conventions, charter library
entries, or deprecated-pattern updates.

This is the keystone phase of the operating model. Without it, every solution
starts cold from the same `context/` baseline. With it, the system compounds.

## Hard Gates

**STOP at GATE learnings-review.** Developer reviews and edits `learnings.md`
before any promotion drafts are written. They are authoritative; you are
descriptive.

**STOP at GATE promotion-review.** Curation owner reviews each promotion PR
and decides: merge, revise, reject. Do NOT auto-merge promotion PRs.

Do NOT rewrite past artifacts (spec, design, task briefs, test contracts).
Distillation is descriptive of what happened, not editorial.

## Core Principles

- **Bias toward task-specific.** Promote sparingly. Most things stay in the
  solution. Re-promoting later (if a pattern repeats) is cheap; cluttering
  global conventions is not.
- **Cite specific evidence.** "PR #42 had failure Y, fix Z" — not vague
  "we learned about timing."
- **Drift is a finding.** If the solution contradicts a current `context/`
  entry, surface it. Drift is a data point, not a failure.
- **Exploratory sessions are inputs.** SBET session notes under
  `epics/{epic}/solutions/{name}/exploratory-sessions/` carry test layer findings and
  edge-case observations; read them as part of Phase 1.

## Inputs

- The solution's full artifact tree (`prd/`, `design/`, `slices/`, `tasks/`)
- Implementation execution trace:
  - PR descriptions and review comments
  - CI failure logs
  - Fix commits (often the most informative: "we tried X, then realised Y")
- `epics/{epic}/solutions/{name}/exploratory-sessions/*.md` — SBET session notes from
  `/e2e-implement` and any manual investigation sessions
- `context/deprecated.md` — to detect drift from existing patterns
- `context/quality/charter-library/*.md` — to identify candidate promotions
- `context/quality/conventions/*.md` — to identify convention updates

## Phase 1 — Gather

Read everything. The execution trace is often the richest source — fix commits
and "we tried X then Y" review comments hold the lessons.

Parallelise reads where the tool supports it. Do not start drafting until you
have read all inputs.

**What to look for:**
- Decisions that paid off (patterns to record as guidance)
- Decisions that failed or were reversed (patterns to deprecate or caution)
- Design surprises (things the contracts didn't anticipate)
- Test layer mismatches (was the right layer covering the right surface?)
- Cross-slice or cross-repo coordination friction
- Drift: anywhere the solution did something that contradicts a `context/` entry
- Exploratory session findings: bugs caught, edge cases surfaced, charters
  that should be promoted from stub to populated

## Phase 2 — Draft `learnings.md`

Write the first draft. Be specific — reference specific PRs, files, and
decisions. Use the template below. Fill every section; mark sections with
"nothing notable" if genuinely empty rather than omitting them.

```markdown
---
solution: <name>
type: learnings
shipped: <YYYY-MM-DD>
promotions: []     # populated after promotion-review; list of merged PR URLs
---

# Learnings — <solution-name>

## What worked
- <pattern, decision, or approach that paid off — cite the PR or commit>
- <…>

## What didn't
- <pattern that was tried and failed, and why — cite the revert or fix>
- <decision that we'd reverse with hindsight>

## Surprises during implementation
- <something the design didn't anticipate>
- <a constraint discovered mid-implementation>

## Test layer effectiveness
- <which test layers (unit, integration, E2E, exploratory) caught issues>
- <which didn't catch issues that slipped through>
- <whether the chosen layer was right per slice — cite charter results>

## Cross-repo coordination
- <how the task DAG held up in practice>
- <where merge order created friction or blocked work>

## Drift from context/
- <a current context/ entry that contradicts what we did — cite the entry>
  - resolution: updated context/ / accepted as one-off / open question

## Categorisation

### Task-specific (stay here)
- <items specific to this solution — not generalisable>

### Candidates for promotion to context/
- <item description — cite the evidence (PR, session note, fix commit)>
  - target: context/<path>.md
  - type: convention-update | charter-library-entry | deprecated-pattern
  - summary: <one line>
```

## Phase 3 — Categorise

For each learning:
- Is this about this solution's specifics? → task-specific
- Would this guide a future task on a different surface? → promotable

**Per-escape mapping.** For each reviewer comment that required a fix, map
it to the pipeline phase that should have caught it:

| Comment | Should have been caught by | Why it wasn't |
|---|---|---|
| "Null check missing" | `/implement` reviewer role | Prompt doesn't check nullability at boundaries |
| "Edge case: empty list" | `/implement` TDD cycle | Test coverage didn't include empty input |
| "Selector broke after refactor" | `/e2e-implement` test | Testid contract not enforced |

Count escapes by phase. For each, propose one of:
- Add a rule to coding standards
- Improve a skill prompt (a specific check the role should do)
- No change needed — genuinely unforeseeable

Include the per-escape table in `learnings.md` under **What didn't**.

**Charter library promotion check.** For each
`epics/{epic}/solutions/{name}/charters/*.md` that is still `status: stub`, ask:
- Were real session notes gathered during this solution?
- Do the findings match a recognisable pattern (e.g., auth-flows edge cases)?

If yes on both: mark the charter candidate as promotable. The promotion target
is `context/quality/charter-library/<topic>.md` (status → populated).

## Phase 4 — Learnings Review (human)

**STOP at GATE learnings-review.** Present `learnings.md` to the developer
for review and editing. They are authoritative — accept their corrections
without debate. When they return the edited file, read it before continuing.

Do not draft promotion PRs until this gate clears.

## Phase 5 — Promotion Drafts

For each promotable item identified in Phase 3 and confirmed in Phase 4,
draft a small focused PR to `context/`:

- **Convention update:** edit `context/quality/conventions/<topic>.md` or
  `context/coding/<stack>.md`
- **Charter library entry:** update `context/quality/charter-library/<topic>.md`
  with real session evidence; change `status: stub` → `status: populated`;
  fill `hypothesis:`, `preconditions:`, and `findings:` from the session notes
- **Deprecated pattern:** add or update entry in `context/deprecated.md`

Each PR:
- Has a description that references this `learnings.md` (file path + shipped date)
- Bumps `last_reviewed` on every entry it touches
- Is small and focused — one learning per PR, not a batch

Do NOT include GH sync in promotion PRs — these are substrate-only changes.

After drafts are ready, sync the updated solution to GitHub:
```
python scripts/sync_to_github.py epics/{epic}/solutions/{name}
```
This updates the solution's GitHub Project issues with the shipped state.

## Phase 6 — Promotion Review (human)

**STOP at GATE promotion-review.** Curation owner reviews each PR and decides:
merge, revise, or reject. After decisions are made, update `learnings.md`
frontmatter:

```yaml
promotions:
  - https://github.com/.../<pr-number>   # merged
  # rejected PRs are not listed
```

## Phase 7 — Archive

1. Mark the solution `status: shipped` in `prd/prd.md` frontmatter.
2. Optionally add a `phase: historical` note if the solution is more than
   6 months old and unlikely to be a live reference.
3. The solution folder is now a historical record — read for prior art, but
   not current guidance.
4. Dispatch the `reviewer` subagent for a cumulative pass across the full
   solution diff. This is the final quality gate before the solution is fully
   closed. The reviewer reads:
   - All PRDs, design docs, and slice briefs
   - The full implementation diff (across all repos, all slices)
   - `learnings.md`
   - Any open promotion PRs
   Returns cross-slice inconsistencies, naming drift, and any patterns that
   escaped all earlier gates.

## Output Checklist

Before declaring `/distill` done:

- [ ] `learnings.md` written, reviewed, edited at GATE learnings-review
- [ ] Per-escape mapping table completed for reviewer comments that required fixes
- [ ] Categorisation is honest — most items task-specific
- [ ] Charter library promotion candidates assessed for each slice charter stub
- [ ] Promotion PRs drafted for genuine cross-cutting items
- [ ] Curation owner has reviewed and merged or rejected each PR
- [ ] `learnings.md` frontmatter `promotions:` reflects merged PR URLs
- [ ] GH sync run: `python scripts/sync_to_github.py epics/{epic}/solutions/{name}`
- [ ] Solution archived (`status: shipped` in `prd/prd.md`)
- [ ] `reviewer` subagent dispatched for cumulative pass

## Subagents

- **`context-gatherer`** — dispatch in Phase 1 to retrieve current entries
  from `context/quality/charter-library/` and `context/quality/conventions/`
  that are candidates for update. Returns excerpts so Phase 3 categorisation
  can compare against the existing baseline without reading every file manually.
- **`reviewer`** — dispatch in Phase 7 for the final cumulative pass across
  the full solution diff. Returns critical findings (cross-slice inconsistencies,
  naming drift, escaped patterns) that feed the archive decision.
