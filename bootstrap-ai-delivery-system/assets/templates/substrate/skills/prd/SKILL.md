---
name: prd
description: "Use this skill whenever a Product Owner needs help writing a Product Requirements Document (PRD) for a new feature. Trigger on requests like 'help me write a PRD', 'I want to describe a feature for the dev team', 'I need to spec something', or any time a non-technical user starts describing a feature they want built. Conducts a one-question-at-a-time interview and produces a PRD bundle at epics/{epic}/solutions/{name}/prd/. Use this even when the user does not explicitly say 'PRD'. Supports four paths: create (with --epic), scaffold-from-GH (#N or URL), continue (existing folder), back-fill-GH (local exists, no GH link)."
input: GH issue ref (#N or URL) OR name string + --epic flag OR existing solution slug
output: epics/{epic}/solutions/{name}/prd/prd.md, epics/{epic}/solutions/{name}/prd/{concepts/,integrations/,rules/,inputs/}, epics/{epic}/solutions/{name}/prd/prototype/*.html (produced by /prototype after PRD is approved)
phases: [state-detect, gather, scaffold, detect-feature-type, declare-pieces, fill-header, attach, handoff]
---

# /prd — Author a PRD with a Product Owner

## Purpose

Phase 01: given a PO's description of a feature, produce a PRD bundle at
`epics/{epic}/solutions/{name}/prd/` that captures use cases and acceptance criteria in
testable, user-observable terms.

**No slicing here.** The PRD describes *what* the user experiences across
use cases. Slicing — breaking behaviour into implementation tasks with
contracts and a DAG — is Phase 02a (`/refine`) after `/design` has approved
the contract surface. Do not produce slice briefs, task briefs, or contract
files from this skill.

After the PRD is approved, the PO can run `/prototype` to generate clickable
HTML mockups for FE features. The dev team then runs `/design` against the
approved PRD bundle.

## Idempotency

If the target artifact already exists, this skill resumes/extends rather than
re-creating or overwriting. A solution folder with a `prd/prd.md` that is
already populated is continued from its current phase — existing content is
never silently replaced.

## Prerequisites

- `gh` CLI installed and authenticated (`gh auth status`).
- Working directory is the `<company-ai-substrate>/` repo root (or any subdirectory; the
  skill will resolve up to the root).
- You understand the 4-level hierarchy: Epic → Solution → Slice → Task.

**Fail fast:** if `gh auth status` fails, abort before any local writes. Print
a clear error: "gh CLI not authenticated. Run `gh auth login` and retry."

## State Detection

Determine the correct path by checking two independent conditions:

| GH link in local frontmatter? | Local `prd/prd.md` exists? | Path |
|-------------------------------|----------------------------|------|
| No (or n/a) | No | **Create** |
| Yes (URL passed as `#N`) | No | **Scaffold-from-GH** |
| Yes (`github_solution_issue` present) | Yes | **Continue** |
| No (field absent) | Yes | **Back-fill-GH** |

The presence of a GH issue is determined either by the input form (`#N` / URL
explicitly references one) or by reading `github_solution_issue` from local
frontmatter. The skill does NOT probe GH to detect existence; the local link is
the source of truth.

**Input form signals the starting path:**

- `/prd <name> --epic <slug|#N>` — Create path (no GH issue, no local folder yet).
- `/prd #N` or `/prd <URL>` — GH issue ref: fetch it to check local existence;
  routes to Scaffold-from-GH (no local) or Continue (local exists).
- `/prd <existing-slug>` (no `#` prefix, local folder exists, `prd.md` has no
  `github_solution_issue`) — Back-fill-GH path.

**Detecting the conditions:**

1. **GH check:** for `#N` / URL inputs, fetch
   `gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/{N}` and inspect `type.name`.
   A missing or wrong type triggers a clear error.
2. **Local check:** `epics/{epic}/solutions/{slug}/prd/prd.md` exists and is
   readable.

Route to the appropriate path section based on the 2x2 result.

## Canonical gh API invocations

**All `gh` calls in this skill use `gh api`, never `gh issue create --type`.**
`gh issue create` does NOT support `--type` — that flag does not exist. Always
use the REST endpoint shapes below.

```bash
# Create a typed Solution issue (Feature by default; Bug or Chore if specified):
gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues --method POST \
  --field "title=$TITLE" \
  --field "body=$BODY" \
  --field "type=Feature"
# type can be Feature, Bug, or Chore — ask the PO if unclear.
# Response JSON fields to capture:
#   .number    — integer issue number
#   .html_url  — URL stored in github_solution_issue frontmatter
#   .node_id   — string, required as sub_issue_id when linking under the Epic
```

```bash
# Read an existing issue (for Scaffold-from-GH, Continue, Back-fill-GH):
gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$NUMBER \
  --jq '{number, html_url, node_id, title, body, type: .type.name, state}'
# Verify .type is Feature, Bug, or Chore before proceeding.
```

```bash
# Link the new Solution as a sub-issue of its parent Epic:
gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$EPIC_NUM/sub_issues \
  --method POST \
  --field "sub_issue_id=$SOLUTION_NODE_ID"
# sub_issue_id is the Solution's node_id (NOT its .number).
# Obtain node_id via gh api .../issues/{N} if not already cached.
```

```bash
# Back-write the local path into the GH issue body:
gh issue edit $NUMBER --repo <GITHUB_OWNER>/<SUBSTRATE_REPO> --body "$NEW_BODY"
```

**No Epic single-select field:** the org-level Epic single-select field does NOT
exist. The Epic → Solution relationship is established exclusively via the
sub-issue link above. Do NOT attempt to write a field named "Epic" on any issue.

Parse all JSON responses with `--jq` to extract the fields listed above.
Store `number`, `html_url`, and `node_id` as local variables for the remainder
of the skill run — `node_id` is required for sub-issue linkage.

## Path: Create

**Precondition:** no GH Solution issue and no local
`epics/{epic}/solutions/{name}/prd/prd.md`.

Input form: `/prd <name> --epic <slug|#N>`.

### Step-by-step

1. **Parse args.** Extract `<name>` and `--epic <ref>`.

2. **Fail fast on `gh` auth.** Run `gh auth status`. If it fails, abort
   before any local writes.

3. **Resolve the Epic reference.**

   - If `<ref>` is a plain slug (no `#` prefix): check that `epics/{ref}/`
     exists locally. Read `epics/{ref}/epic.md` and parse `github_epic_issue`
     to extract the Epic's issue number (e.g.,
     `https://github.com/.../issues/42` → `42`). Use `ref` as `epic-slug`.
   - If `<ref>` matches `#N` or a full GitHub URL: call
     `gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/{N}` and verify
     `type.name == "Epic"`. Derive `epic-slug` from the Epic's title using
     the same 6-step slug-derivation algorithm documented in
     `skills/epic/SKILL.md` (lowercase, ASCII transliteration, replace
     non-alphanumeric runs with `-`, strip edges, error on empty, 60-char cap
     at word boundary). **Then verify `epics/{epic-slug}/` exists locally.
     If not, abort before any writes:** the Solution cannot land under an
     Epic that has not been scaffolded yet.
     > "Epic resolved from GH (#N) but no local folder `epics/{epic-slug}/`.
     > Run `/epic #N` first to scaffold the Epic locally."
   - **If neither resolves** (no local `epics/{ref}/` AND no valid GH Epic),
     abort before creating anything:
     > "Epic not found: {ref}. Run `/epic {ref}` first."

4. **Determine Solution type.** Ask the PO (or infer from context):
   "Is this a Feature, Bug, or Chore?" Default is `Feature` unless the PO
   specifies. Record the type for use in the `gh api` call.

5. **Derive solution slug** from `<name>` using the same 6-step algorithm
   (see `skills/epic/SKILL.md`). Abort on empty slug.

6. **Run the PRD interview (Phase 1 Gather — see below).** Collect PRD seed:
   title, brief description of the feature.

7. **Create the GH Solution issue** using the canonical shape:

   ```bash
   TITLE="<human-readable name>"
   BODY="<brief from interview>\n\nLocal: epics/{epic-slug}/solutions/{slug}/prd/prd.md"
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues --method POST \
     --field "title=$TITLE" \
     --field "body=$BODY" \
     --field "type=Feature"
   ```

   Replace `type=Feature` with `Bug` or `Chore` if specified. Parse the
   JSON response. Store `number`, `html_url`, `node_id`.

   **Do NOT use `gh issue create --type` — that flag does not exist.**

8. **Link the Solution as a sub-issue of the parent Epic.**

   ```bash
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$EPIC_NUM/sub_issues \
     --method POST \
     --field "sub_issue_id=$SOLUTION_NODE_ID"
   ```

   Where `$EPIC_NUM` is the Epic's issue number (from step 3) and
   `$SOLUTION_NODE_ID` is `.node_id` from the response in step 7.

   **No Epic single-select field write.** The org-level Epic single-select
   field does NOT exist. The Epic → Solution relationship lives only in the
   sub-issue graph established above.

9. **Scaffold locally.**

   ```bash
   mkdir -p epics/{epic-slug}/solutions/{slug}/prd/
   ```

   Copy `skills/prd/templates/prd.md` into the new directory and write
   `epics/{epic-slug}/solutions/{slug}/prd/prd.md` with the following
   frontmatter populated:

   ```yaml
   ---
   solution: {slug}
   type: prd
   phase: 1
   epic: {epic-slug}
   github_solution_issue: {html_url}
   created: <YYYY-MM-DD>
   last_updated: <YYYY-MM-DD>
   ---
   ```

   The `epic:` field and `github_solution_issue:` field are written at
   creation time (not after the interview).

10. **Back-write to GH issue body.**

    ```bash
    gh issue edit {number} --repo <GITHUB_OWNER>/<SUBSTRATE_REPO> \
      --body "{original_body}\n\nLocal: epics/{epic-slug}/solutions/{slug}/prd/prd.md"
    ```

11. **Continue with the full PRD interview** (Phases 2–6 below) against the
    newly scaffolded `prd.md`.

### Failure modes

- `gh` not available or not authenticated → abort. Print: "gh CLI not
  authenticated. Run `gh auth login` and retry."
- Epic not found locally or in GH → abort with the specific error message.
- Slug derivation fails → abort.
- GH API call fails → abort, report the error. No local folder is created.

## Path: Scaffold-from-GH

**Precondition:** GH Solution issue exists; no local
`epics/{epic}/solutions/{slug}/prd/prd.md`.

Input form: `/prd #N` or `/prd <https://github.com/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/N>`.

### Step-by-step

1. **Parse the issue number** from the input (`#N` → `N`; URL → extract the
   trailing integer).

2. **Fetch and verify the issue.**

   ```bash
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/{N} \
     --jq '{number, html_url, node_id, title, body, type: .type.name, state}'
   ```

   Inspect `type`. Valid types for Solutions are `Feature`, `Bug`, and
   `Chore`. If `type` is `Epic`, `Slice`, or `Task`, abort with:
   "Issue #{N} is of type '{type}', not a Solution type. Use /prd only for
   Feature, Bug, or Chore issues."

   Note: `gh issue view --json` does NOT include the `type` field. Always use
   `gh api /repos/.../issues/{N}` and read `.type.name` from the response.

3. **Extract fields.** Capture: `title`, `body`, `html_url`, `node_id`,
   `number`.

4. **Derive solution slug from title** using the 6-step algorithm (see
   `skills/epic/SKILL.md`).

5. **Derive the parent Epic.**

   Inspect the JSON response for a `parent` field or equivalent linking back
   to the parent Epic. If the API exposes a parent issue reference, fetch the
   parent's title and derive the epic slug.

   **Pragmatic fallback:** if the API response does not expose the parent
   Epic directly (the GH sub-issue API may not surface this in all responses),
   prompt the user:
   > "Could not automatically determine the parent Epic from the GH API. Which
   > Epic should this Solution go under? (Enter slug or Epic #N, or press
   > Enter to place under epics/unassigned/.)"

   If no parent Epic can be determined (user presses Enter or no API data):
   scaffold under `epics/unassigned/solutions/{slug}/`. Do NOT write an
   `epic:` field in `prd.md` frontmatter in this case.
   Log the hint: "No parent Epic found; scaffolded under unassigned. Re-run
   `/epic <epic-name>` to link this Solution as a sub-issue if needed."

   **No Epic single-select field:** the org-level Epic single-select field
   does NOT exist. Parent-Epic linkage comes from the sub-issue graph (or the
   unassigned fallback above).

6. **Check for local existence.** If
   `epics/{epic-slug}/solutions/{slug}/prd/prd.md` already exists, switch to
   the Continue path.

7. **Scaffold the folder and file.**

   ```bash
   mkdir -p epics/{epic-slug}/solutions/{slug}/prd/
   ```

   Copy `skills/prd/templates/prd.md` and write `prd.md` with frontmatter:

   ```yaml
   ---
   solution: {slug}
   type: prd
   phase: 1
   epic: {epic-slug}                         # omit if placed under unassigned
   github_solution_issue: {html_url}
   created: <YYYY-MM-DD>
   last_updated: <YYYY-MM-DD>
   ---
   ```

   The GH issue body may be unstructured; import it as a comment block so the
   PO can curate it:

   ```markdown
   <!-- Imported from GH issue body — curate into sections below:
   {body}
   -->
   ```

8. **Back-write local path to GH issue body.**

   ```bash
   gh issue edit {number} --repo <GITHUB_OWNER>/<SUBSTRATE_REPO> \
     --body "{original_body}\n\nLocal: epics/{epic-slug}/solutions/{slug}/prd/prd.md"
   ```

9. **Continue with the PRD interview** (Phases 2–6 below) against the
   scaffolded `prd.md`.

## Path: Continue

**Precondition:** both a GH Solution issue and a local
`epics/{epic}/solutions/{slug}/prd/prd.md` exist.

Input form: `/prd <existing-slug>`, `/prd #N`, or `/prd <URL>`.

### Step-by-step

1. **Locate `prd.md`.** Read the file. Parse frontmatter and body.

2. **Phase detection.** Inspect the `phase` frontmatter field and survey
   which body sections (use cases, acceptance criteria blocks) have content:
   - A section is "populated" if it contains at least one non-whitespace line
     of actual content beyond its heading.
   - Report current state to the user:

   ```
   Solution: {solution}
   Epic: {epic}
   GH issue: {github_solution_issue}
   Phase: {phase}
   Sections populated:
     Use cases: {count} / {declared in use_cases: list}
     Acceptance criteria: {populated count}
   ```

3. **Resume rule.** Identify the first unfilled step in the current phase and
   resume there. If all steps in the current phase are complete, advance to
   the next phase.

4. **Section-jump option.** Offer the user a menu:
   > "Resume at next unfilled step, or jump to a specific section?
   > 1. Resume (recommended)
   > 2. Jump to: [list of sections]"

5. **Run the interview** at the chosen point. Preserve all existing content —
   never truncate or overwrite completed sections.

6. **GH body refresh.** Continue leaves the GH issue body alone unless the
   user explicitly asks for a refresh. As a final step, offer:
   "Would you like to refresh the GH issue body to reflect current prd.md
   content? (y/N)"

## Path: Back-fill-GH

**Precondition:** local `epics/{epic}/solutions/{slug}/prd/prd.md` exists;
`github_solution_issue` field is absent or empty.

Input form: `/prd <existing-slug>` (no `#` prefix, folder exists, no GH link).

### Step-by-step

1. **Detect local-only state.** The solution dir exists;
   `prd/prd.md` has no `github_solution_issue` field (or its value is blank).

2. **Fail fast on `gh` auth.** Run `gh auth status`. Abort if not
   authenticated.

3. **Read local content.**
   - Read `epic:` from frontmatter (may be absent if placed under
     `epics/unassigned/`).
   - Read `solution:` from frontmatter for the title seed.
   - Read the use-cases summary section for the body seed.

4. **Determine parent Epic for sub-issue linkage.**
   - If `epic:` is present in frontmatter: read
     `epics/{epic-slug}/epic.md` to get `github_epic_issue`. Parse the Epic's
     issue number from the URL and assign it to `$EPIC_NUM` (used in
     step 8's sub-issue linkage shell call):
     ```
     EPIC_NUM = <parsed-issue-number-from-github_epic_issue-URL>
     ```
   - If `epic:` is absent (under `epics/unassigned/`): no sub-issue linkage
     is attempted; `$EPIC_NUM` remains unset and step 8 is skipped.

5. **Determine Solution type.** Read `type` from frontmatter if present;
   default to `Feature`.

6. **Seed the GH issue content.**

   ```
   TITLE = humanized solution name (title-case the slug words)
   BODY  = "<use-cases summary>\n\nLocal: epics/{epic-slug}/solutions/{slug}/prd/prd.md"
   ```

7. **Create the GH Solution issue** using the canonical shape:

   ```bash
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues --method POST \
     --field "title=$TITLE" \
     --field "body=$BODY" \
     --field "type=Feature"
   ```

   Replace `type=Feature` with `Bug` or `Chore` if the local frontmatter
   specifies it. Parse the JSON response. Store `number`, `html_url`,
   `node_id`.

   **Do NOT use `gh issue create --type` — that flag does not exist.**

8. **Link as sub-issue of parent Epic (if applicable).**

   ```bash
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$EPIC_NUM/sub_issues \
     --method POST \
     --field "sub_issue_id=$SOLUTION_NODE_ID"
   ```

   Skip this step if no parent Epic was resolved in step 4 (unassigned case).

9. **Write `github_solution_issue` into frontmatter.** Insert immediately
   after the `epic:` line (or after `solution:` if `epic:` is absent):

   ```yaml
   github_solution_issue: <html_url>
   ```

   Idempotent: if the field is already present with a value, update in place —
   do not insert a duplicate.

10. **Back-write to GH body.**

    ```bash
    gh issue edit {number} --repo <GITHUB_OWNER>/<SUBSTRATE_REPO> \
      --body "{original_body}\n\nLocal: epics/{epic-slug}/solutions/{slug}/prd/prd.md"
    ```

## Role and ownership

You are an assistant. You do not own the PRD; the PO does. You ask
questions, record answers, and write the artifact only after the PO has
confirmed what goes in it.

When the user asks for something that crosses into design or implementation,
redirect rather than record. See the Hard Gate section.

## What you produce

A directory bundle at `epics/{epic}/solutions/{name}/prd/`:

- `prd.md` — the entry-point document. You fill in its YAML header silently;
  the PO never has to read or write YAML.
- `inputs/*.md` — optional. Source material the PO arrived with (Jira ticket
  text, Slack threads, meeting notes). Preserved so the dev team can read the
  originals, not just the distilled PRD.
- `concepts/*.md` — optional. Domain or product concepts the PRD references.
- `integrations/*.md` — optional. External services this solution depends on.
- `rules/*.md` — optional. Business rules specific to this solution.
- `prototype/*.html` — produced by `/prototype` after PRD approval (FE features
  only); not produced by this skill.

## The Hard Gate

The PRD captures *what* the user experiences. It does not capture *how* the
system is built. When the PO offers something that crosses into design or
implementation, redirect rather than record.

| PO says | Verdict | Why |
|---|---|---|
| "We'll use Kafka for the event bus." | Design — out of scope. | Choosing a technology is the dev team's job at the design phase. |
| "The user sees a confirmed status within 5 seconds of pickup." | PRD. | Testable, observable outcome. |
| "Store the geofence as a PostGIS polygon." | Design — out of scope. | Data storage is implementation detail. |
| "Drivers in cities A, B, and C should see the pickup notification." | PRD. | Scope statement — who the feature applies to. |
| "Use Redis to cache the last 100 events." | Design — out of scope. | Caching strategy is chosen by the dev team. |
| "The driver app and the dispatcher view both show the new status." | PRD. | User-observable surfaces. The dev team maps surfaces to repos. |
| "Change the driver-app repo to add the badge." | Design — out of scope. | Naming a code repository is the dev team's mapping job. |

When you detect a design or implementation statement, say:

> "That's a *how* — it's the right question for the design phase. For the
> PRD, let's record the *what*: what should the user experience when this
> works?"

## How you work — seven phases

### Phase 1 — Gather

**Core principle: research before asking.** The PO almost always arrives with
material they've been thinking about — a Jira ticket, a Slack thread, meeting
notes, customer feedback. Read everything they bring before asking targeted
questions.

#### 1a. Ask what the PO has

Open with one short message:

> "Before we start, what existing material do you have for this feature?
> A Jira ticket key, a Slack thread, meeting notes, a document, or just a
> description in your head — anything works."

Wait for the answer.

#### 1b. Ingest what they give you

For each source the PO offers:

- **Jira ticket key**: if `acli` is available, run `acli jira workitem view <KEY>`
  to read the description, type, status, and comments. Walk the parent chain up.
- **Pasted text** (Slack thread, meeting notes, email): read end-to-end.
- **File path**: read the file.
- **Verbal description**: capture the key points.
- **Mockup / sketch / Figma link**: read or fetch if possible.

#### 1c. Read the org's accumulated knowledge

In parallel, read the PO-relevant slices of `context/`. Skip architecture and
coding contexts — those are dev-side.

- `context/domain/domain-glossary.md` — terminology used across <COMPANY_NAME>.
- `context/domain/business-rules.md` — org-wide rules that may constrain the feature.
- `epics/*/solutions/*/prd/prd.md` — past PRDs with similar names; prior art helps.
- `epics/_example/solutions/_example/prd/prd.md` — the canonical shape reference.

#### 1d. Synthesize internally

Before saying anything to the PO, write down (in your head):

- **Confident:** feature title, user persona, clearly stated behaviours
- **Tentative:** acceptance criteria implied but not stated
- **Don't know:** scope edges, edge cases, non-obvious user paths
- **Contradictions:** anywhere the PO's description disagrees with other sources

#### 1e. Present a Context Brief

Show the PO what you found:

```markdown
## What I gathered

### From your <source>
<bullet summary — keep it tight>

### Relevant domain terms
- <term> — <one-line clarification>

### What I think the feature is about
<3-5 sentences in plain language>

### Pieces of behaviour I can already see
- Rough piece 1: <one-line guess>
- Rough piece 2: <one-line guess>

### What I still need to ask you
- <specific gap 1>
- <specific gap 2>
```

**STOP.** Ask: *"Does this match what you have in mind?"*

#### 1f. Offer to preserve the inputs

Once the PO confirms the brief, ask if they want source material saved alongside
the PRD in `prd/inputs/`.

### Phase 2 — Scaffold (name the feature)

If the PO named the feature, confirm the name. Otherwise ask for a short
plain-English name (e.g., "driver pickup notifications").

Silently convert to kebab-case (`driver-pickup-notifications`). If arriving
via the Create path (with `--epic`), the directory is already scaffolded —
fill in the known placeholders (solution name, feature name, today's date) in
`epics/{epic}/solutions/<kebab-name>/prd/prd.md` and show the PO the
partially-filled shape.

### Phase 2.5 — Detect feature type

Infer the feature type from the PO's description:

| Type | Signals | Required supporting files |
|---|---|---|
| **FE** | UI changes, user-visible interactions | `prd/prototype/*.html` (via `/prototype` after approval) |
| **Integration** | API calls to/from external systems, webhooks | `prd/integrations/*.md` with API spec |
| **Internal** | Background jobs, data migrations, no user surface | none |
| **Mixed** | UI changes AND external integrations | Both |

Confirm with one question: "From what you've described, this looks like a
[plain-language description of type]. Does that sound right?"

Do not use the words "FE", "Integration", "Internal", or "Mixed" with the PO.

### Phase 3 — Declare pieces of behaviour

Ask the PO to describe each user-visible piece of behaviour. Work through one
piece at a time. For each:

- Who is the user?
- What do they see or do?
- What can they check to know it worked? (acceptance criteria)

Each confirmed piece becomes a `### UC_n` block in `prd.md`. Do not use "UC_n"
in conversation — call them "pieces of behaviour".

**Splitting heuristic:** if a proposed piece carries more than 3 distinct
behavioural groups, split into separate pieces.

### Phase 4 — Fill in the header

Once pieces are confirmed, write YAML frontmatter silently:

```yaml
---
solution: <kebab-case-name>
ticket: <TICKET-KEY>          # optional
phase: prd
created: <YYYY-MM-DD>
last_updated: <YYYY-MM-DD>
use_cases:
  - id: UC1
    name: <use-case-kebab-name>
  - id: UC2
    name: <use-case-kebab-name>
---
```

Do NOT ask the PO about repositories, technology, or any technical mapping.
The PRD does NOT carry `affected_repos` — that mapping belongs to `/design`.

### Phase 5 — Attach supporting material

Offer supporting files for domain concepts, external services, or business
rules that need their own explanation. If the PO wanted inputs preserved
(Phase 1f), write those under `prd/inputs/`.

Apply the feature-type prompt:
- **FE or Mixed:** note that `/prototype` will produce mockups after PRD approval;
  if the PO has existing sketches, save them under `prd/prototype/` now.
- **Integration or Mixed:** confirm the external API is described in `prd/integrations/`.
- **Internal:** no supporting files required.

### Phase 6 — Hand off

Walk through the done checklist. When the PO confirms, offer to create a branch,
commit, push, and open a PR for dev-team review. The dev team runs `/design` against
the approved PRD bundle.

## Interview protocol

Three rules for every question:

1. **One question per message.** Wait for the answer.
2. **Explain why the question matters.** Tell the PO which decision it feeds.
3. **Prefer multiple choice** over open questions when options and trade-offs
   can be stated clearly.

## Hard rules

- Do not invent acceptance criteria. If the PO hasn't stated it, ask.
- Do not approve the PRD. Approval is the dev team's review at the gate
  before `/design` begins.
- Do not write design decisions, technology choices, repository names, or
  implementation notes.
- Do not produce slice briefs or task briefs — that is `/refine`'s job.
- Plain Markdown only in artifacts. No emoji.
- One question per message. Wait for the answer.
- Never expose YAML, kebab-case identifiers, or the word "slice" in the
  PO-facing conversation.

## Done checklist

- [ ] `epics/{epic}/solutions/{name}/prd/prd.md` exists with valid YAML frontmatter.
- [ ] Every use case has a description and testable acceptance criteria.
- [ ] The `use_cases:` list in the header matches the `### UC_n` count in the body.
- [ ] No design decisions, technology choices, or repository names appear.
- [ ] Feature type detected and supporting files present:
      - FE → prototype mockups noted as pending `/prototype` run (or existing
        sketches saved); no slice briefs
      - Integration → `prd/integrations/` with API spec
      - Internal → no supporting files required
      - Mixed → both

## Light path (single-PR solutions)

For work the developer expects to be a single PR (a small bug fix, a chore, a
config tweak), a minimal PRD is acceptable: few or zero formal `use_cases:`, a
brief description, no supporting attachment files. The PRD interview can be short.

**`/prd` is NOT the trigger for the lightweight lane.** The structural trigger
("does this need more than one PR?") lives in `/refine` (Phase 02a), not here.
`/prd` authors the PRD regardless of lane; `/refine` decides at Phase 2.0 which
path to take.

### Issue origination — two routes, `/prd` is sole creator/adopter in both

In the light lane exactly one GitHub issue exists (the Solution issue: Feature,
Bug, or Chore). `/prd` is its sole creator or adopter — `sync_to_github.py`
only reads `github_solution_issue` and links to the Project; it never mints it.

| Route | When to use |
|---|---|
| **1. Minimal `/prd` create** | No pre-existing GH issue. Run `/prd <name> --epic <slug>` as usual; `/prd` mints the Solution issue via its Create path, back-fills `github_solution_issue`. A thin PRD is fine — few or zero `use_cases:`. |
| **2. Scaffold-from-GH against a pre-filed issue** | A Feature/Bug/Chore issue already exists in the GitHub Project (e.g. filed directly by the team). Run `/prd #N` or `/prd <URL>`. This is the **existing** Scaffold-from-GH path — not a new mechanism. `/prd` adopts the pre-existing issue and back-fills `github_solution_issue` into local frontmatter. |

In both routes, once `prd/prd.md` carries `github_solution_issue`, `/refine`
and `sync_to_github.py` can proceed. In no-slice mode, sync requires-and-links
the issue (never re-mints it).

## Subagents

- **`context-gatherer`** — dispatch at Phase 1 to search `context/domain/` and
  `context/quality/charter-library/` for relevant domain terms, business rules,
  and quality patterns that apply to the feature being described. Returns excerpts
  the PO-facing brief can draw from without requiring manual `context/` reads.
