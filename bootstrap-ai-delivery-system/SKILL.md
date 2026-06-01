---
name: bootstrap-ai-delivery-system
description: Use this skill when setting up an AI-assisted software delivery substrate for a new company, team, or client. It uses the bundled substrate template pack under assets/templates/substrate, adapts the generic PRD -> Design -> Refine -> Implement -> Distill workflow to that organization's domain, repos, coding standards, issue tracker, quality process, and pilot feature, and removes source-organization-specific content before delivery.
---

# Bootstrap AI Delivery System

Use this skill to create a new company's AI-assisted delivery substrate. The goal is to instantiate a proven pattern and bundled template pack, then make it company-neutral and target-company specific before delivery.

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

## Bundled Template Pack

This skill includes reusable starter assets at:

```text
assets/templates/substrate/
  AGENTS.md
  frontmatter-schemas.md
  agents/
    context-gatherer.md
    repo-explorer.md
    reviewer.md
  skills/
    epic/SKILL.md
    prd/SKILL.md
    prototype/SKILL.md
    design/SKILL.md
    refine/SKILL.md
    e2e-design/SKILL.md
    implement/SKILL.md
    e2e-implement/SKILL.md
    distill/SKILL.md
```

Use these assets as the starting point when the user asks to create a real repo. Do not rewrite the pipeline skills from memory.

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
  skills/        Copied from assets/templates/substrate/skills, then adapted
  agents/        Copied from assets/templates/substrate/agents, then adapted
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

Ask only what is needed to create a useful first version. Ask exactly one
question at a time.

Do not ask the user to fill every `TBD` up front. Treat unknowns as normal,
but do not skip the minimum information needed for a useful first scaffold.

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

### Minimum Useful Scaffold

Before declaring the scaffold complete, the following fields must be either
captured from the user's prompt or asked one at a time:

1. Company or team name
2. Target substrate repo name and location
3. Git hosting owner or organization if GitHub/GitLab is used
4. Issue tracker
5. Target code repos
6. Test and release process

If the user already gave any of these values, use them. Do not ask again, and
do not leave that value as `TBD` in generated docs.

If one is missing, ask exactly one short question, wait for the answer, update
the scaffold, then move to the next missing required field.

The first pilot feature and security/compliance constraints are recommended
but can remain `TBD` if the user wants to defer them.

### TBD Handling

When information is missing:

1. Decide whether it is part of the Minimum Useful Scaffold.
2. If it is, ask one short question for that value only.
3. If it is not, write `TBD` and add it to "First curation tasks".
4. After the user answers, update the generated files before asking the next
   missing required question.

Question order, when needed:

1. Target directory/repo name
2. Company or team name
3. Issue tracker
4. Main domain/product area
5. Target code repos
6. Test and release process
7. First pilot feature

Never send a long checklist of TBDs and ask the user to complete all of it.
At the end, include a "First curation tasks" list for non-blocking TBDs.

## Workflow

### 1. Choose Scope

Default to a lightweight pilot substrate:

```text
/prd -> /design -> /refine -> /implement -> /distill
```

Add optional skills only when they clearly match the company context.

### 2. Scaffold

Create the directory tree and copy the bundled template pack. Use company-neutral names and placeholders where facts are unknown.

Use this copy pattern, adjusted for the target path:

```bash
mkdir -p <target>/{context/architecture,context/coding,context/domain,context/process,context/quality,docs,epics/unassigned}
cp -R <this-skill>/assets/templates/substrate/skills <target>/
cp -R <this-skill>/assets/templates/substrate/agents <target>/
cp <this-skill>/assets/templates/substrate/AGENTS.md <target>/AGENTS.md
cp <this-skill>/assets/templates/substrate/frontmatter-schemas.md <target>/docs/frontmatter-schemas.md
```

Then create or adapt the remaining starter docs.

Required starter docs:

- `README.md`: what this repo is and the default path
- `AGENTS.md`: how agents should use this substrate
- `docs/how-to-use.md`: team quickstart
- `docs/frontmatter-schemas.md`: minimal artifact metadata
- `context/*/README.md`: what belongs in each context area
- `epics/unassigned/epic.md`: holding area for pilot solutions

Required starter skills for the lightweight path:

- `/prd`: capture what the user needs
- `/design`: system shape and contracts
- `/refine`: slices and task briefs
- `/implement`: per-task implementation discipline
- `/distill`: learnings back into context

Bundled optional skills can stay in the repo if they are clearly documented as optional, or be removed for a smaller pilot:

- `/epic`
- `/prototype`
- `/e2e-design`
- `/e2e-implement`

### 3. Adapt

Do not mention any source company, prior client, or previous employer in generated files unless the user explicitly wants provenance notes.

After copying templates, scan and replace source-specific assumptions:

- Organization/repo names
- GitHub org and issue URLs
- Board/project names
- Domain examples
- Product-specific terminology
- Environment names
- Security/compliance assumptions

If a template contains a concrete source-specific detail and the target-company equivalent is unknown, replace it with `TBD` and add it to "First curation tasks". Do not pause to ask about every replacement.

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
