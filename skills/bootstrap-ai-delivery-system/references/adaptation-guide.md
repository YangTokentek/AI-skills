# Adaptation Guide

## Positioning

Use this framing:

> This is not a process copied from another company. It is a reusable pattern for AI-assisted software delivery. The workflow is generic; the context is local.

Avoid selling it as an AI tool rollout. Sell it as an artifact discipline:

- Requirements become durable PRDs.
- Technical decisions become reviewed design contracts.
- Implementation work becomes task briefs with clear repo boundaries.
- Learnings become reusable context.

## Required vs Optional

Required for a first pilot:

- `/prd`
- `/design`
- `/refine`
- `/implement`
- `/distill`

Conditional:

- `/epic`: use for large initiatives with multiple solutions.
- `/prototype`: use for UI-heavy features or when product/design needs a visible artifact.
- `/e2e-design`: use when the feature has customer-visible cross-system behaviour.
- `/e2e-implement`: use when the team has stable E2E infrastructure and ownership.

Avoid enabling every capability on day one. A lightweight pilot is easier to adopt and easier to critique honestly.

## Company-Specific Context To Replace

Create local content for:

- Domain glossary
- Business rules
- Architecture overview
- Service ownership boundaries
- Repo conventions
- Build and test commands
- Deployment environments
- Quality standards
- Security and compliance constraints
- Issue tracker workflow

Never copy another company's private domain language, repo names, service boundaries, customer data, or operational rules into a new company's scaffold.

## Pilot Selection

Good pilot:

- One real feature
- One to three repos
- Clear user-observable outcome
- Some design uncertainty, but not existential risk
- Small enough to finish quickly

Poor pilot:

- Pure refactor with no visible acceptance criteria
- Emergency production fix
- Huge migration
- Feature with unresolved business ownership
- Work that needs access the team cannot grant yet

## First Rollout Message

Use simple language:

```text
I would like to pilot a lightweight AI-assisted delivery substrate on one real feature.

The goal is not to force a new process. The goal is to give AI and humans the same clear artifacts: PRD, design decisions, contracts, task briefs, and learnings.

We will start small, measure where it helps or feels heavy, and adapt it to our team.
```
