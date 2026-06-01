---
name: epic
description: "Use when creating a new Epic (top-level roadmap grouping) or working with an existing Epic GH issue. Issue-first — every Epic has a GH issue before its folder. Supports four paths: create, scaffold-from-GH, continue, back-fill-GH."
input: name string OR GH issue ref (#N or URL) OR existing epic slug
output: epics/{slug}/epic.md (+ optional design/)
---

# /epic — Create or manage a top-level Epic

## Purpose

An Epic is the top level of the four-level hierarchy:

```
Epic → Solution (Feature/Bug/Chore) → Slice → Task
```

Epics group related Solutions under a shared roadmap goal. Every Epic is
**issue-first**: a GitHub Epic issue must exist before the local folder is
created. The folder name is a clean kebab-case slug derived from the issue
title; the GH issue number and URL are recorded only in frontmatter, never
in the folder name.

Use this skill to:
- Create a new Epic from scratch (Create path).
- Scaffold a local `epic.md` from an existing GH Epic issue (Scaffold-from-GH).
- Continue working on an Epic that already has both a GH issue and a local folder
  (Continue path).
- Back-fill a GH Epic issue for a local `epic.md` that was created without one
  (Back-fill-GH path).

After any path, the skill offers the Orphan-Migration Prompt: move orphan
Solutions from `epics/unassigned/` under the new (or continued) Epic.

## Prerequisites

- `gh` CLI installed and authenticated (`gh auth status`).
- Working directory is the `<company-ai-substrate>/` repo root (or any subdirectory; the
  skill will resolve up to the root).
- You understand the 4-level hierarchy: Epic → Solution → Slice → Task.
- `epics/unassigned/` exists (created in Slice 2 of TASK-ADD-EPIC-HIERARCHY-LEVEL).

**Fail fast:** if `gh auth status` fails, abort before any local writes. Print
a clear error: "gh CLI not authenticated. Run `gh auth login` and retry."

## State Detection

Determine the correct path by checking two independent conditions:

| GH Epic issue exists? | Local `epic.md` exists? | Path |
|-----------------------|------------------------|------|
| No | No | **Create** |
| Yes | No | **Scaffold-from-GH** |
| Yes | Yes | **Continue** |
| No | Yes | **Back-fill-GH** |

**Detecting the conditions:**

1. **Input form** signals the starting point:
   - `/epic <name>` where `<name>` is a plain string (not `#` prefix, not a URL)
     → treat as Create or Back-fill-GH depending on whether a local folder with
     that slug already exists and has an `epic.md` without `github_epic_issue`.
   - `/epic #N` or `/epic <https://github.com/.../issues/N>` → GH issue ref;
     fetch it to confirm type, then check local existence → Scaffold-from-GH or
     Continue.
   - `/epic <slug>` where `<slug>` is an existing directory name under `epics/`
     → check local `epic.md` for `github_epic_issue`; if absent → Back-fill-GH;
     if present → Continue.

2. **Local check:** `epics/{slug}/epic.md` exists and is readable.

3. **GH check:** for `#N` / URL inputs, fetch `gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/{N}`
   and inspect `type.name`. A missing or wrong type triggers a clear error.

Route to the appropriate section based on the 2x2 result.

## Slug Derivation

The Epic folder name (slug) is derived from the Epic title. The algorithm
(implemented in `scripts/slug.py` — import from there for programmatic use):

1. **Lowercase** the title string.
2. **ASCII transliteration** — strip combining diacritics (accents). Map
   common ligatures/extended Latin to ASCII equivalents (e.g., `ü → u`,
   `ö → o`, `ß → ss`).
3. **Replace runs of non-alphanumeric characters** with a single `-`.
4. **Strip leading and trailing `-`**.
5. **Empty result → ERROR.** Do not create any folder or GH issue. Report:
   "Could not derive a slug from the given title. Provide a name with at
   least one alphanumeric character."
6. **Truncate to 60 characters** at the last `-` boundary within the 60-char
   window (preserves whole words). If the first word itself exceeds 60 chars,
   truncate hard at 60 and strip any trailing `-`.

**Examples:**

| Title | Slug |
|-------|------|
| `"Billing revamp"` | `billing-revamp` |
| `"Föö Bar!"` | `foo-bar` |
| `"Add tax line"` | `add-tax-line` |
| `"Uber-Brunnhilde's 2025"` | `uber-brunnhildes-2025` |
| `"!!"` | ERROR |
| `"This is a very long title that goes well beyond sixty characters in length"` | `this-is-a-very-long-title-that-goes-well-beyond-sixty` |

For any path where the slug is read from an existing folder name (continue,
back-fill-GH), use the folder name directly — do not re-derive it.

## Canonical gh API invocations

**All `gh` calls in this skill use `gh api`, never `gh issue create --type`.**
`gh issue create` does NOT support `--type` — that flag does not exist. Always
use the REST endpoint shapes below.

```bash
# Create a typed issue (use type=Epic for this skill):
gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues --method POST \
  --field "title=$TITLE" \
  --field "body=$BODY" \
  --field "type=Epic"
# Response JSON fields to capture:
#   .number    — integer issue number (used in CLI commands and sub-issue calls)
#   .html_url  — URL stored in github_epic_issue frontmatter
#   .node_id   — string, required as sub_issue_id when linking child issues
```

```bash
# Read an existing issue (for Scaffold-from-GH, Continue, Back-fill-GH):
gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$NUMBER \
  --jq '{number, html_url, node_id, title, body, type: .type.name, state}'
# Verify .type == "Epic" before proceeding.
```

```bash
# Link a Solution issue as a sub-issue of the Epic:
gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$EPIC_NUM/sub_issues \
  --method POST \
  --field "sub_issue_id=$SOLUTION_NODE_ID"
# Note: sub_issue_id is the Solution's node_id (NOT its .number).
#       Obtain node_id via gh api .../issues/{solution_number} if not cached.
```

```bash
# Read sub-issues of the Epic (inspection / verification):
gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$EPIC_NUM/sub_issues
```

```bash
# Back-write a link to the local file into the GH issue body:
gh issue edit $NUMBER --repo <GITHUB_OWNER>/<SUBSTRATE_REPO> --body "$NEW_BODY"
```

Parse all JSON responses with `--jq` to extract the fields listed above.
Store `number`, `html_url`, and `node_id` as local variables for the
remainder of the skill run — `node_id` is required for sub-issue linkage
in the Orphan-Migration Prompt.

## Path: Create

**Precondition:** no GH Epic issue and no local `epics/{slug}/epic.md`.

### Step-by-step

1. **Derive slug from input name.** Apply the 6-step Slug Derivation algorithm.
   Abort on error (empty slug).

2. **Fail fast on `gh` auth.** Run `gh auth status`. If it fails, abort before
   any local writes.

3. **Interactive interview.** Ask one question at a time; wait for each answer:

   - "Who will own this Epic?" (the name or team responsible for delivery)
   - "In one paragraph, what is this Epic about? This text seeds the GH issue
     body — it can be refined later."

4. **Create the GH Epic issue.** Run:

   ```bash
   TITLE="<human-readable title from input name>"
   BODY="<paragraph from step 3>\n\nLocal: epics/{slug}/epic.md"
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues --method POST \
     --field "title=$TITLE" \
     --field "body=$BODY" \
     --field "type=Epic"
   ```

   Parse the JSON response. Store `number`, `html_url`, `node_id`.

   **Do NOT use `gh issue create --type` — that flag does not exist.**

5. **Scaffold locally.**

   ```bash
   mkdir -p epics/{slug}
   ```

   Write `epics/{slug}/epic.md`:

   ```markdown
   ---
   name: <human-readable title>
   type: epic
   status: draft
   owner: <owner from interview>
   github_epic_issue: <html_url>
   ---

   ## Goals

   (Describe the overarching goal of this Epic — what problem does it solve
   and for whom?)

   ## Planned features / scope

   (List the Solutions / features planned under this Epic.)

   ## Non-scope

   (Explicitly list what is NOT part of this Epic, to prevent scope creep.)

   ## Notes

   (Working notes, open questions, links to prior art.)
   ```

6. **Back-write to GH issue body.**

   ```bash
   gh issue edit {number} --repo <GITHUB_OWNER>/<SUBSTRATE_REPO> \
     --body "{original_body}\n\nLocal: epics/{slug}/epic.md"
   ```

   This ensures the GH issue contains the path to the local file.

7. **If `--design` flag is present,** perform the steps in the `--design` flag
   section (see below).

8. **Run the Orphan-Migration Prompt** (see below).

### Failure modes

- `gh` not available or not authenticated → abort before any local writes.
  Print: "gh CLI not authenticated. Run `gh auth login` and retry."
- Slug derivation fails → abort. Print: "Could not derive a slug from the
  given title."
- GH API call fails → abort, report the error body from `gh api`. No local
  folder is created.

## Path: Scaffold-from-GH

**Precondition:** GH Epic issue exists; no local `epics/{slug}/epic.md`.

Input form: `/epic #N` or `/epic <https://github.com/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/N>`.

### Step-by-step

1. **Parse the issue number** from the input (`#N` → `N`; URL → extract the
   trailing integer).

2. **Fetch and verify the issue type.**

   ```bash
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/{N} \
     --jq '{number, html_url, node_id, title, body, type: .type.name, state}'
   ```

   Inspect `type`. If `type != "Epic"`, abort with a clear error:
   "Issue #{N} is of type '{type}', not Epic. Use /epic only for Epic issues."

   Note: `gh issue view --json` does NOT include the `type` field. Always use
   `gh api /repos/.../issues/{N}` and read `.type.name` from the response.

3. **Extract fields.** From the JSON, capture: `title`, `body`, `html_url`,
   `node_id`, `number`.

4. **Derive slug from title** using the 6-step Slug Derivation algorithm.

5. **Check for local existence.** If `epics/{slug}/epic.md` already exists,
   switch to the Continue path.

6. **Scaffold the folder and file.**

   ```bash
   mkdir -p epics/{slug}
   ```

   Write `epics/{slug}/epic.md`. The GH issue body may be unstructured; record
   it as a comment block at the top of the body so the PO can curate it into
   the four skeleton sections:

   ```markdown
   ---
   name: <title from GH>
   type: epic
   status: draft
   owner: (review and fill in)
   github_epic_issue: <html_url>
   ---

   <!-- Imported from GH issue body — curate into sections below:
   {body}
   -->

   ## Goals

   (Fill in from the GH body above.)

   ## Planned features / scope

   (Fill in from the GH body above.)

   ## Non-scope

   (Explicitly list what is NOT part of this Epic.)

   ## Notes

   (Working notes, open questions, links to prior art.)
   ```

7. **Back-write local path to GH issue body.**

   ```bash
   gh issue edit {number} --repo <GITHUB_OWNER>/<SUBSTRATE_REPO> \
     --body "{original_body}\n\nLocal: epics/{slug}/epic.md"
   ```

8. **If `--design` flag is present,** perform the steps in the `--design` flag
   section.

9. **Run the Orphan-Migration Prompt.** The `node_id` captured in step 3 is
   used for sub-issue linkage.

## Path: Continue

**Precondition:** both a GH Epic issue and a local `epics/{slug}/epic.md` exist.

Input form: `/epic <slug>` (existing folder), `/epic #N`, or `/epic <URL>`.

### Step-by-step

1. **Read `epic.md`.** Parse frontmatter and body.

2. **Section survey.** For each of the four body sections (`## Goals`,
   `## Planned features / scope`, `## Non-scope`, `## Notes`), determine state:
   a section is "populated" if its heading exists AND at least one non-whitespace
   line follows it before the next `##` heading. Report to the user:

   ```
   Epic: <name>
   GH issue: <github_epic_issue>
   Sections:
     Goals:                  populated / empty
     Planned features/scope: populated / empty
     Non-scope:              populated / empty
     Notes:                  populated / empty
   ```

3. **Prompt user.** "Which section would you like to extend? (Or enter 'none'
   to skip to orphan migration.)" Offer a numbered menu of sections.

