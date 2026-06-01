---
name: design
description: Use this skill when a developer starts a new solution and needs to produce design.md and contract files from an approved PRD. This is Phase 02. Slicing is done by /refine (Phase 02a). Task briefs are produced by /refine (Phase 02a); E2E test contracts are produced by /e2e-design (Phase 02b).
skill: design
input: epics/{epic}/solutions/{name}/prd/ (PRD bundle — prd.md + attachments; approved at design-brief gate)
output:
  - epics/{epic}/solutions/{name}/design/design.md (system-shape contract)
  - epics/{epic}/solutions/{name}/design/contracts/*.yaml (all contract files, visibility: public | internal)
phases: [gather, brief, grill, propose, author, verify, signoff]
---

# /design — Phase 02: Contracts

> **Idempotency:** If the target artifact already exists, this skill resumes/extends rather than re-creating or overwriting.

## Purpose

Phase 02: given an approved PRD, produce the system-shape contract
(`design/design.md`) plus structured contract files specific
enough that `/refine`, `/e2e-design`, and implementation can proceed mechanically.

**Phase boundary.** `/design` owns all contracts (public and internal visibility).
It does NOT produce per-task briefs or slice briefs — those are `/refine` (Phase 02a).
It does NOT author E2E test scenarios — that is `/e2e-design` (Phase 02b).
Both 02a and 02b run in parallel after `/design` completes.

`design/design.md` is the **system-shape contract**. Once approved at the
design-signoff gate, it is authoritative. Downstream phases default to
autonomous against it.

## Hard Gate

Do NOT write per-task briefs, slice briefs, or runnable test code during this skill.
All contracts are authored here; task decomposition and slicing belong to `/refine`.

## Core Principles

- **Research before asking.** Do all the research you can before asking the
  developer anything. The more you learn on your own, the fewer questions you
  need, and the better they will be.
- **One question at a time.** Never multiple in a single message. Each answer
  informs the next.
- **The developer + SA own the design.** You are the researcher and technical
  advisor. They make the calls.
- **Cite past solutions.** When applying a pattern from a prior solution, name
  it. Reviewers need to see the reasoning.
- **No code.** Even illustrative pseudocode is out of scope. Design describes
  shapes, not algorithms.

## Inputs

- `epics/{epic}/solutions/{name}/prd/prd.md` — use cases and acceptance criteria, approved
- `epics/{epic}/solutions/{name}/prd/{concepts,integrations,rules}/*.md` — read on demand
  when `prd.md` references an attachment
- `context/architecture/*` — system overview, service boundaries, integration
  patterns, decision records
- `context/coding/{stack}.md` — for each affected repo's stack
- `context/deprecated.md` — patterns NOT to use
- `context/domain/*` — relevant domain terms
- `AGENTS.md` from each affected repo
- Past `epics/*/solutions/*/design/design.md` — prior art

Always re-read at the start of each invocation. Do not trust in-memory state
from a previous session.

## Outputs

- `epics/{epic}/solutions/{name}/design/design.md` — system-shape contract
- `epics/{epic}/solutions/{name}/design/contracts/*.yaml` — all contract files
  (OpenAPI fragments, AsyncAPI fragments, JSON Schema files); tagged
  `# visibility: public | internal`

Omit a contract file if the solution has no surface for it. Do not create empty
files.

## Phase 1 — Deep Gather

Parallelise where the tool supports it.

### 1a. Read the PRD

Extract:
- Use case list (UC1..UCn from `### UC_n` blocks)
- Affected user-observable behaviours per use case
- Externally observable surfaces (UI, emails, observable system events)
- User-facing surfaces mentioned (driver app, dispatcher view, public API, …)
  — the PO's signals; you map them to repositories in step 1b

The PRD does NOT carry `affected_repos`. Identifying which code repositories
will change is your job — see step 1b.

### 1b. Identify the full repo set

Map user-facing surfaces to the full repo set from:
- Context architecture diagrams (which services own what)
- Past solutions touching similar surfaces
- Repo-explorer findings (if dispatched)

Present the proposed repo set in the brief (Phase 2) — the developer confirms
before proceeding.

### 1c. Gather context

Dispatch the `context-gatherer` subagent with:
- The solution name and PRD summary
- Any domain or terminology hints from the PRD

The context-gatherer returns a brief covering relevant domain notes, integration
patterns, and prior decisions. Fold this into your synthesis before Phase 2.

In parallel, read directly:
- Every relevant slice of `context/architecture/*`
- `context/coding/{stack}.md` for each affected repo's stack
- `context/deprecated.md` in full — deprecated patterns must not appear in
  the design
- `AGENTS.md` for each affected repo

### 1d. Dispatch repo-explorer subagents (parallel)

For each affected repo, dispatch a `repo-explorer` subagent with:
- The use case list
- The affected_repos hypothesis for that repo
- Read-only mandate

Each returns a structural summary: where the touch points are, what patterns
the repo uses today, what shared libs it depends on, what its tests look like.

### 1e. Find prior art

Search past solutions whose affected repos overlap with this one's. Identify
the closest 2–3 prior designs and note patterns to reuse or avoid.

### 1f. Synthesise (internally, before talking to the developer)

Write down:
- **Confident:** use case list, primary repo set, similar past patterns,
  obvious contract surfaces
- **Tentative:** internal data flow, contract shapes
- **Don't know:** judgment calls (sync vs async, where state lives,
  versioning policy, performance envelope)
- **Contradictions or surprises:** PRD says X, codebase already does Y;
  past solution Z used a pattern now in deprecated.md

## Phase 2 — Present Design Brief

```markdown
## Design Brief — <solution-name>

### Use cases (from PRD)
- **UC1: <name>** — <one-line user-observable behaviour>
- **UC2: <name>** — <…>

### Affected repos
| Repo | Role | Confidence | Source |
|---|---|---|---|
| <repo> | <role in this solution> | high/medium/low | <how I know> |

### Data flow as I understand it
<step-by-step, post-change: trigger → which service → which library → which UI>

### Patterns I'd reuse
- **<past solution / context entry>** for <what part>

### Patterns to avoid (from deprecated.md)
- <pattern> → <replacement> — relevant because <why this design touches it>

### My understanding of the design problem
<3–5 sentences: where the system shape changes, the integration points, the
hardest sub-decisions>

### My understanding of the design approach
<best draft: which contracts need to exist, which services own what>

### What I'm unsure about
- <decision X — needs developer judgment>
- <decision Y — pattern doesn't exist in past solutions>
- <decision Z — contradicts how repo R does similar things today>
```

**STOP.** Ask: "Does this match? Anything I have wrong, or any repos I missed?"

## Phase 3 — Targeted Grilling (one question at a time)

Question format:

```
**<Topic>:** <question>

_Why this matters:_ <what depends on this — usually contract shape or slice ordering>
_Options:_
  A) <option> — <trade-off>
  B) <option> — <trade-off>
  C) <option> — <trade-off>
_I'd lean toward <X> because:_ <reasoning>
```

### Standard grilling topics

Ask only those that the research couldn't settle.

1. **Sync vs async coupling.** REST call vs event for inter-service flow.
   Latency, resilience, ordering.
2. **State ownership.** When data exists in multiple services, which is
   canonical? Who reads vs who writes?
3. **Contract shape.** REST endpoint vs event payload vs both. Versioning
   strategy. Compatibility with existing consumers.
4. **Where logic lives.** New service vs extend existing. New module in
   shared lib vs duplicate.
5. **Backward compatibility.** Existing consumers / API versions / persisted
   data — what must keep working?
6. **Failure modes.** What happens if `<dependency>` is down? Retries, dead
   letter, manual intervention?
7. **Performance envelope.** Frequency, latency, message volume. Affects
   sync/async choice and storage.
8. **Rollout / feature flag.** Gate by flag? Per-customer toggle? Phased?

Cap rounds — if an answer doesn't settle in 3 rounds, mark as an explicit
ADR with the open question in `design.md`.

If you have zero unsettled topics, say so explicitly and move to Phase 3b.

## Phase 3b — Propose Design Approaches

For the 1–3 hardest design choices from the grilling, propose 2–3 alternatives
with trade-offs. Lead with your recommendation.

```markdown
### Approach A: <name> (recommended)
- **Shape:** <sync REST + new endpoint / event from topic / etc>
- **Affected repos:** <…>
- **Pros:** <…>
- **Cons:** <…>
- **Risk:** <…>

### Approach B: <name>
<…>
```

The developer (and SA, if present) picks or proposes their own. Each non-trivial
decision becomes an ADR in `design.md`.

For trivial choices (one obvious approach), don't force alternatives.

## Phase 4 — Write Design Together

Write `epics/{epic}/solutions/{name}/design/design.md` section by section. Confirm each
section before moving on.

### `design.md` structure

```markdown
---
solution: <name>
type: design
artifact: design
version: 1
status: draft
contracts:
  - design/contracts/name.yaml
adrs:
  - ADR-1: <decision-title>
---

# Design — <solution name>

## Context
<why the system needs to change — link to prd.md>

## Decisions & ADRs

### ADR-1: <decision>
- **Context:** <one paragraph>
- **Options considered:** A, B, C
- **Decision:** <which, and why>
- **Consequences:** <what this enables, what it forecloses>

## Cross-Repo Contract Overview

| Contract file | Type | Owner | Visibility | Consumed by |
|---|---|---|---|---|
| <file> | REST/event/schema | <repo> | public/internal | <repo> |

## Affected Repos & Roles

| Repo | Role in this solution | Owns contracts | Consumes contracts |
|---|---|---|---|
| <repo> | <role> | <list> | <list> |

## Open Questions / Future Work

- <items deferred from grilling>
```

### Writing contract files

Alongside `design.md`, produce all contract files under `design/contracts/`.
Tag each with `# visibility: public | internal` in the YAML comment-block
frontmatter:

- `# visibility: public` — shared across repos; read by `/e2e-design` and
  `/e2e-implement` as part of the blackbox isolation contract.
- `# visibility: internal` — used within the solution but not exposed to
  e2e tooling (e.g., internal trigger interfaces, subscription config).

Both visibilities go under `design/contracts/`. Reference every contract
file in `design.md`'s `contracts:` frontmatter list. If the solution has
no API/event surface, omit the file (don't create empty ones).

## Phase 5 — Verification

### Source check

Map every use case in `prd.md` to contract support:

```
## Use Case / Design Verification
- [x] UC1 (<name>): contracts: <list>
- [x] UC2 (<name>): contracts: <list>
- [ ] UC3 (<name>): contract for email gateway not yet defined — gap
```

Every contract referenced in `design.md` must be defined.

### Coherence check

- Every contract has an owner repo and at least one consumer (no orphan public contracts)
- ADRs are mutually consistent (no decision contradicts another)

### Convention check

- Design aligns with `context/architecture/integration-patterns.md`
- Nothing reused from `context/deprecated.md`
- Each affected repo's `AGENTS.md` patterns are followed

Dispatch the `reviewer` subagent for an independent consistency pass. Max 3
fix iterations, then surface anything remaining to the developer.

## Phase 6 — Sign-off

1. Read back the ADR list and the contract surface.
2. Ask: "Is this complete? Anything missing or wrong?"
3. SA reviews the design and approves at the design-signoff gate. Only
   developer + SA together can approve.
4. On approval, mark `design.md` frontmatter `status: approved`. The solution
   is ready for `/refine` (Phase 02a — slicing + task briefs) and `/e2e-design`
   (Phase 02b — E2E contracts), which run in parallel. Note: `/e2e-design`
   writes scenarios to `epics/{epic}/solutions/{name}/e2e/` and charters to
   `epics/{epic}/solutions/{name}/charters/` (solution-level, not per-slice).
5. Sync the solution to GitHub (idempotent — safe to re-run):
   ```
   python scripts/sync_to_github.py epics/{epic}/solutions/{name}
   ```
   **First sync (at `/design` sign-off):** adds the existing Solution issue
   (created by `/prd`) to the GH Project and links it as a sub-issue of the
   Epic. Slice issues are NOT created yet — slices don't exist until
   `/refine` completes.

   **Second sync (after `/refine`):** re-run the same command. It finds the
   existing solution issue (idempotent) and creates one slice issue per slice
   and one task issue per (slice × repo) cell from the now-existing briefs.
   Issue URLs are written back to frontmatter for idempotency.

## Design Revisions

The design is not a one-shot artifact. When `/e2e-design`, `/refine`, or
implementation surfaces a problem with the design:

1. Lead pauses progression and decides scope of update.
2. Re-enter `/design` at Phase 4 with a delta brief: what's changing, what's
   already merged, what's in progress.
3. Bump `version`. Old version stays in repo with `status: superseded`. Don't
   overwrite a version a downstream phase has already consumed.
4. Notify downstream skills (`/e2e-design`, `/refine`, implementation) of
   the delta.

Re-entering `/design` is also the escalation target when `/refine` needs to
amend a `visibility: public` contract or add an entirely new contract.

## Output Checklist

Before declaring `/design` done:

- [ ] `epics/{epic}/solutions/{name}/design/design.md` exists with full frontmatter
- [ ] `status: approved` only after SA review
- [ ] Every contract referenced has a file under `design/contracts/` carrying `visibility:`
- [ ] No orphan public contracts (every public contract has at least one consumer repo)
- [ ] ADRs consistent — no decision contradicts another
- [ ] No deprecated patterns used (verified against `context/deprecated.md`)
- [ ] GH sync run: `python scripts/sync_to_github.py epics/{epic}/solutions/{name}`

## Light path (single-PR solutions)

For single-PR work, `design.md` and contract files are optional. If the change
is straightforward enough that the developer and SA can agree on the approach
without a formal contract surface, skip authoring `design.md` and
`design/contracts/`. The structural decision ("one PR or more than one?") still
lives in `/refine` (Phase 2.0) — not here.

When `/design` is skipped for a light-lane solution, `github_solution_issue`
must still be present in `prd/prd.md` frontmatter (back-filled by `/prd` via
either the create or scaffold-from-GH route) for sync to proceed.

## Subagents

- **`repo-explorer`** — dispatch in Phase 1d, one per affected repo, in
  parallel. Read-only structural lookups: where touch points are, what
  patterns the repo uses, what shared libs it depends on. Returns a summary
  consumed by Phase 1f synthesis.
- **`context-gatherer`** — dispatch in Phase 1c for cross-cutting context
  lookups spanning multiple `context/` slices. Returns domain notes,
  integration patterns, prior decisions relevant to this solution.
- **`reviewer`** — dispatch in Phase 5 for an independent consistency pass
  on the design and contracts. Returns critical and major findings;
  address before sign-off.
