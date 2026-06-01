---
type: docs
---

# Frontmatter Schemas

Every artifact in this repo has YAML frontmatter. Frontmatter is the
indexable surface — skills, agents, and (eventually) the proxy MCP read it
to find what they need without parsing prose.

This document is the canonical schema reference. Validation tooling in
[`/scripts/validate.py`](../scripts/validate.py) checks artifacts against
the schemas defined here.

---

## Epic artifacts

### `epics/{epic-name}/epic.md`

Owned by the PO. The top-level grouping above Solutions. Every Epic has a
corresponding GitHub issue of type Epic; the folder never exists without a
linked GH issue (except `epics/unassigned/` which is a holding area).

```yaml
---
name: <kebab-case-slug>              # required; matches directory name exactly
type: epic                            # required; literal "epic"
status: draft                         # required; draft | active | shipped | holding-area
owner: <role-or-handle>              # required (except epics/unassigned/ — see below)
github_epic_issue: <url>             # optional; https://github.com/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/N
                                      # populated by /epic skill (create or back-fill path)
---
```

The `epic.md` body (for non-unassigned epics) must include the following
Markdown headings, in this order:

- `## Goals` — what this epic is trying to achieve for users or the business.
- `## Planned features` — the solutions (Feature/Bug/Chore) expected under this epic.
- `## Scope` — what is explicitly in scope.
- `## Non-scope` — what is explicitly out of scope.

**`epics/unassigned/epic.md` — pure sentinel marker.** This is the holding
area for orphan solutions that have not yet been assigned to an Epic. Its
`epic.md` must contain EXACTLY these three frontmatter keys and NO body:

```yaml
---
name: unassigned
type: epic
status: holding-area
---
```

The `owner` field MUST be absent. The `github_epic_issue` field MUST be
absent. No `##` body sections appear. The file ends after the closing `---`.

---

## Solution artifacts

### `epics/{epic}/solutions/{name}/prd/prd.md`

Owned by the PO. The Phase 01 PRD entry-point. Use-case-shaped — each
user-observable behaviour is an enumerable `### UC_n` block in the body.
The PRD is a **directory bundle**: `prd.md` is the canonical entry-point;
attachment subdirectories `prd/concepts/`, `prd/integrations/`, and
`prd/rules/` hold supplementary documents the body references. Consumers
of Phase 01 output declare their input as `epics/{epic}/solutions/{name}/prd/` (the
directory); they read `prd/prd.md` first and fetch attachments on demand.

The PRD captures *what* the user experiences and the business intent. It
does NOT capture which code repositories will change — that mapping is
owned by the design + refine phases (see per-slice `brief.md`'s
`affected_repos`).

```yaml
---
solution: <kebab-case-name>          # required, matches directory name
type: prd                             # required
epic: <parent-epic-slug>             # optional; parent epic slug (= containing epic folder name);
                                      # populated by /prd at creation; mirrored to design.md
ticket: <TICKET-KEY>                  # optional, e.g. PROJECT-123
phase: prd                            # prd | design | testing | implementing | shipped | historical
                                      # `prd` is the canonical authoring value; the pipeline
                                      # advances this to design, shipped, historical.
created: <YYYY-MM-DD>                 # optional
last_updated: <YYYY-MM-DD>            # optional
use_cases:                            # required, derived from body's ### UC_n blocks
  - id: UC1
    name: <use-case-kebab-name>
  - id: UC2
    name: <use-case-kebab-name>
---
```

### `epics/{epic}/solutions/{name}/prd/concepts/*.md`

Domain or product concepts the PRD references but keeps out of the main body.

```yaml
---
solution: <kebab-case-name>          # required
type: prd-concept                     # required
status: stub                          # stub | active | deprecated
last_reviewed: <YYYY-MM-DD>
---
```

### `epics/{epic}/solutions/{name}/prd/integrations/*.md`

External integrations the solution depends on.

```yaml
---
solution: <kebab-case-name>          # required
type: prd-integration                 # required
status: stub                          # stub | active | deprecated
last_reviewed: <YYYY-MM-DD>
---
```

### `epics/{epic}/solutions/{name}/prd/prototype/*.html`

HTML prototype files for FE solutions. Path-detected by
`epics/*/solutions/*/prd/prototype/*.html`. Frontmatter is optional but recommended.