4. **Extend the selected section.** Ask the user for new content. Append or
   refine — but **never silently truncate existing content.**

   > "Continue NEVER replaces an existing populated section. It appends, refines
   > via user-confirmed edit, or extends sub-bullets."

5. **`--design` flag.** If present, perform the design flag steps (idempotent).

6. **Orphan-Migration Prompt.** Run the prompt (see below). The skill needs the
   Epic's `node_id` for sub-issue linkage; obtain it by fetching:

   ```bash
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/{N}
   ```

   where `N` is parsed from the `github_epic_issue` URL in frontmatter.

7. **GH issue body.** Continue leaves the GH issue body alone unless the user
   explicitly asks for a refresh. As a final step, offer: "Would you like to
   refresh the GH issue body to reflect current epic.md content? (y/N)"

## Path: Back-fill-GH

**Precondition:** local `epics/{slug}/epic.md` exists; `github_epic_issue` field
is absent or empty.

**Exclusion: `epics/unassigned/` is never back-filled.** If the target directory
is `epics/unassigned/`, abort immediately with:

> "epics/unassigned/ is a holding area for orphan Solutions, not a real Epic.
> It never gets a GH Epic issue. Use /epic <name> to create a new Epic and
> migrate the orphans there."

### Step-by-step

1. **Detect local-only state.** The epic dir exists; `epic.md` has no
   `github_epic_issue` field (or its value is blank).

