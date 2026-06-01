---
solution: <SOLUTION_KEBAB_NAME>
ticket: <TICKET_KEY_OR_REMOVE_THIS_LINE>
phase: prd
created: <YYYY-MM-DD>
last_updated: <YYYY-MM-DD>
use_cases:
  - { id: UC1, name: <USE_CASE_1_KEBAB_NAME> }
  # Add more entries as use cases are declared. Keep ids sequential
  # (UC2, UC3, …) and names matching the ### UC_n headings in the body below.
---

# PRD — <FEATURE NAME IN PLAIN ENGLISH>

## Context

<One paragraph. Why this work matters in business terms. Written so a
non-developer reader understands the user value being delivered.>

## Use cases

### UC1 — <USE_CASE_1_KEBAB_NAME>

**Given** <starting situation, in plain language>
**When** <what the user or calling system does>
**Then** <what the user or calling system observes>

Acceptance:
- <testable check 1>
- <testable check 2>

<!-- Add more use cases as the PO declares them. Each use case is one
     user-observable outcome. Keep the Given/When/Then shape so the
     dev team can derive tests from it. -->

## Out of scope

- <Things explicitly NOT part of this feature, that a reader might
  reasonably assume are. Keeps expectations clean.>

## Acceptance Criteria

- <Whole-feature acceptance checks that span multiple use cases, if any.>
- <Otherwise leave this section empty or remove it.>