```yaml
---
type: prototype                       # recommended
solution: <kebab-case-name>          # recommended
---
```

The validator detects prototype files by path and extension. An HTML file
placed outside `prd/prototype/` is not treated as a prototype.

### `epics/{epic}/solutions/{name}/prd/mockups/*.html` (or `*.png` / `*.jpg`)

UI mockups and wireframes. `*.html` must include YAML frontmatter;
`*.png` / `*.jpg` carry no frontmatter.

```yaml
---
solution: <kebab-case-name>          # required
type: prd-mockup                      # required
status: stub                          # stub | active | deprecated
last_reviewed: <YYYY-MM-DD>
---
```

### `epics/{epic}/solutions/{name}/prd/rules/*.md`

Solution-specific business rules cited by the PRD.

```yaml
---
solution: <kebab-case-name>          # required
type: prd-rule                        # required
status: stub                          # stub | active | deprecated
last_reviewed: <YYYY-MM-DD>
---
```

### `epics/{epic}/solutions/{name}/prd/inputs/*.md`

Source material the PO arrived with — Jira ticket text, Slack threads,
meeting notes, customer feedback.

```yaml
---
solution: <kebab-case-name>          # required
type: prd-input                       # required
source: jira                          # optional: jira | slack | meeting | customer | other
status: active                        # stub | active | deprecated
last_reviewed: <YYYY-MM-DD>
---
```

### `epics/{epic}/solutions/{name}/design/design.md`

Owned by the developer + SA. The system-shape contract. Captures cross-cutting
decisions and references the structured contract files alongside it.

```yaml
---
solution: <kebab-case-name>           # required
type: design                          # required
epic: <parent-epic-slug>             # optional; parent epic slug (= containing epic folder name);
                                      # kept in sync with prd.md
artifact: design                      # required
version: 1                            # increments on superseded revisions
status: draft                         # draft | review | approved | superseded
contracts:                            # list of contract file paths relative to sol dir
  - design/contracts/<name>.yaml
adrs:
  - ADR-1: <short title>
github_solution_issue: <url>          # optional; populated by sync_to_github.py
---
```

**Note: UC coverage has moved.** `use_case_coverage` is no longer a `design.md`
field. Each slice brief now declares which PRD use cases it covers (see
`slice-brief` schema below). The validator builds the coverage union from
briefs and checks it against `prd.md`'s `use_cases` list.

### `epics/{epic}/solutions/{name}/slices/NN-{slug}/brief.md`

One per slice. Records scope, customer surface, and DAG dependencies.
The two-digit `NN` prefix reflects execution order; the slug is stable once
assigned.

```yaml
---
solution: <kebab-case-name>           # required
type: slice-brief                     # required
slice: NN-<slug>                      # required; matches directory name
id: S1                                # required; short identifier for this slice
customer_surface: fe                  # required; fe | public-api | webhook | none
                                      # single value or list: [fe, public-api]
affected_repos:                       # required; repos this slice touches
  - <repo-name>
depends_on: []                        # required; list of NN-slug strings or empty list
use_case_coverage: [UC1, UC2]         # required; flat list of PRD UC ids this slice covers
github_slice_issue: <url>             # optional; populated by sync_to_github.py
---
```

### `epics/{epic}/solutions/{name}/slices/NN-{slug}/tasks/{repo}/task.md`

One per implementable PR. The per-repo implementation brief. Consumed by
`/implement` (which auto-discovers the substrate).

```yaml
---
type: task-brief                      # required
repo: <repo-name>                     # required; matches directory name under tasks/
slice: NN-<slug>                      # optional; NN-slug of the parent slice. OMIT for a solution-level (no-slice) task.
contracts_owns:                       # optional; file paths relative to solution root
  - design/contracts/<name>.yaml
contracts_consumes:                   # optional; file paths relative to solution root
  - design/contracts/<name>.yaml
depends_on_tasks:                     # optional; within-solution task deps
  - <NN-slug>/<repo>
github_task_issue: <url>              # optional; populated by sync_to_github.py
---
```

Solution-level tasks (no-slice lane) live at `solutions/{name}/tasks/{repo}/task.md`
and omit `slice:`.

### `epics/{epic}/solutions/{name}/design/contracts/*.yaml`