2. **`unassigned` guard.** If the epic folder name is `unassigned`, abort as
   described above.

3. **Read local content.** Parse `name` from frontmatter. Read the `## Goals`
   and `## Planned features / scope` sections for the GH body seed.

4. **Seed the GH issue content.**

   ```
   TITLE = humanized name (title-case the slug words if name is missing)
   BODY  = "Goals:\n{goals_content}\n\nPlanned features:\n{planned_content}\n\nLocal: epics/{slug}/epic.md"
   ```

5. **Create the GH Epic issue** using the canonical shape:

   ```bash
   gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues --method POST \
     --field "title=$TITLE" \
     --field "body=$BODY" \
     --field "type=Epic"
   ```

   Do NOT use `gh issue create --type` — that flag does not exist.

6. **Parse response.** Capture `number`, `html_url`, `node_id`.

7. **Write `github_epic_issue` into frontmatter.** Insert (or replace) the field
   immediately below the `owner:` line:

   ```yaml
   github_epic_issue: <html_url>
   ```

   Idempotent: if the field is already present with a value, do not insert a
   duplicate — update in place.

8. **Verify the write.** Re-read `epic.md` and confirm `github_epic_issue` is
   present and matches `html_url`.

> No separate back-write step is needed here. The GH body seed in step 4
> already includes the `Local: epics/{slug}/epic.md` link, so the bidirectional
> reference is established at issue creation time — unlike the Create and
> Scaffold-from-GH paths which use a two-step create-then-edit pattern.

