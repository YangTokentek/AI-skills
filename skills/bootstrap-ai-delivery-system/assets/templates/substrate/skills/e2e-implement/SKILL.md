---
name: e2e-implement
description: Use this skill after /e2e-design produces approved scenarios and charters. Runs in Phase 03b, parallel with /implement. Translates E2E scenarios into runnable Playwright and HTTP test code in the test-suite repo. Tests start RED intentionally — they pass once Phase 04 runs them against a deployed dev environment.
input: A task identifier (same as /implement) + /e2e-design scenario descriptions + contract files from substrate + test-suite repo
output: runnable test files in the test-suite repo (Playwright .spec.ts, HTTP .spec.ts/.spec.py/.spec.go per surface)
phases: [setup, gather, implement, verify]
---

# /e2e-implement — Implement runnable E2E tests from scenarios

> **Idempotency:** If the target artifact already exists, this skill resumes/extends rather than re-creating or overwriting.

## Purpose

Phase 03b: given E2E scenarios produced by `/e2e-design`, write runnable test code
in the test-suite repo. Runs in parallel with `/implement` on the feature track — both
tracks read the same contracts but produce different artifacts in different repos.

Tests are committed in a failing (RED) state intentionally. They pass once the slice's
feature implementation is deployed to the dev environment and Phase 04 runs them.

## Isolation contract

### Allowed reads

- `/e2e-design` scenario descriptions (passed as input to this skill)
- `epics/{epic}/solutions/{name}/design/contracts/` where `visibility: public` — public contracts only
- `epics/{epic}/solutions/{name}/design/design.md` — contract overview
- `epics/{epic}/solutions/{name}/prd/prototype/*.html` — `data-testid` selector contracts
- The test-suite repo itself: `fixtures/`, `helpers/`, `page-objects/`, existing tests,
  `playwright.config.ts`, `package.json`

### Forbidden reads

- `epics/{epic}/solutions/{name}/slices/NN-<slug>/tasks/*/task.md` — task briefs (impl detail)
- Source code in feature repos (not the test-suite repo)
- Internal types or implementation-private APIs from feature repos
- Review comments or PR diffs from feature-track implementation work

**If you find yourself needing something on the forbidden list,** use the escape
hatch (see below) rather than reading it silently.

## Escape hatch — logged investigation sessions

When blackbox isolation must be broken (flake investigation, contract ambiguity,
selector not in prototype), open a logged investigation session at:

```
epics/<epic>/solutions/<name>/exploratory-sessions/YYYY-MM-DD-investigation-<topic>.md
```

The file must record:
- What question prompted the investigation
- What was read (file paths or API names)
- What was found
- Whether the finding resolved the question or opened a new one

See `context/quality/conventions/exploratory-sessions.md`.

## Phase S — Setup

### S1. Identify the task

Accept the task specification from the developer or task lead. Same input
formats as `/implement`:

- **GH issue:** URL or `repo#number` of a task or slice issue from the GH
  Project board. Parse solution, slice, and repo from the issue metadata.
- **Direct specification:** solution name + slice directory name.
  Example: "e2e-implement driver-notifications, slice 01-emitter"
- **Task lead dispatch:** full context provided in the prompt.

### S2. Locate the <company-ai-substrate> substrate

Same fallback chain as `/implement`:

1. Symlink resolution (`readlink .claude/skills/e2e-implement` → strip suffix)
2. `AI_SUBSTRATE_HOME` environment variable
3. Conventional paths (`~/<company-ai-substrate>`, `~/repos/<company-ai-substrate>`, etc.)
4. Ask the developer

Verify the found path contains `epics/` and `solutions/` segments and a `skills/` sibling at the repo root.

### S3. Ensure substrate is current

```bash
git -C <substrate> fetch origin main --quiet
```

Warn and offer to pull if the local clone is behind origin on `epics/`
or `context/` paths.

### S4. Read scenario descriptions and contracts

From the substrate, read:
- `epics/{epic}/solutions/{name}/e2e/` — scenario descriptions from
  `/e2e-design` (`.scenario.md` files or handoff descriptions)
- `epics/{epic}/solutions/{name}/design/contracts/` where `visibility: public` — public contracts only
- `epics/{epic}/solutions/{name}/prd/prototype/*.html` — `data-testid` selectors
- `context/quality/conventions/data-testid.md` — selector naming rules
- `context/quality/conventions/test-data-patterns.md` — unique-per-run
  identifier pattern

### S5. Locate the test-suite repo and create worktree

**Find the local clone of the test-suite repo:**
- If CWD is the test-suite repo → use it
- Otherwise, check conventional paths or ask the developer

**Create the worktree** (lazy and idempotent):

Branch name:
```
<solution>/<NN-slice>/e2e
```

Worktree path — default:
```
<repo-parent>/<repo>-worktrees/<branch-slug>/
```

Creation:
```bash
git worktree list | grep -q "<path>" \
  || git worktree add <path> -b <branch> 2>/dev/null \
  || git worktree add <path> <branch>
```

All subsequent work happens inside the worktree.

**Cleanup** is deferred to after PR merge via `clean_gone` or manually.

## Phase 1 — Gather

Read from the test-suite repo (now CWD in the worktree):
- Existing fixture patterns, helper utilities, and page objects
- `playwright.config.ts` or equivalent config — base URL, timeouts, auth setup