All contracts — both public (shared cross-repo) and internal (used within
a solution but not exposed to e2e-design or e2e-implement) — live under
`design/contracts/`. Uses YAML comment-block frontmatter (not Markdown YAML)
because the file is a YAML artifact.

```yaml
# type: slice-contract
# visibility: public | internal
```

Valid `visibility` values: `public`, `internal`.

### `epics/{epic}/solutions/{name}/charters/{topic}.md`

Exploratory testing charter for this solution. Drafted by `/e2e-design`
at solution level; populated by the tester after running a session.

```yaml
---
type: charter                         # required
topic: <topic-slug>                   # required; kebab-case
status: stub                          # required; stub | populated
---
```

Charter stubs are seeded by `/e2e-design`. Status transitions to `populated`
when the tester fills in session evidence.

### `epics/{epic}/solutions/{name}/exploratory-sessions/YYYY-MM-DD-{author}-{topic}.md`

Logged SBET session or investigation note. Lives at solution level; the
per-session file naming (`YYYY-MM-DD-<author>-<topic>.md`) prevents merge
conflicts when multiple authors work in parallel.

```yaml
---
type: exploratory-session             # required
date: <YYYY-MM-DD>                    # required; ISO date
author: <handle-or-name>             # required
charter: <path-to-charter>           # optional; link to charter library entry
---
```

### `epics/{epic}/solutions/{name}/learnings.md`

Phase 05 output. Drafted by `/distill`, edited by human.

```yaml
---
solution: <kebab-case-name>           # required
type: learnings                       # required
artifact: learnings                   # recommended
shipped: <YYYY-MM-DD>                 # recommended
promotions: []                        # populated after promotion-review; list of merged PR URLs
---
```

### `epics/{epic}/solutions/{name}/e2e/<surface>/<name>.scenario.md`

Human-readable Given/When/Then E2E scenario contract. Lives at solution
level. Paired with a runnable spec file (`*.spec.ts`, etc.) in the same
directory.

```yaml
---
solution: <kebab-case-name>           # required
type: e2e-scenario                    # required
surface: fe                           # required; fe | public-api | webhook
status: stub                          # required; stub | active | deprecated
last_reviewed: <YYYY-MM-DD>          # required
---
```

---

## Context entries

### `context/architecture/*.md`, `context/coding/*.md`, `context/domain/*.md`, `context/process/*.md`

```yaml
---
type: architecture                    # architecture | coding | domain | process
scope: universal                      # for coding: universal | backend | frontend
status: active                        # stub | active | deprecated
last_reviewed: <YYYY-MM-DD>
owner: <role-or-handle>
---
```

### `context/architecture/decision-records/{ADR-NNN-title}.md`

```yaml
---
type: adr
id: ADR-001
title: "<short title>"
status: proposed                      # proposed | accepted | superseded
decided_on: <YYYY-MM-DD>
supersedes: null
superseded_by: null
---
```

### `context/quality/charter-library/{topic}.md`

Reusable exploratory testing charter patterns. Grows from real session
evidence; not seeded with imagined patterns.

```yaml
---
type: charter                         # required
topic: <topic-slug>                   # required; kebab-case
status: stub                          # required; stub | populated
---
```

### `context/quality/conventions/{topic}.md`

Authored discipline files: stable rules that apply universally to quality
work in this codebase.

```yaml
---
type: convention                      # required
topic: <topic-slug>                   # required; kebab-case
---
```

### `context/deprecated.md`

```yaml
---
type: deprecated-index
last_updated: <YYYY-MM-DD>
patterns:
  - pattern: "<exact pattern name>"
    deprecated_on: <YYYY-MM-DD>
    replacement: "<what to use instead>"
    reason: "<one-line why>"
    reference: "<optional link>"
---
```

---

## Agents

### `agents/{name}.md` — helper agent (new schema, slice 6+)

```yaml
---
name: <agent-name>                    # required; matches file basename
role: helper                          # required; always "helper" for subagents
dispatched_by:                        # required; list of skills that dispatch this agent
  - /<skill-name>
inputs:                               # required
  - <path or path pattern>
outputs:                              # required
  - <path or path pattern>
---
```

### `agents/{role}.md` — legacy schema (pre-slice-6 agents)