## Optional `--design` flag

The `--design` flag ensures `epics/{slug}/design/` exists with a skeleton
`design.md` and an empty `contracts/` subdirectory. This applies to all four
paths — Create, Scaffold-from-GH, Continue, and Back-fill-GH.

**This is for cross-solution, epic-level architecture** (shared contracts
spanning multiple Solutions under the Epic), not for a single Solution's
design. Individual Solution designs live at
`epics/{slug}/solutions/{name}/design/`.

### Steps

1. ```bash
   mkdir -p epics/{slug}/design/contracts/
   ```

2. **Idempotency check.** If `epics/{slug}/design/design.md` already exists,
   **leave it alone.** Do not overwrite it. Print:
   "design/design.md already exists — skipping scaffold."

3. If `design.md` does NOT exist, write the skeleton:

   ```markdown
   ---
   epic: {slug}
   type: epic-design
   status: draft
   ---

   ## Cross-solution architecture

   (Describe shared contracts and high-level design spanning multiple
   Solutions under this Epic.)

   ## Shared contracts

   See `contracts/` for YAML contract files. Solutions reference them via
   `../../design/contracts/{file}.yaml`.

   ## Notes

   (Open questions, alternatives considered.)
   ```

The `--design` flag does NOT overwrite an existing `design/design.md`. Running
`/epic --design` on an Epic that already has a design folder is always safe.

