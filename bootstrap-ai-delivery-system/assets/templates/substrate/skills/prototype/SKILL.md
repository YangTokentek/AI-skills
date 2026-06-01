---
name: prototype
description: PLACEHOLDER. Scaffolds prd/prototype/ with one TODO-marked HTML stub per use case so downstream skills have a stable path to reference. Does NOT generate working mockups — the PO or a designer must fill them in by hand. The contract for the future real implementation is preserved at the bottom of this file.
input: epics/{epic}/solutions/{name}/prd/prd.md (approved)
output: epics/{epic}/solutions/{name}/prd/prototype/<uc-slug>.html (one stub per UC) + epics/{epic}/solutions/{name}/prd/prototype/README.md (manual-fill instructions)
phases: [confirm, scaffold, report]
---

# /prototype — PLACEHOLDER (scaffold only)

> **Idempotency:** If the target artifact already exists, this skill resumes/extends rather than re-creating or overwriting.

> **This skill is not yet implemented.** The real version will generate
> clickable HTML mockups from a PRD. Today it only scaffolds the directory
> and writes one empty stub HTML file per use case so downstream skills
> (`/e2e-design`, `/implement`) have a stable path to reference. The PO or
> a designer must replace each stub with an actual mockup by hand.

## What this placeholder does

### Phase 1 — Confirm

1. Read `epics/{epic}/solutions/{name}/prd/prd.md`. Extract the use-case list from
   `### UC_n` blocks. If the PRD is missing or has no use cases, stop and
   tell the user.
2. Show the user the use-case list and what will be created:

   > "I will create empty HTML stubs under `epics/{epic}/solutions/{name}/prd/prototype/`
   > for UC1 (<name>), UC2 (<name>), …, plus a README with manual-fill
   > instructions. The real prototype generation is not implemented yet —
   > you (or a designer) will need to replace each stub with an actual
   > mockup. Proceed?"

3. Wait for confirmation before writing anything.

### Phase 2 — Scaffold

For each use case, write `epics/{epic}/solutions/{name}/prd/prototype/<uc-slug>.html`
where `<uc-slug>` is the use case name in kebab-case (e.g.,
`uc1-view-status.html`):

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>UC{n}: {uc-name} — TODO</title>
</head>
<body>
  <!-- TODO: replace with actual mockup. See prd/prototype/README.md. -->
  <h1>UC{n}: {uc-name}</h1>
  <p>Prototype not yet authored.</p>
</body>
</html>
```

Then write `epics/{epic}/solutions/{name}/prd/prototype/README.md`:

```markdown
# Prototype stubs

These files were scaffolded by the placeholder `/prototype` skill. Each
HTML file is an empty stub corresponding to one use case in
`../prd.md`. Replace the stub content with an actual mockup before the
design phase relies on it.

## What to put in each file

- A self-contained HTML page (inline CSS, no external dependencies).
- Every element that tests will target gets a `data-testid` attribute
  following `context/quality/conventions/data-testid.md`.
- Static representation only — no build tooling, no framework.

## How to know you are done

- Open the file in a browser; the user-observable behaviour described in
  the corresponding UC block should be visible.
- The data-testid inventory (see future-implementation contract in
  `skills/prototype/SKILL.md`) is reviewed and signed off by the
  developer before the design phase begins.
```

### Phase 3 — Report

Print a summary:

```
Scaffolded N HTML stubs under epics/{epic}/solutions/{name}/prd/prototype/:
  - uc1-<name>.html
  - uc2-<name>.html
  ...
Plus prd/prototype/README.md.

These are placeholders. Replace each stub with a real mockup before
proceeding to /design. The real /prototype implementation is a future
task — see "Future implementation contract" at the bottom of
skills/prototype/SKILL.md.
```

## Hard rules

- Stubs only. Do not invent mockup content beyond the title placeholder.
- Do not overwrite an existing non-stub file. If a file exists at
  `prd/prototype/<uc-slug>.html` and does NOT contain the
  `<!-- TODO: replace with actual mockup -->` marker, skip it and report
  which files were skipped.
- Do not author `data-testid` attributes here — those are the PO/designer
  contract, set when the real mockup is written.
- Do not edit `prd.md`.

## Subagents

- **`context-gatherer`** — dispatch at Phase 1 if the PRD references
  concepts or business rules in `context/domain/` or `context/quality/`.
  Returns relevant excerpts so the stub README reflects correct domain
  terminology. Constrained to read only `context/`; does not read solution
  files or repo code.

---

# Future implementation contract

The sections below describe the *intended* behaviour of `/prototype` once
the real implementation lands. They are not executed by the placeholder
above. Preserved here so the future implementation has a written spec to
build against.

## Purpose

Phase 01 (FE): given an approved PRD, produce a set of clickable HTML
prototype files demonstrating each use case's user interface. The mockups
are used in two ways:

1. **PO review** — the PO can open each file in a browser and confirm the
   UI matches what they described in the PRD before the design phase
   begins.
2. **data-testid contract** — every interactive element that Playwright
   tests will target receives a `data-testid` attribute. These names are
   commitments: implementers must preserve them and `/e2e-design` writes
   selectors against them. See
   `context/quality/conventions/data-testid.md`.

## Inputs

- `epics/{epic}/solutions/{name}/prd/prd.md` — use-case list and acceptance criteria;
  must be in approved state (GATE 1 passed) before prototype is started
- `epics/{epic}/solutions/{name}/prd/concepts/*.md` — domain concepts referenced
- `epics/{epic}/solutions/{name}/prd/rules/*.md` — business rules that constrain the UI
- `context/quality/conventions/data-testid.md` — naming convention
- `epics/_example/solutions/_example/prd/prototype/example.html` — shape reference

## Outputs (real implementation)

- `epics/{epic}/solutions/{name}/prd/prototype/<uc-slug>.html` — one file per use case
  or screen. Each is a self-contained HTML page (no external dependencies)
  with:
  - A title matching the use case name from `prd.md`
  - Every interactive or observable element given a `data-testid`
    attribute, named per the convention
  - Minimal static content demonstrating the user interaction

## Phases (real implementation)

1. **Gather** — read `prd.md` in full; note every user-observable element
   in acceptance criteria as a `data-testid` candidate.
2. **Generate mockups** — one HTML file per use case under
   `prd/prototype/<uc-slug>.html`.
3. **data-testid inventory** — produce a table of element → testid →
   use case → notes; STOP at GATE testid-review for developer sign-off.
   Once signed, the names are immutable contracts.
4. **Review and hand-off** — show prototype bundle to PO; address
   adjustments; hand off to `/design`.

## Hard rules (real implementation)

- Do not invent use cases not in `prd.md`.
- `data-testid` names are a commitment — do not change after sign-off.
- Static HTML only. No build tooling, no framework, no SSR.
- One prototype file per use case (or screen, if a use case spans
  multiple screens).

## Subagents (real implementation)

- **`context-gatherer`** — dispatch at Phase 1 if the PRD references
  concepts or business rules in `context/domain/` or `context/quality/`.
  Returns relevant excerpts so the prototype reflects correct domain
  terminology and behavioural constraints.