```yaml
---
role: <role-name>
inputs:
  - <path or path pattern>
outputs:
  - <path or path pattern>
constraints:
  - "<short constraint>"
gates:
  - <gate-name>
---
```

---

## Skills

### `skills/{name}/SKILL.md`

```yaml
---
name: <skill-name>                    # required; matches directory name
description: <one-line description>   # required
skill: <skill-name>                   # recommended
input: <path-or-description>          # recommended
output: <path-or-description>         # recommended
phases:                               # recommended
  - gather
  - author
  - verify
---
```

---

## Validation

`python scripts/validate.py` checks:

- Every epic has an `epics/{epic}/epic.md` with required frontmatter (`name`, `type: epic`, `status`, `owner`). `epics/unassigned/epic.md` is a pure sentinel — allowed to omit `owner` and `github_epic_issue` — and must NOT have a `github_epic_issue`.
- `name` in `epic.md` frontmatter must match the epic directory name (slug consistency).
- Solutions are walked under `epics/{epic}/solutions/{name}/`.
- Every solution artifact has a `solution` field matching its directory name.
- `epics/{epic}/solutions/{name}/prd/prd.md` is the required Phase 01 entry-point.
- `prd.md` `use_cases` entries each have a corresponding slice covering them —
  the validator unions `use_case_coverage` across all slice briefs. Skipped
  while the solution is still in `phase: prd` or `phase: design` — slice
  briefs don't exist yet (`pre_refine` gate).
- Every task's `contracts_owns` and `contracts_consumes` entries are file paths
  (relative to solution root) that exist on disk.
- Every slice's `depends_on` references valid sibling slice names.
- The slice DAG (from `depends_on:` fields) is acyclic.
- `design.md`: requires `solution`, `artifact`, `version`, `status`.
  `use_case_coverage` is no longer on `design.md` — it lives on slice briefs.
  `slice_dag` is no longer a field; slice ordering is expressed via
  `depends_on:` on each slice brief.
- `slice-brief`: requires `solution`, `slice`, `id`, `customer_surface`,
  `affected_repos`, `use_case_coverage`; `customer_surface` must be
  `fe | public-api | webhook | none` (single value or list of values);
  `use_case_coverage` must be a list; `depends_on` entries must reference
  existing sibling slices; DAG is checked for cycles.
- `e2e-scenario`: requires `solution`, `type`, `surface`, `status`,
  `last_reviewed`; `type` must be `e2e-scenario`; `surface` must match
  parent directory name (`fe | public-api | webhook`). Scenarios live at
  `epics/{epic}/solutions/{name}/e2e/<surface>/` (solution level, not slice level).
- `charter` type (solution level `epics/{epic}/solutions/{name}/charters/`): requires
  `type`, `topic`, `status`; status must be `stub` or `populated`.
- `exploratory-session` type (solution level `epics/{epic}/solutions/{name}/exploratory-sessions/`):
  requires `type`, `date`, `author`.
- `convention` type: requires `type`, `topic`.
- `task-brief` type: requires `type`, `repo`, `slice`.
- `slice-contract` (YAML comment-block, at `design/contracts/*.yaml`): requires
  `# type: slice-contract` and `# visibility: public | internal`.
- `prototype` type: detected by path (`epics/*/solutions/*/prd/prototype/*.html`).
- Every context entry has a non-stale `last_reviewed` (warns if > 6 months old).
- PRD attachment files (`prd/concepts/`, `prd/integrations/`, `prd/inputs/`,
  `prd/rules/`, `prd/mockups/`) require `solution` and `type` always; `status`
  and `last_reviewed` are required once the solution moves past `phase: prd`
  (warnings while still in PRD phase).
- Every `deprecated.md` entry has a `replacement`.

Run: `python scripts/validate.py`

---

## Why this much structure

The frontmatter is the same surface a future MCP proxy will index. Doing the
discipline now means:

- Cross-source queries (e.g. "find similar past solutions touching repo X")
  work mechanically via filtering, not via parsing prose.
- The MCP transition is a wrapping exercise, not a migration.
- Reviewers (human and agent) can verify consistency programmatically.

If you find yourself wanting frontmatter that isn't in this schema, that's a
signal — add it here first, with a one-line rationale, before adopting it
in artifacts.
