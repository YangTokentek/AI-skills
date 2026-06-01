---
name: bootstrap-ai-delivery-system
description: Use this skill when setting up an AI-assisted software delivery substrate for a new company, team, or client. It adapts the generic PRD -> Design -> Refine -> Implement -> Distill workflow to that organization's domain, repos, coding standards, issue tracker, quality process, and pilot feature. Use it to scaffold a company-neutral system without copying another organization's private context.
---

# Bootstrap AI Delivery System

Use this skill to create a new company's AI-assisted delivery substrate. The goal is to instantiate the pattern, not copy another company's content.

## Principle

Carry over the durable workflow:

```text
PRD -> Design -> Refine -> Implement -> Distill
```

Replace all company-specific context:

- Domain language and business rules
- Architecture and service boundaries
- Repo names and local conventions
- Issue tracker and project board workflow
- Test strategy, environments, and release gates
- Security, compliance, and data handling constraints

## Default Output

Create or propose a repo shaped like:

```text
<company-ai-substrate>/
  AGENTS.md
  README.md
  context/
    architecture/
    coding/
    domain/
    process/
    quality/
  epics/
    unassigned/epic.md
  skills/
    prd/SKILL.md
    design/SKILL.md
    refine/SKILL.md
    implement/SKILL.md
    distill/SKILL.md
  agents/
    context-gatherer.md
    repo-explorer.md
    reviewer.md
  docs/
    how-to-use.md
    frontmatter-schemas.md
  scripts/
```

Keep optional capabilities out of the first scaffold unless the user asks for them:

- `/epic` for large initiatives
- `/prototype` for UI-heavy product work
- `/e2e-design` and `/e2e-implement` for teams ready to invest in end-to-end automation
- issue tracker sync scripts
- Obsidian or other knowledge-base tooling

## Intake

Ask only what is needed to create a useful first version. Prefer one question at a time.

Gather:

1. Company or team name.
2. Target repo name and location.
3. Main product/domain in plain language.
4. Tech stack and repo topology.
5. Issue tracker: GitHub, Jira, Azure DevOps, Linear, other.
6. Current test layers and release environments.
7. Security or compliance constraints.
8. First pilot feature candidate.

If the user already provided enough information, proceed without asking.

## Workflow

### 1. Choose Scope

Default to a lightweight pilot substrate:

```text
/prd -> /design -> /refine -> /implement -> /distill
```

Add optional skills only when they clearly match the company context.

### 2. Scaffold

Create the directory tree and minimal documents. Use company-neutral names and placeholders where facts are unknown.

Required starter docs:

- `README.md`: what this repo is and the default path
- `AGENTS.md`: how agents should use this substrate
- `docs/how-to-use.md`: team quickstart
- `docs/frontmatter-schemas.md`: minimal artifact metadata
- `context/*/README.md`: what belongs in each context area
- `epics/unassigned/epic.md`: holding area for pilot solutions

Required starter skills:

- `/prd`: capture what the user needs
- `/design`: system shape and contracts
- `/refine`: slices and task briefs
- `/implement`: per-task implementation discipline
- `/distill`: learnings back into context

### 3. Adapt

Do not mention any source company, prior client, or previous employer in generated files unless the user explicitly wants provenance notes.

For each placeholder, prefer "TBD" over invented facts. Add a short "First curation tasks" section listing missing company-specific inputs.

### 4. Pilot

Recommend one real pilot feature. A good pilot:

- Is real enough to expose workflow friction
- Is not business-critical on day one
- Touches one to three repos
- Has observable acceptance criteria
- Can complete within one or two weeks

### 5. Verify

Before finishing:

- No source-company names or domain rules leaked into the target scaffold
- The default path is clear
- Optional skills are clearly marked optional
- The first pilot has a suggested entry point
- Paths and filenames are consistent

## References

Read `references/adaptation-guide.md` when the user asks how to position this inside a new company or when deciding which optional skills to include.
