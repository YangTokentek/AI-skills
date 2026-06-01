---
name: refine
description: "Use this skill after /design produces approved contracts. Derives slices, authors slice briefs and the depends_on DAG, and produces per-task implementation briefs (task.md) for each (slice x repo) cell. Runs in Phase 02a, parallel with /e2e-design (Phase 02b). /design owns all contracts (public and internal visibility); /refine owns slicing and the per-task briefs that implementers read. Also supports the no-slice (single-PR) lightweight path: when the design needs only one PR, /refine authors a single solution-level tasks/{repo}/task.md with no slices/ tree."
input: epics/{epic}/solutions/{name}/design/design.md (approved), epics/{epic}/solutions/{name}/design/contracts/*
output: epics/{epic}/solutions/{name}/slices/NN-<slug>/brief.md (one per slice), epics/{epic}/solutions/{name}/slices/NN-<slug>/tasks/<repo>/task.md (one per slice x repo cell), epics/{epic}/solutions/{name}/tasks/{repo}/task.md (no-slice lane)
phases: [gather, assess-lane, slice, decompose, author, verify]
---

# /refine — Phase 02a: Slicing + per-task implementation briefs

> **Idempotency:** If the target artifact already exists, this skill resumes/extends rather than re-creating or overwriting.

## Purpose

Phase 02a: given approved contracts from `/design`, derive the slice list,
author slice briefs, and produce `task.md` files — one per (slice × repo) cell.
These are the implementation briefs that developers and `/implement` read.
`/refine` runs in parallel with `/e2e-design` (Phase 02b); both read the same
contracts but produce different artifacts.

**Role boundary:** `/design` (Phase 02) owns all contracts (public and internal
visibility). `/refine` (Phase 02a) owns slicing and per-task briefs:
- Derives the slice list from PRD use cases and the approved design
- Authors `slices/NN-<slug>/brief.md` files with `depends_on:` DAG
- Runs the slice-splitting heuristic
- Writes `task.md` per (slice × repo) cell
- May amend `visibility: internal` contracts in place (no design re-approval
  needed for internal-only edits)
- Escalates `visibility: public` contract edits and missing contracts to
  `/design` — re-enter Phase 4 with a delta brief, bump version

Do not invent contracts. If a contract is missing, escalate to `/design`.

## Inputs

- `epics/{epic}/solutions/{name}/design/design.md` — approved; provides the
  affected-repo mapping, contract references, and design decisions
- `epics/{epic}/solutions/{name}/design/contracts/` — all contracts (public and internal)
- `context/coding/<stack>.md` for each affected repo's stack — informs the task
  brief's implementation notes
- `AGENTS.md` from each affected repo — conventions, test patterns, TDD discipline

## Outputs

- `epics/{epic}/solutions/{name}/slices/NN-<slug>/brief.md` — one per slice
- `epics/{epic}/solutions/{name}/slices/NN-<slug>/tasks/<repo>/task.md` — one per
  (slice × affected repo) cell. No other files. No worktree placeholder — worktrees
  are created lazily by `/implement` at dev-chosen location.

## Phase 1 — Gather

Read `design/design.md` in full. Extract:
- Use case list (from `prd.md` — read alongside)
- Affected repos and their roles
- Contract references

For each affected repo, dispatch a `repo-explorer` agent (in parallel if the tool
supports it) with the contract list and the repo name. Each returns: where
the relevant touch points are in the repo today, what patterns the repo uses for
this kind of change, what the test conventions look like.

Read `context/coding/<stack>.md` for each repo stack and each repo's `AGENTS.md`.

## Phase 2 — Slice

### Phase 2.0 — One PR or many? (structural gate)

Before deriving slices, assess whether the design decomposes into **more than one
mergeable deliverable (more than one PR)**.

The criterion is **structural**, not qualitative — it is not "is this change
simple?" but: *"does this design decompose into more than one independently
mergeable deliverable?"*

**How to assess:**

1. Count the minimum number of PRs needed to ship the full design. A PR boundary
   exists wherever work in one repo or one coherent chunk cannot be merged until
   separate prior work is reviewed and merged first.
2. **Multi-repo corollary:** two affected repos means two PRs (each repo needs its
   own PR) — that is full mode by definition.
3. Surface the count and the rationale to the developer. Get explicit confirmation
   before proceeding.

**Decision:**

| Outcome | Path |
|---|---|
| **More than one PR** | Continue with the full slicing flow below (Phase 2.1 onward). R3: full-mode behaviour is unchanged. |
| **Exactly one PR** | Take the **no-slice (lightweight) path** — see *No-slice (lightweight) path* section below. Skip Phases 2.1–3. |

---

### Phase 2.1 — Slice derivation

Derive the slice list from the PRD use cases and design decisions. A slice is an
independently deployable unit of work — one coherent chunk that can be reviewed
and merged on its own.

**Slice-splitting heuristic:** split a proposed slice if it carries more than
3 distinct behavioural groups. A behavioural group is a cluster of acceptance
criteria that a single task could implement independently. Splitting now is
cheaper than splitting after task briefs are written.

For each slice, determine:
- **Name** — NN-slug (NN in dependency order; slug is stable once assigned)
- **Scope** — which PRD use cases it covers
- **Affected repos** — which repos change in this slice
- **Customer surface** — `fe`, `public-api`, `webhook`, or `none`
- **Dependencies** — which other slices must complete first (`depends_on:`)

Present the proposed slice list with depends_on DAG for developer confirmation
before authoring briefs.

### `slices/NN-<slug>/brief.md` structure

For each slice, produce `epics/{epic}/solutions/{name}/slices/NN-<slug>/brief.md`:

```markdown
---
type: slice-brief
slice: NN-<slug>
solution: <name>
id: S1
customer_surface: fe         # fe | public-api | webhook | none
                             # single value or list: [fe, public-api]
affected_repos:              # repos this slice touches
  - <repo-name>
depends_on: []               # list of NN-slug strings, or empty
use_case_coverage: [UC1]     # flat list of PRD UC ids this slice covers
---

# Slice NN: <Human-Readable Name>

## What this slice does
<One paragraph: user-observable behaviour in plain language>

## Acceptance criteria
- <testable, user-observable criterion>
- <testable, user-observable criterion>

## Affected repos
- `<repo>` — <role in this slice>

## Contracts owned by this slice
- `design/contracts/<name>.yaml` (visibility: internal) — <one-line description>
- `design/contracts/<name>.yaml` (visibility: public) — <one-line description>

## Contracts consumed by this slice
- `design/contracts/<name>.yaml` (owned by NN-<other-slug>) — <why>
```

**NN-slug assignment rules:**
- Assign a two-digit prefix in dependency order: slices with no dependencies
  get lower numbers.
- The slug is stable once assigned — do not renumber slices during revision.
  Bump the version in `design.md` frontmatter instead.
- `depends_on:` lists slug strings (not numbers alone); the `NN-` prefix makes
  the DAG readable without a lookup table.

**`customer_surface` values:**

| Value | When to use |
|---|---|
| `fe` | Slice includes browser-rendered UI visible to end users |
| `public-api` | Slice adds or changes REST / GraphQL endpoints consumed externally |
| `webhook` | Slice delivers outbound webhook events to subscriber systems |
| `none` | Slice is purely internal / infrastructure — no customer-facing surface |

**`use_case_coverage:` guidance:** each slice brief lists the PRD UC ids it
covers as a flat list (`use_case_coverage: [UC1, UC2]`). The union across all
briefs must cover every PRD UC — the validator checks this. Declare coverage
on the slice where the user-observable behaviour first becomes testable.

Confirm each surface assignment with the developer; these values drive which
scenario types `/e2e-design` will produce.

## Phase 3 — Decompose into tasks

For each (slice × affected repo) cell, determine:

1. **Scope** — what this task implements within the slice. One task = one PR = one
   repo. Default: one task per cell. Split only if the cell carries more than 3
   distinct behavioural groups that can be independently reviewed and merged.
2. **Contracts owned** — which contracts from `design/contracts/` this task produces
3. **Contracts consumed** — which contracts this task reads (must be produced by
   another task or declared external)
4. **Done-when** — testable criteria drawn from the slice brief's acceptance criteria,
   scoped to this repo's contribution

Build the task DAG: a task consuming a contract depends on the task owning it.
Group into implementation waves (Wave 1 = no dependencies; Wave N consumes Wave N-1).

Present the wave-grouped decomposition for developer confirmation before authoring.

**STOP if any contract is missing.** Do not invent contracts. Escalate to `/design`.

## Phase 4 — Author task briefs

For each confirmed task, write `slices/NN-<slug>/tasks/<repo>/task.md`:

```markdown
---
type: task-brief
repo: <repo-name>
slice: NN-<slug>
contracts_owns:
  - design/contracts/<name>.yaml
contracts_consumes:
  - design/contracts/<name>.yaml
---

# Task brief — <repo-name>

## Scope

<What this task implements within the slice — 2-4 sentences.>

## Done-when

- <Testable criterion 1, scoped to this repo's observable behaviour>
- <Testable criterion 2>

## Implementation notes

<Repo-specific guidance: relevant patterns from context/coding/<stack>.md, relevant
findings from repo-explorer, any known constraints from AGENTS.md.>
```

`contracts_owns` and `contracts_consumes` are file paths relative to the
solution root. All contracts live under `design/contracts/` — both public
(`visibility: public`) and internal (`visibility: internal`). Omit the
field entirely (or use `[]`) if the task owns/consumes no contracts.

Keep each brief concise — the implementer needs enough context to start, not a full
design document.

## Contract amendment authority

During slicing or task decomposition, friction with an existing contract may
surface. The amendment rules are:

| Situation | Action |
|---|---|
| `visibility: internal` contract needs a small edit | Amend in place. No design re-approval needed. |
| `visibility: public` contract needs an edit | Escalate to `/design` — re-enter Phase 4 with a delta brief; bump version. |
| A contract is entirely missing | Escalate to `/design`. Do not invent contracts. |

Never change a contract's visibility from internal to public unilaterally — that
changes the isolation boundary and requires design re-approval.

## Phase 5 — Verify

Before handing off:

- Every (slice × affected repo) cell has a `brief.md` and a `task.md`
- Every slice brief has `use_case_coverage:` set; the union across all briefs covers
  every PRD UC
- Every **slice-nested** `task.md` has valid `type: task-brief` frontmatter with `repo:` and `slice:`
- Every contract reference in `contracts_owns` and `contracts_consumes` resolves to
  a file that exists in the solution tree
- No task has `contracts_consumes` entries that no other task owns (orphan consumers)
- Task DAG is acyclic
- No worktree paths or implementation code are present in any task brief
- **In no-slice mode:** exactly one `tasks/{repo}/task.md` exists at the solution
  level; no `slices/` directory; no `brief.md`; `slice:` field omitted from the task
  frontmatter. Run `python3 scripts/validate.py epics/{epic}/solutions/{name}` to
  confirm the shape is accepted.

Dispatch the `reviewer` agent for an independent pass on the full slice brief + task
brief set. Address any critical or major findings before handing off to `/implement`.

## No-slice (lightweight) path

> **Trigger:** Phase 2.0 gate concluded "exactly one PR." Skip Phases 2.1–3 entirely.

When the design needs only one PR, author a single solution-level task brief and stop.
No `slices/` directory. No `brief.md`. No depends_on DAG (trivially empty for a
single deliverable).

### Step 1 — Author the task brief

Write exactly one file at:

```
epics/{epic}/solutions/{name}/tasks/{repo}/task.md
```

Use the Phase 4 task-brief template **minus the `slice:` field** — `slice:` is
intentionally omitted for solution-level tasks:

```markdown
---
type: task-brief
repo: <repo-name>
contracts_owns:
  - design/contracts/<name>.yaml
contracts_consumes:
  - design/contracts/<name>.yaml
---

# Task brief — <repo-name>

## Scope

<What this task implements — 2-4 sentences.>

## Done-when

- <Testable criterion 1>
- <Testable criterion 2>

## Implementation notes

<Repo-specific guidance.>
```

Omit `contracts_owns` and `contracts_consumes` (or use `[]`) if the task owns or
consumes no contracts. Omit `slice:` — it is not set for solution-level tasks.

**Canonical example:** `epics/_example/solutions/_example-lite/tasks/example-backend-service/task.md`.

### Step 2 — Do NOT create

- No `slices/` directory
- No `slices/NN-<slug>/brief.md`
- No task brief under any `slices/` path

### Step 3 — Verify

Run `python3 scripts/validate.py epics/{epic}/solutions/{name}` and confirm exit 0.
Then proceed to Phase 5 — Verify (no-slice bullet).

---

## Grow-up procedure (no-slice → full)

A no-slice solution that later turns out to need a second PR must grow into the
full Solution → Slice → Task tree. Run `/refine` again and follow these steps:

**When to grow up:** the developer or `/refine` determines that the remaining work
cannot be merged as part of the original single PR — it needs a distinct, separately
reviewable PR (e.g. a follow-on feature, a second repo affected, or significant
scope expansion identified during implementation).

### Steps

1. **Create the first slice directory** for the work that was (or is being) done in
   the original single PR:
   ```
   mkdir -p epics/{epic}/solutions/{name}/slices/01-<slug>/
   ```

2. **Move the existing solution-level task under the first slice:**
   ```
   git mv epics/{epic}/solutions/{name}/tasks/{repo} \
          epics/{epic}/solutions/{name}/slices/01-<slug>/tasks/{repo}
   ```
   This preserves git history for the task brief.

3. **Author `slices/01-<slug>/brief.md`** for the existing work, following the
   Phase 2 slice-brief template. Set `use_case_coverage:` to reflect the UCs
   this slice addresses.

4. **Author any additional slice(s)** for the new work — `slices/02-<slug>/`,
   etc. — following the full Phase 2–4 flow.

5. **Re-run sync:**
   ```
   python3 scripts/sync_to_github.py epics/{epic}/solutions/{name}
   ```
   Sync is **idempotent** on `github_*_issue` frontmatter (R9/AC4): it reads the
   existing `github_solution_issue` and creates the now-needed Slice + Task
   sub-issues under it without duplicating the Solution issue.

### Edge case — original PR already merged

If the single PR was already merged before grow-up is triggered, the idempotent
re-sync still creates the new Slice + Task sub-issues under the existing Solution
issue. The merged PR and the Solution-issue link are left intact — no re-parenting
needed.

### After grow-up

- `epics/{epic}/solutions/{name}/tasks/` no longer exists (moved to slices)
- `python3 scripts/validate.py` confirms the solution is now in "slices" shape
- The solution is now in full mode; `/refine`, `/implement`, and sync all proceed
  with the standard slice-based flow

---

## Subagents

- **`repo-explorer`** — dispatch one per affected repo in Phase 1 (in parallel if
  supported). Returns: touch points in the repo, existing patterns for this type of
  change, test conventions. Constrained to read only the target repo and the
  solution's contract files; does not read other solutions or implementation in
  unrelated repos.
- **`reviewer`** — dispatch in Phase 5 for an independent pass on the full slice
  brief + task brief set. Returns findings with severity and file:line refs. Addresses
  design consistency, contract resolution, and TDD-readiness of done-when criteria.
