---
name: implement
description: Use this skill when implementing a task brief. Locates the <company-ai-substrate> substrate automatically, reads the task brief, sets up a worktree, and runs TDD red-green-refactor cycles. One invocation = one task = one worktree = one PR.
skill: implement
input:
  - A task identifier — GH task issue URL/shorthand, solution+slice+repo names, or task brief path
  - epics/{epic}/solutions/{name}/design/design.md (approved, read from substrate)
  - <repo>/AGENTS.md (repo-local conventions)
output: working code + tests on a worktree branch, per-behavior TDD commits (squashed by lead at slice close)
phases: [setup, brief, tdd-cycle, verify]
---

# /implement — Phase 03a: Per-Task Implementation

> **Idempotency:** If the target artifact already exists, this skill resumes/extends rather than re-creating or overwriting.

## Purpose

Turn a task brief (`tasks/{repo}/task.md`) into working, tested code on a
worktree branch, ready for the slice's PR commit. One invocation = one task =
one repo = one worktree = one PR.

The implementer may be a **cloud agent** (Claude Code, Cursor, Copilot
Workspace) or a **local agent** (human developer + AI pair). The briefing
inputs are the contract — either way, the same inputs apply and the same
outputs are expected.

## Hard Gates

Do NOT write design decisions, modify contract shapes, or change other tasks'
scope. If implementation reveals a gap in the design, escalate to `/design` —
do not fix inline.

**Independence from E2E tests.** Do NOT read
`epics/{epic}/solutions/{name}/e2e/` scenarios or spec files. Your contract is
`tasks/{repo}/task.md` + `design/design.md`. The E2E tests verify the solution
from the customer surface and are owned by `/e2e-implement`; they meet your
code in dev after the slice is merged. Reading them risks tailoring your
implementation to the test rather than satisfying the contract.

## Phase S — Setup

### S1. Identify the task to implement

Accept the task specification from the developer or task lead. Any of:

- **GH task issue:** a URL like `github.com/<GITHUB_OWNER>/example-frontend/issues/42`
  or a shorthand like `example-frontend#42`. Read with
  `gh issue view <url> --json title,body` and parse:
  - Repo from body (`Task **<repo>**`)
  - Slice directory name from body (`for slice <id> — <dir-name>`)
  - Solution name from body (`Solution: <name>`)

- **Direct specification:** solution name, slice directory name, and repo.
  Example: "implement driver-notifications, slice 01-emitter, repo example-frontend"

- **Task brief path:** a path relative to the substrate root.
  Example: "implement epics/{epic}/solutions/driver-notifications/slices/01-emitter/tasks/example-frontend/task.md"

If the developer's request is ambiguous, ask one clarifying question.

### S2. Locate the <company-ai-substrate> substrate

The substrate holds task briefs, design docs, and contract files. Find it
using the first method that succeeds:

1. **Symlink resolution:** if this skill was loaded from a symlink, resolve it:
   ```bash
   readlink .claude/skills/implement  # → /path/to/<company-ai-substrate>/skills/implement
   # strip /skills/implement → substrate root
   ```
2. **Environment variable:** if `AI_SUBSTRATE_HOME` is set, use it.
3. **Conventional paths:** check in order:
   `~/<company-ai-substrate>`, `~/repos/<company-ai-substrate>`, `~/Projects/<company-ai-substrate>`,
   `~/Projects/<company>/repos/<company-ai-substrate>`
4. **Ask the developer:** "Where is your <company-ai-substrate> clone?"

Verify the found path contains `epics/` and `solutions/` segments and a `skills/` sibling at the repo root. If
not, continue the fallback chain or ask.

### S3. Ensure substrate is current

```bash
git -C <substrate> fetch origin main --quiet
```

If the local `main` is behind `origin/main` on paths that matter:

```bash
git -C <substrate> log --oneline main..origin/main -- epics/ context/
```

If there are upstream changes, warn:

> "Your <company-ai-substrate> clone is behind origin — N commits affect epics/
> or context/. Pull latest? (recommended)"

Pull if the developer approves. Proceed with local state if they decline.

### S4. Read the task brief

Construct the path:
```
<substrate>/epics/<epic>/solutions/<solution>/slices/<slice-dir>/tasks/<repo>/task.md
```

If the file does not exist, show the expected path and list what is actually
in the `tasks/` directory (or `slices/` if the slice directory is missing)
so the developer can spot the mismatch.

### S5. Locate the target code repo and create worktree

The task brief's `repo:` field names the target repository.

**Find the local clone:**
- If CWD is a git repo whose remote URL or directory name matches the
  repo name → use CWD as the repo root.
- Otherwise, check: `~/repos/<repo>`, `~/Projects/<repo>`,
  `~/Projects/<company>/repos/<repo>`
- If not found, ask: "Where is your local clone of `<repo>`?"

**Create the worktree** (lazy and idempotent):

Branch name — derived from the task-brief path:
```
<solution>/<NN-slice>/<repo>
```
Example: `driver-notifications/01-emitter/example-frontend`

Worktree path — default:
```
<repo-parent>/<repo>-worktrees/<branch-slug>/
```
where `<branch-slug>` is the branch name with `/` replaced by `-`.

Creation (idempotent):
```bash
git worktree list | grep -q "<path>" \
  || git worktree add <path> -b <branch> 2>/dev/null \
  || git worktree add <path> <branch>
```

All subsequent work (reading code, running tests, committing) happens inside
the worktree directory.

**Cleanup** is deferred to after PR merge via `clean_gone` or manually:
```bash
git worktree remove <path>
git branch -d <branch>
```

## Phase I1 — Brief Review

Read the full brief before writing any code:

1. `<substrate>/epics/{epic}/solutions/{name}/slices/NN-{slice}/tasks/{repo}/task.md`
   — scope, contracts owned/consumed, out-of-scope items, acceptance criteria
2. `<substrate>/epics/{epic}/solutions/{name}/design/design.md` — the system-shape
   contract; cross-check that the task's `contracts_owns` and
   `contracts_consumes` file paths resolve to files that exist in the
   solution tree
3. `{repo}/AGENTS.md` (in the worktree) — repo-local conventions, test setup,
   commit message format

If any of these are missing or contradictory, **stop and escalate** — do not
invent.

Confirm before coding:

- [ ] `contracts_owns` and `contracts_consumes` in `task.md` resolve to
      files that exist in the solution tree
- [ ] Acceptance criteria in the task brief are testable as written
- [ ] `depends_on_tasks` is clear — any upstream tasks are merged (or
      available locally) before this task begins

If a check fails, return to the lead with the specific gap. Do not proceed
with unresolved dependencies.

## Phase I2 — TDD Cycle (one behaviour at a time)

Work through each acceptance criterion in the task brief using the
red-green-refactor cycle.

### RED — Write a failing test

Write one minimal test per behaviour. One behaviour per test. If the test name
contains "and", split it into two tests. Use real code; mocks only when an
external dependency (network, clock, filesystem) makes them unavoidable.

### Verify RED — Watch it fail (mandatory, never skip)

Run the test. Confirm:
- It fails (not errors — a test that errors is broken, not failing)
- The failure message matches expectation
- It fails because the feature is missing, not because of a setup issue

### GREEN — Minimal code to pass

Write the simplest code that makes the test pass. No extra features. No
refactoring yet.

### Verify GREEN — Watch it pass

Confirm the new test passes and all existing tests still pass.

### REFACTOR — Clean up

Improve the code you just wrote: remove duplication, improve names, extract
helpers. All tests must stay green throughout.

---

## TDD Discipline

**Each red-green-refactor cycle gets its own commit.** Do not batch multiple
cycles into one commit per acceptance criterion or per task. TDD compliance
must be auditable in git history — the reviewer verifies test-first by reading
commits in sequence.

Commit sequence per cycle:

```
test:  add failing test for <behaviour>      ← after RED verified
feat:  implement <behaviour>                 ← after GREEN verified
refactor: <what changed>                     ← only if REFACTOR touched code
```

If the REFACTOR step produces no code change, omit the `refactor:` commit.
Never combine `test:` and `feat:` into one commit — that erases the RED
evidence.

Follow any repo-specific commit message conventions in the target repo's
`AGENTS.md`; use the above as the default when none are specified.

## Test Guards

Guard combination testing: when a function has N guard predicates (e.g., type
check + value validation + permission check), enumerate the combinations that
produce **distinct observable outcomes** and write a test for each.

**Procedure:**

1. List every guard in the function.
2. For each pair of guards that can each independently cause a failure, ask:
   "what happens if *both* fail simultaneously?" If the answer differs from
   either guard failing alone, that combination needs a test.
3. You do not need full 2^N combinatorial coverage — only combinations where
   the *observable behaviour* differs (different error message, different
   return value, different code path).

**Example:** a `sortBy(input, order)` function with two guards:

| input is array? | order is valid? | Expected outcome |
|---|---|---|
| yes | yes | returns sorted result |
| no | yes | error: "input must be an array" |
| yes | no | error: "invalid sort order" |
| no | no | error: "input must be an array" (first guard wins) |

Four distinct combinations, three distinct outcomes → three tests plus one
test confirming guard ordering (both-fail case). Testing each guard in
isolation misses the fourth row and therefore misses the guard-order
dependency.

## Phase I3 — Verify and Hand Off

Before declaring the task done:

1. **Run the full test suite and build.** All tests must pass; no new warnings.
2. **Check contract satisfaction.** For each `contracts_owns` entry, confirm
   your per-repo integration tests cover the contract boundary. For each
   `contracts_consumes` entry, confirm your code does not break the contract's
   schema as declared in `design/design.md`.
3. **Spec self-review.** For each acceptance criterion in the task brief:
   ```
   - [x] "<criterion>" → tested in <test file>, implemented in <file>
   - [ ] "<criterion>" → MISSING — needs implementation
   ```
   Address any missing items before handing off.
4. **Report to the lead.** Return the worktree path, branch name, commit
   count, and the spec self-review checklist. The lead squashes WIP commits
   into one clean slice commit before pushing.

## Escalation

Escalate to the lead (do not invent a fix) when:
- A design gap is discovered — a contract or data shape not in
  `design/design.md`
- The substrate cannot be located or the task brief file does not exist
- `depends_on_tasks` has not merged and the missing task is blocking
- Three or more fix attempts have failed for the same test or build issue
- An integration test assertion is ambiguous (the test could be read two ways)

## Output Checklist

- [ ] Substrate located; task brief found and read
- [ ] Worktree created (or confirmed existing) at computed path
- [ ] All acceptance criteria implemented and tested
- [ ] Full test suite and build pass
- [ ] Per-repo integration tests for owned contracts pass
- [ ] Spec self-review checklist complete — no missing items
- [ ] Worktree path and branch reported to lead for squash + push
- [ ] No design decisions invented inline — gaps escalated

## Subagents

- **`repo-explorer`** — dispatch for read-only structural lookups within the
  target repo (where is the module to extend, what test patterns exist, what
  shared libs are available). Returns findings consumed by Phase I1 synthesis;
  does not write code.
- **`reviewer`** — dispatch after each red-green-refactor cycle (per behaviour,
  not per phase) to check TDD commit order, guard combination coverage, and
  contract boundary coverage. Returns critical and major findings; address
  before Phase I3.