## Orphan-Migration Prompt

After any path completes its primary steps, the skill offers to migrate orphan
Solutions from `epics/unassigned/solutions/` under the new (or continued) Epic.

### When to skip

If `epics/unassigned/solutions/` does not exist or is empty (contains only
`.gitkeep`), skip the prompt silently. Do not mention it to the user.

### Step-by-step

1. **List orphans.**

   ```bash
   ls epics/unassigned/solutions/
   ```

   Filter out `.gitkeep`. If none remain, skip silently.

2. **Present list.** Show a numbered menu:

   ```
   Orphan Solutions available to migrate under epics/{slug}/:
     1. BlockChainRemoval
     2. another-solution
   Enter numbers to migrate (comma-separated), or press Enter to skip:
   ```

3. **For each selected orphan:**

   a. **Ensure target directory exists.**

      ```bash
      mkdir -p epics/{slug}/solutions/
      ```

   b. **Move with git.**

      ```bash
      git mv epics/unassigned/solutions/{name} epics/{slug}/solutions/{name}
      ```

   c. **Update `epic:` field in frontmatter.** After the move, update the
      moved solution's frontmatter to reference the new Epic:

      - `epics/{slug}/solutions/{name}/prd/prd.md` — set `epic: {slug}`
        (insert after `solution:` if absent; replace existing value if present).
      - `epics/{slug}/solutions/{name}/design/design.md` — set `epic: {slug}`
        (same insertion rule; only if the file exists).

      Both files must be kept in sync (per pinned Decision #3).

   d. **Link the Solution as a sub-issue of the Epic.**

      Read `github_solution_issue` from the moved solution's `prd/prd.md`
      frontmatter. Parse the issue number from the URL. Fetch the Solution's
      `node_id`:

      ```bash
      SOLUTION_NODE_ID=$(gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$SOLUTION_NUM \
        --jq '.node_id')
      ```

      Then link it as a sub-issue under the Epic:

      ```bash
      gh api /repos/<GITHUB_OWNER>/<SUBSTRATE_REPO>/issues/$EPIC_NUM/sub_issues \
        --method POST \
        --field "sub_issue_id=$SOLUTION_NODE_ID"
      ```

      Where:
      - `$EPIC_NUM` is the Epic's issue number (captured during the current
        skill run, or parsed from `github_epic_issue` in `epic.md` for the
        Continue path).
      - `$SOLUTION_NODE_ID` is the child's `node_id`, NOT its issue number.

      If `github_solution_issue` is absent from the moved solution's frontmatter,
      skip the sub-issue linkage for that solution and warn:
      "No github_solution_issue found in {name}/prd/prd.md — skipping sub-issue
      linkage. Run /prd back-fill-GH on that solution to add GH linkage."

4. **Validate.** After all moves, run:

   ```bash
   python3 scripts/validate.py
   ```

   Report any new errors. If validation fails, show the errors and prompt:
   "Validation errors detected. Review and fix before committing."

5. **Commit prompt.** Suggest staging the changes:

   ```bash
   git add epics/
   git commit -m "chore: migrate {name(s)} from unassigned to epics/{slug}"
   ```