## Phase 2 — Surface inventory and framework mapping

For each slice, confirm the surface → framework mapping established by
`/e2e-design`'s surface inventory:

| Surface | Framework | Extension |
|---|---|---|
| `fe` | Playwright (TypeScript) | `.spec.ts` |
| `public-api` | HTTP test (match service stack; default TypeScript `node-fetch`/`axios`) | `.spec.ts` (or `.spec.py` / `.spec.go` if service is Python/Go — check `AGENTS.md`) |
| `webhook` | Event consumer / mock subscriber (match dispatcher stack) | `.spec.ts` (or stack-appropriate) |

Confirm the surface list matches `/e2e-design`'s surface inventory for the slice.
Slices with `customer_surface: none` produce no spec files — verify this before proceeding.

## Phase 3 — Implement test code per surface

For each scenario from `/e2e-design`, produce a runnable test file using the
surface → framework mapping confirmed in Phase 2. Use the stack declared in the
affected repos' `AGENTS.md`. Default to TypeScript if no stack preference is
declared.

### FE — Playwright spec skeleton

```typescript
import { test, expect } from '@playwright/test';

// Scenario: <scenario name from /e2e-design>
// This test will fail (RED) until the slice is deployed to dev.
test.describe('<slice> — <scenario name>', () => {
  test('<behaviour under test>', async ({ page }) => {
    // Given
    await page.goto('/path/to/feature');

    // When
    await page.getByTestId('<data-testid-from-prototype>').click();

    // Then
    await expect(page.getByTestId('<result-testid>')).toHaveText('<expected>');
  });
});
```

Use `getByTestId()` for all element selectors — never CSS selectors or XPath.
`data-testid` values come from `prd/prototype/*.html` and are the immutable
contract per `context/quality/conventions/data-testid.md`.

### Public-API — HTTP test skeleton

```typescript
import { describe, it, expect } from 'vitest'; // or jest/mocha — match repo stack

// Scenario: <scenario name from /e2e-design>
// This test will fail (RED) until the slice is deployed to dev.
describe('<slice> — <scenario name>', () => {
  it('<behaviour under test>', async () => {
    // Given: test data created with unique-per-run identifier per test-data-patterns.md
    const entityId = `entity-${Date.now()}-${Math.random().toString(16).slice(2, 6)}`;

    // When
    const res = await fetch(`${process.env.API_BASE}/api/v1/path/${entityId}`);

    // Then
    expect(res.status).toBe(200);
    const body = await res.json();
    expect(body.status).toBe('expected-value');
  });
});
```

### Webhook — event consumer test skeleton

```typescript
import { describe, it, expect } from 'vitest'; // or jest — match repo stack

// Scenario: <scenario name from /e2e-design>
// This test will fail (RED) until the slice is deployed to dev.
describe('<slice> — <scenario name>', () => {
  it('delivers event to configured subscriber with correct payload', async () => {
    // Given: mock subscriber endpoint registered; trigger condition set up

    // When: triggering event published (via fixture or real trigger in dev CI)

    // Then: assert subscriber received payload matching contract shape
    expect(true).toBe(false); // placeholder — replace with real subscriber assertion
  });
});
```

### Test data

All test data created by tests must use unique-per-run identifiers per
`context/quality/conventions/test-data-patterns.md`:
```
<prefix>-<YYYYMMDDHHmmSS>-<4-hex-chars>
```
Example: `account-20260524143015-a7f3`. Never reuse static identifiers.

### Tests start RED

Spec files are committed before the feature is deployed to dev. They fail
intentionally until Phase 04 runs them against a deployed environment. Do not make
tests pass by reading implementation details. If a test cannot be written without
reading forbidden inputs, use the escape hatch.

## Phase 4 — Verify

Before handing off:

- Every scenario from `/e2e-design` has a companion runnable spec file
- Every FE spec uses `getByTestId()` with values from the prototype contract
- Every test that creates data uses the unique-per-run identifier pattern
- No spec reads forbidden inputs (task briefs, feature source code)
- Spec files are syntactically valid (parseable by the test framework) even if failing
- No scenario references internal variable names or private types

Dispatch the `reviewer` agent for an independent pass on the test code. Address
critical or major findings before committing.

## Hand-off

Commit the test code to the worktree branch and open a PR (or stage it for the
coordinated slice merge). The tests run in Phase 04 (solution testing in dev CI)
once the implementation track's code is deployed.

After the solution ships to PROD, the tests are promoted to the standing regression
suite automatically. See `context/quality/conventions/promotion-criteria.md`.

## Hard rules

- Tests start RED — do not try to make them pass by reading implementation.
- Use `getByTestId()` only. No CSS selectors, no XPath, no text-based selectors.
- All test data uses unique-per-run identifiers. Never reuse static names.
- Do not read forbidden inputs. Use the escape hatch if you must break isolation.

## Subagents

- **`repo-explorer`** — dispatch at Phase 1 to read the test-suite repo's fixture
  patterns, existing helper utilities, page objects, and CI configuration. Constrained
  to the test-suite repo and the solution's contract files; does not read feature repos'
  source code.
- **`reviewer`** — dispatch at Phase 4 for an independent pass on the test code.
  Returns findings with severity and file:line refs. Does not execute fixes; does not
  run tests.
