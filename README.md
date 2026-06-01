# AI Skills

Personal Codex skills.

## Skills

- `bootstrap-ai-delivery-system` — scaffolds a company-neutral AI-assisted delivery substrate using the PRD -> Design -> Refine -> Implement -> Distill workflow.

This skill includes a bundled substrate template pack:

```text
skills/bootstrap-ai-delivery-system/assets/templates/substrate/
  AGENTS.md
  frontmatter-schemas.md
  agents/
  skills/
    epic/
    prd/
    prototype/
    design/
    refine/
    e2e-design/
    implement/
    e2e-implement/
    distill/
```

The template pack is intentionally company-neutral. Before using it in a new
organization, replace placeholders such as `<COMPANY_NAME>`,
`<company-ai-substrate>`, `<GITHUB_OWNER>`, and `<SUBSTRATE_REPO>`.

## Install

Copy a skill folder into your local Codex skills directory:

```bash
cp -R skills/bootstrap-ai-delivery-system ~/.codex/skills/
```

The installed skill should contain:

```text
~/.codex/skills/bootstrap-ai-delivery-system/SKILL.md
```
