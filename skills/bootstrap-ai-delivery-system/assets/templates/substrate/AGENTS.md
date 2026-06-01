# AGENTS.md — <company-ai-substrate> substrate

## Repo purpose

This repo is the agentic development substrate for <COMPANY_NAME>. It holds skills,
agents, context, and per-solution artifacts for the spec-to-ship pipeline. It
is **not a code repo** — there is no application runtime code here. AI tools
read the instructions and artifacts in this repo and act on them.

See `docs/strategy.html` for the canonical pipeline diagram.
See `docs/how-to-use.md` for the 12-section developer walkthrough.

## Final structure

```
<company-ai-substrate>/
├── skills/         # Pipeline skill prompts (one subdirectory per skill)
├── agents/         # Helper agent role definitions
├── context/        # Permanent organisational knowledge
├── epics/          # Epic -> Solution hierarchy: epics/{epic-slug}/solutions/{name}/
│                   #   Each epic has epic.md + optional design/ (cross-solution contracts)
│                   #   epics/unassigned/ is the holding area for orphan solutions
├── docs/           # Reference docs: schemas, how-to-use, strategy diagram
├── scripts/        # Validation tooling (validate.py, test-runner.py, bootstrap-code-repo.sh)
└── .claude/        # Skills + agents mirrored for Claude Code discovery
```

**Issue-first principle.** Epic and Solution GH issues exist before their repo
folders. `/epic` and `/prd` require a GH issue identity at invocation (either
read via `#N` or created interactively). Folder slugs are derived from issue
titles — issue numbers never appear in folder names.

## Skills

### Substrate-CWD skills (load when working inside <company-ai-substrate>)

These are discoverable from `.claude/skills/` and load automatically when Claude
Code's working directory is `<company-ai-substrate>/`.

| Skill | Invocation | Purpose |
|-------|------------|---------|
| epic | `/epic` | Create or scaffold a top-level Epic. Issue-first: creates the GH Epic issue, scaffolds epics/{slug}/epic.md, supports continue and back-fill paths. |
| prd | `/prd` | Guide a PO through authoring a use-case-shaped PRD |
| prototype | `/prototype` | Create or refine an HTML prototype under `prd/prototype/` |
| design | `/design` | Produce solution design and all contracts (Phase 02) |
| e2e-design | `/e2e-design` | Author E2E scenario plans and draft exploratory charters (Phase 02b, isolated from Phase 02a) |
| refine | `/refine` | Derive slice DAG, author slice briefs, and produce per-task implementation briefs (Phase 02a) |
| distill | `/distill` | Post-ship distillation — learnings and context promotion |

### Implementation skills (self-discovering — no per-repo setup required)

These skills locate the <company-ai-substrate> substrate automatically (symlink
resolution → env var → conventional paths → ask). They can be invoked
from any working directory — the skill finds the substrate and the target
code repo on its own.

| Skill | Invocation | Purpose |
|-------|------------|---------|
| implement | `/implement` | TDD implementation of a task brief — locates substrate, reads brief, creates worktree in target repo |
| e2e-implement | `/e2e-implement` | Implement E2E test scenarios in the test-suite repo |

**Making these skills discoverable.** Two options (pick one):

1. **Global symlink (recommended):** symlink once to your home `.claude/`:
   ```bash
   ln -s /path/to/<company-ai-substrate>/skills/implement ~/.claude/skills/implement
   ln -s /path/to/<company-ai-substrate>/skills/e2e-implement ~/.claude/skills/e2e-implement
   ```
   Now `/implement` and `/e2e-implement` are available in every repo.

2. **Per-repo bootstrap (optional):** run `scripts/bootstrap-code-repo.sh`
   to install symlinks in a specific code repo's `.claude/` directory.
   This is only needed if you prefer per-repo skill discovery.

## Agents

Three helper agents are defined in `agents/` and mirrored in `.claude/agents/`:

| Agent | File | Purpose |
|-------|------|---------|
| repo-explorer | `agents/repo-explorer.md` | Read-only code lookups, file location, grep |
| reviewer | `agents/reviewer.md` | Diff review against spec, plan, and conventions |
| context-gatherer | `agents/context-gatherer.md` | Surface relevant context entries for a task |

Skills dispatch these agents inline — developers do not invoke them directly.

## Conventions

### Slice naming — NN-slug

Slice directories use the pattern `slices/NN-<slug>/` where `NN` is a two-digit
sequence number and `slug` is a short kebab-case description. The number is the
stable identity — slices are never renumbered once created. Slugs may be updated
for clarity but numbers do not change. Slice naming and DAG authoring are
`/refine` (Phase 02a) outputs — not `/design` outputs.

**`slices/` is conditional.** It is present only for multi-PR solutions (more
than one mergeable deliverable). Single-PR solutions use the no-slice
(lightweight) lane: one solution-level task brief at
`solutions/{name}/tasks/{repo}/task.md` with no `slices/` directory. The
structural trigger ("does this need more than one PR?") is assessed by `/refine`
at Phase 2.0.

If a no-slice solution later needs a second PR, it grows up into the full tree:
create `slices/`, `git mv tasks/{repo}` under `slices/NN-<slug>/tasks/{repo}/`,
author the slice brief(s), and re-run sync (idempotent — no duplicate Solution
issue). See `/refine` for the full grow-up procedure.

### Slice dependencies — `depends_on:` DAG

Slice briefs (`slices/NN-slug/brief.md`) carry a `depends_on:` field listing
the slice directory names they depend on. The validator (`scripts/validate.py`)
checks this DAG for cycles at the solution level. The DAG is authored by
`/refine` (Phase 02a).

### Substrate discovery

`/implement` and `/e2e-implement` locate the substrate automatically:

1. If loaded via symlink → resolve to substrate root
2. If `AI_SUBSTRATE_HOME` env var is set → use it
3. Check conventional paths (`~/<company-ai-substrate>`, `~/repos/<company-ai-substrate>`, etc.)
4. Ask the developer

No env var or per-repo setup is required for the default case. Setting
`AI_SUBSTRATE_HOME` is supported as a fallback but not recommended.

### Worktree pattern

Implementation runs in git worktrees, not in the main checkout. Default layout:

```
<repo-parent>/<repo>-worktrees/<branch-slug>/
```

Override with `AI_WORKTREE_BASE=/custom/base`. After merging, run
`git worktree prune` to clean up stale entries (`clean_gone` pattern).

### YAML frontmatter

Every artifact file carries YAML frontmatter with at least `type: <artifact-type>`.
Full schema reference: `docs/frontmatter-schemas.md`. The validator
(`scripts/validate.py`) enforces required fields per type.

### Context file naming

Shared context entries added during distillation under `context/*/` use the
pattern:

```
YYYY-MM-DD-<author>-<topic>.md
```

This preserves authorship and prevents name collisions when multiple contributors
are working in parallel sessions. Pre-existing structural seed files (e.g.,
`auth-flows.md`, `data-testid.md`) use stable kebab-case names without a date
prefix — the convention applies to new entries added during distillation, not to
the seeded baseline files.

## Curation owner

Curation owner: TBD — none currently assigned; to be named when curation
workload surfaces.
