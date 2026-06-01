---
name: e2e-design
description: Use this skill after /design produces approved contracts and /refine authors slice briefs. Runs in Phase 02b, parallel with /refine. Authors E2E test scenarios and exploratory charters at the solution level, blackbox against public contracts only. Does NOT produce runnable test code — that is /e2e-implement's job.
input: epics/{epic}/solutions/{name}/slices/NN-<slug>/brief.md, epics/{epic}/solutions/{name}/design/contracts/* (public visibility only), epics/{epic}/solutions/{name}/prd/prd.md, epics/{epic}/solutions/{name}/prd/prototype/*.html, context/quality/charter-library/*
output: epics/{epic}/solutions/{name}/e2e/<surface>/*.scenario.md, epics/{epic}/solutions/{name}/charters/*.md
phases: [gather, surface-inventory, author-scenarios, author-charters, verify]
---

# /e2e-design — Author E2E scenarios and exploratory charters

> **Idempotency:** If the target artifact already exists, this skill resumes/extends rather than re-creating or overwriting.

## Purpose

Phase 02b: given approved contracts (from `/design`) and slice briefs (from `/refine`), produce solution-level test artifacts:
1. **E2E test scenarios** — human-readable Given/When/Then descriptions of observable
   behaviour across the solution. These are the contract that `/e2e-implement` translates
   into runnable Playwright code.
2. **Exploratory charters** — draft charters for the solution for the tester to run at
   Gate 4 (exploratory sign-off before TEST promotion).

Slice briefs are the primary input for understanding scope and surfaces, but all
outputs are written at solution level — one unified set of scenarios and charters
per solution, not per slice.

Both are authored **blackbox against public contracts only**. You do not read task
briefs, implementation source, or internal types. The isolation is a discipline, not a
technical restriction — see the Isolation Contract section.

## Isolation contract

### Allowed reads

- `epics/{epic}/solutions/{name}/slices/NN-<slug>/brief.md` — slice scope and done-when
- `epics/{epic}/solutions/{name}/design/contracts/` where `visibility: public` — public contracts only
- `epics/{epic}/solutions/{name}/design/design.md` — cross-repo contract overview
- `epics/{epic}/solutions/{name}/prd/prd.md` — use cases and acceptance criteria
- `epics/{epic}/solutions/{name}/prd/prototype/*.html` — UI surfaces and `data-testid` contracts
- `context/quality/charter-library/` — reusable exploratory patterns
- `context/quality/conventions/` — selector, test-data, and session conventions

### Forbidden reads

- `epics/{epic}/solutions/{name}/slices/NN-<slug>/tasks/*/task.md` — task briefs (impl detail)
- Any contract where `visibility: internal` — internal contracts are not part of the public surface
- Any source code in any feature or test-suite repo
- Review comments or PR diffs from implementation work

**If you find yourself needing something on the forbidden list,** use the escape
hatch (see below) rather than reading it silently.

## Escape hatch — logged investigation sessions

When blackbox isolation must be broken (contract ambiguity, persistent flake
investigation, missing surface information), open a logged investigation session at:

```
epics/<epic>/solutions/<name>/exploratory-sessions/YYYY-MM-DD-investigation-<topic>.md
```

The file must record:
- What question prompted the investigation
- What was read (file paths or API names — be specific)
- What was found
- Whether the finding resolved the question or opened a new one

Forbidden reads become permitted only for the duration of the investigation and only
within the scope of the logged question. "Blackbox by default, with logged exceptions"
is the operating principle. See `context/quality/conventions/exploratory-sessions.md`.

## Inputs (detail)

- `epics/{epic}/solutions/{name}/prd/prd.md` — extract use-case list and acceptance criteria per UC
- `epics/{epic}/solutions/{name}/prd/prototype/*.html` — UI layout, element names, `data-testid`
  attributes; these are the selector contract for FE scenarios
- `epics/{epic}/solutions/{name}/design/design.md` + `design/contracts/` (where `visibility: public`) —
  public event and API contracts; surface types per slice
- `epics/{epic}/solutions/{name}/slices/NN-<slug>/brief.md` — per-slice scope
- `context/quality/charter-library/` — reusable charter patterns to seed from;
  do NOT copy library entries verbatim — adapt them to this slice's context

## Outputs

- `epics/{epic}/solutions/{name}/e2e/<surface>/<scenario-slug>.scenario.md` —
  one or more scenario files per surface per solution. Each surface gets its own
  subdirectory (`fe/`, `public-api/`, `webhook/`). The validator scans this path.
- `epics/{epic}/solutions/{name}/charters/<topic>.md` — one or more exploratory
  charters per solution (frontmatter `type: charter`, `status: stub` until tester runs
  the session and updates it)

## Phase 1 — Gather

Read all allowed inputs. Extract:
- Slice list with `depends_on:` DAG and affected surface types
- Per-slice acceptance criteria (from PRD use cases)
- `data-testid` attributes from prototype HTML (for FE scenarios)
- Cross-repo contract shapes (event payloads, REST endpoints) for API/webhook scenarios
- Relevant charter library entries from `context/quality/charter-library/`

In parallel, dispatch the `context-gatherer` agent with the solution name and a
summary of the slices' domain area. Returns relevant excerpts from `context/quality/`
and `context/domain/` — fold into scenario and charter authoring.

## Phase 2 — Surface inventory

Aggregate customer surfaces across all slices in the solution. Read each slice's
`brief.md` to collect the `customer_surface` values:

| Surface | What it covers |
|---|---|
| `fe` | Browser-rendered UI visible to end users |
| `public-api` | REST / GraphQL endpoints consumed by external callers |
| `webhook` | Outbound events delivered to subscriber systems |
| `none` | Pure internal — no customer-facing surface |

A slice may have more than one surface. Confirm the combined surface set with the
developer before authoring.

**STOP at GATE surface-inventory.** Developer confirms surfaces. Slices with only
`none` surfaces contribute no scenario files (charters are still appropriate for
exploratory risk).

## Phase 3 — Author scenarios per surface

For each confirmed surface in the solution, produce scenario descriptions:

**FE scenario** (browser UI — targets `data-testid` attributes from prototype):

Write each scenario to `epics/{epic}/solutions/{name}/e2e/<surface>/<scenario-slug>.scenario.md`.

```markdown
---
type: e2e-scenario
solution: <name>
surface: fe
status: stub
last_reviewed: <YYYY-MM-DD>
---

# <Scenario name>

**Given** <precondition observable in the UI>
**When** <user action>
**Then** <observable UI outcome — reference data-testid values where relevant>

## Acceptance details
- <testable condition 1>
- <testable condition 2>
```

**Public-API scenario** (REST/GraphQL contract from `design/contracts/`):

```markdown
---
type: e2e-scenario
solution: <name>
surface: public-api
status: stub
last_reviewed: <YYYY-MM-DD>
---

# <Scenario name>

**Given** <system state / preconditions>
**When** <caller makes request: method + path + payload shape from contract>
**Then** <response shape / status / observable effects per contract>

## Acceptance details
- <testable condition 1>
```

**Webhook scenario** (outbound event contract from `design/contracts/`):

```markdown
---
type: e2e-scenario
solution: <name>
surface: webhook
status: stub
last_reviewed: <YYYY-MM-DD>
---

# <Scenario name>

**Given** <triggering system state>
**When** <triggering event occurs>
**Then** <webhook payload delivered to subscriber: shape + timing per contract>

## Acceptance details
- <testable condition 1>
```

### Symmetric test coverage rule

If a behaviour is required to be invariant over some dimension X (e.g., "null sorts
last regardless of sort order", "any authenticated role can view this endpoint"), the
scenario set **must** cover all values of X — or, if X is large, a representative
sample with explicit rationale for omitted values.

Asymmetric coverage is a scenario coverage defect. Examples:
- Sort order invariant → write both `asc` and `desc` scenarios, not just one
- Boolean flag invariant → write both `true` and `false` scenarios
- Role invariant → write at least two roles (e.g., `ADMIN` and `USER`)

When the full set is large: "Tested for: `asc`, `desc`. Omitted: not applicable —
only two values." Make the rationale visible to reviewers.

## Phase 4 — Author exploratory charters

Draft exploratory charters for the solution. Charters are picked up at Phase 04
(verification in dev — exploratory sign-off before promotion). Cover the risk areas
across all slices — one unified set per solution.

Draw from:
- Each slice's acceptance criteria for high-risk areas
- Relevant entries in `context/quality/charter-library/` (adapt, do not copy verbatim)
- Known interaction risks (concurrent state changes, edge-case payloads, timeout scenarios)

Charter format:

```markdown
---
type: charter
topic: <topic-slug>
status: stub
---

# <Topic title>

**Explore:** <what area to probe — 1-2 sentences>
**Hypothesis:** <what failure mode you are looking for>
**Preconditions:** <setup state that makes the pattern more likely to surface>
```

Write to `epics/{epic}/solutions/{name}/charters/<topic-slug>.md`. Charters
remain `status: stub` until the tester runs the session and populates findings.

## Phase 5 — Verify

Before handing off to `/e2e-implement`:

- Every non-`none` surface in the solution has at least one scenario
- Every scenario targets only observable behaviour — no references to internal
  variable names, private function calls, or implementation details
- Every FE scenario's `data-testid` references match the prototype HTML
- Every API/webhook scenario's contract references resolve to files in
  `design/contracts/` with `visibility: public`
- The solution has at least one exploratory charter
- No forbidden reads were made without a logged investigation session

Dispatch the `reviewer` agent for an independent pass on the scenario + charter set.
Address any critical or major findings before handing off.

## Hand-off

Pass the scenario descriptions to `/e2e-implement`. The implementer translates them
into runnable Playwright and HTTP test code.

The tester picks exploratory charters from `epics/{epic}/solutions/{name}/charters/` at Gate 4.
The tester may adapt a charter's focus for the session (still blackbox — no impl-code
reading). See `context/quality/conventions/exploratory-sessions.md`.

## Hard rules

- Do not write runnable test code here — that is `/e2e-implement`'s job.
- Do not read forbidden inputs. If you need them, use the escape hatch.
- Do not copy charter library entries verbatim — adapt them to this solution's context.
- Scenarios describe observable behaviour only. Never reference implementation details.

## Subagents

- **`repo-explorer`** — dispatch at Phase 2 when inventorying contract file paths
  across multiple repos. Constrained to `epics/*/solutions/*/design/contracts/` entries
  whose `visibility: public` only — no internal-visibility contracts, no implementation
  source code reads. The blackbox isolation contract still holds; this dispatch is for
  structural contract-path discovery only. Returns file paths and structural findings (no
  narrative synthesis).
- **`context-gatherer`** — dispatch at Phase 1 with the solution name and domain
  summary. Returns relevant excerpts from `context/quality/` (charter library,
  conventions) and `context/domain/` to inform scenario and charter authoring.
  Constrained to read only `context/`; does not read solution files or repo code.
- **`reviewer`** — dispatch at Phase 5 for an independent pass on scenarios and
  charters. Returns findings with severity and file:line refs. Does not execute
  fixes; does not run tests.
