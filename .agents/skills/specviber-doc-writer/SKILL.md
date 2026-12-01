---
name: specviber-doc-writer
description: >-
  Document authoring and restructuring skill for SpeVi-managed projects.
  Provides standard templates per doc_type (guide, spec, API doc, analysis,
  fix summary, architecture, plan, test document), metadata block conventions,
  language rules (the local default and text-specific exceptions), and quality
  checklists. Use when creating new documents, rewriting existing ones, or
  standardizing document format. For action_spec / actionspec / vibespec
  authoring, use the dedicated specviber-action-spec skill instead.
---

# ✏️ Skill: Document Authoring & Restructuring (Doc Writer)

## Overview

This skill is used by sub-agents that **write, restructure or improve documents** in a SpeVi-managed project. It provides standard templates per doc_type, quality requirements and conventions so that all documentation follows the same pattern. Executable `action_spec`/actionspec/vibespec documents have a skill of their own — [`specviber-action-spec`](../specviber-action-spec/SKILL.md).

Follow [Document routing](../../../.specviber/shared-instructions.md#document-routing) before choosing a template; the template does not authorize writes or change the persistence path.

**Complements:**
- [`specviber-doc-manager`](../specviber-doc-manager/SKILL.md) — API tooling (how to update the registry)
- [`specviber-doc-audit`](../specviber-doc-audit/SKILL.md) — assessment (how to judge quality)
- This skill — authoring (how to produce good documentation)

> **Terminology:** See [the `specviber-terminology` skill](../specviber-terminology/SKILL.md) for shared terms.

### When this skill is used

| Situation | Example |
|---|---|
| Writing a new document | "Create a guide for the auth flow" |
| Writing an executable action_spec | → use [`specviber-action-spec`](../specviber-action-spec/SKILL.md) instead |
| Rewriting an existing doc (rewrite task) | "Doc #D42 has quality D, rewrite it" |
| Updating an outdated doc (update task) | "Update the API doc with the new endpoints" |
| Converting format | "Turn the fix summary into a guide" |
| Standardizing a readable header | "Make the document header consistent with its metadata" |

---

## 📐 Readable document header

The templates below use a readable header after the H1. This is ordinary prose for
the reader, distinct from the system-owned `<!-- spevi:meta -->` restore mirror.
Keep displayed type/status consistent with the actual metadata; the header is never
metadata input. Follow shared document routing for metadata changes and block-free
system/instruction files. Never add or edit their restore block by hand.

For documents authored with these templates, use:

```markdown
# Document title

> **Type:** guide  
> **Status:** active  
> **Version:** 1.0  
> **Date:** 2026-02-08  
> **Area:** auth  
> **Language:** [actual language, optional]  

---
```

### Fields

| Field | Values | Rule |
|---|---|---|
| **Type** | `action_spec`, `spec`, `guide`, `description`, `report`, `decision`, `plan`, `policy`, `contract`, `log` | Matches `doc_type` in `docs_lookup_values`. Fetch the workspace's full list with `specviber_lookups`. |
| **Status** | `draft`, `active`, `completed`, `outdated`, `archived`, `not_assessed` | Matches `doc_status` in `docs_lookup_values` |
| **Version** | `1.0`, `1.1`, `2.0` and so on | Bump it on updates |
| **Date** | `YYYY-MM-DD` | Last update |
| **Area** | the workspace's own areas | Matches `app_area`. Several: `auth, billing` |
| **Language** | the document's actual language code | Optional; fill only after applying the local language rules |

### Language conventions

Follow [Output language](../../../.specviber/shared-instructions.md#output-language).
Template headings and examples do not choose an output language. Translate new prose
according to the project's rules, preserve the applicable language during limited
edits, and use an optional Language field only to record the actual result.

---

## 📋 Templates per doc_type

> **Valid doc_type:** `action_spec`, `spec`, `guide`, `description`, `report`, `decision`, `plan`, `policy`, `contract`, `log`, plus workspace-specific additions such as `test_doc`.
> `docs_lookup_values` is the single source of truth — fetch the workspace's current values with `specviber_lookups`.
>
> Some of the templates below use older names. Mapping to valid DB types:
>
> | Template below | → Register as doc_type | Comment |
> |---|---|---|
> | `action_spec` | `action_spec` | Executable working document that shows up in kanban |
> | `guide` | `guide` | — |
> | `api_doc` | `description` | API documentation is a solution description |
> | `spec` | `spec` | — |
> | `analysis` | `report` | Analyses/investigations = reports |
> | `fix_summary` | `report` | Bug-fix documentation = report |
> | `architecture` | `description` | Architecture description |
> | `todo / plan` | `plan` | — |
> | Test document | A suitable active type from workspace lookups | Check its lifecycle and intended status; do not assume `test_doc` exists |

### action_spec (actionspec / vibespec)

> **⚠️ Moved to its own skill.** action_spec is SpeVi's most central authoring artifact and has an authoring contract of its own that keeps growing (dual readership, elastic density, a named reading context, the physical checkbox format, the child/umbrella `>>` pattern). The whole template, the rules and the Quality A requirements live in **[`specviber-action-spec`](../specviber-action-spec/SKILL.md)**.
>
> **Use that skill** the moment you create, size or restructure an actionspec/vibespec. The mapping row above (`action_spec` → `doc_type: action_spec`, an executable kanban object using its configured type default when `doc_status` is omitted; send an explicit valid status when required) still applies to registration.

---

### guide

**Purpose:** Step-by-step instructions a new developer can follow.

```markdown
# [Feature/System] — Guide

> **Type:** guide  
> **Status:** active  
> **Version:** 1.0  
> **Date:** YYYY-MM-DD  
> **Area:** [area]  
> **Language:** [actual language, optional]  

---

## Overview

[1–3 sentences: what the guide covers, who it is for, prerequisites]

## Prerequisites

- [What has to be installed/configured]
- [Which files/services must be running]

## Step by step

### 1. [First step]

[Instruction]

```[language]
// Code example
```

### 2. [Second step]

[Instruction]

## Verification

[How to test that it works — curl commands, expected output]

## Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| [Symptom] | [Why] | [Fix] |

## Related documents

- [Link to the API doc](../path)
- [Link to the spec](../path)

---
*Version: 1.0 | Date: YYYY-MM-DD*
```

**Quality A requirements:** ✅ Every step tested ✅ Code examples work ✅ A verification section is present ✅ A troubleshooting table with at least 2 rows

---

### api_doc

**Purpose:** Document API endpoints with parameters, request/response format, error handling.

```markdown
# [System] API documentation

> **Type:** description  
> **Status:** active  
> **Version:** 1.0  
> **Date:** YYYY-MM-DD  
> **Area:** [area]  
> **Language:** [actual language, optional]  

---

## Overview

[Brief description of what this API provides]

## Authentication

[How to authenticate — session, token, etc.]

## Endpoints

### `POST /api/endpoint.php`

**Description:** [What it does]

**Request:**
```json
{
  "field": "type — description (required/optional)"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": { }
}
```

**Errors:**

| Code | Message | Cause |
|---|---|---|
| 400 | Invalid JSON | Malformed request body |
| 401 | Not authenticated | Missing/expired session |
| 500 | Internal error | Database/server issue |

**Example:**
```powershell
$body = '{"field": "value"}'
Invoke-WebRequest -Uri "http://localhost/<project>/api/endpoint.php" ...
```

### `GET /api/other.php`

[Same pattern...]

## Data Models

### [ModelName]

| Field | Type | Description |
|---|---|---|
| id | int | Primary key |
| name | string | Display name |

---
*Version: 1.0 | Date: YYYY-MM-DD*
```

**Quality A requirements:** ✅ Every endpoint documented ✅ Request + response examples ✅ An error table with every error code ✅ A working PowerShell test example

---

### spec

**Purpose:** Requirements specification for a feature — what is to be built, why, and how.

```markdown
# [Feature] — Specification

> **Type:** spec  
> **Status:** draft → active → completed  
> **Version:** 1.0  
> **Date:** YYYY-MM-DD  
> **Area:** [area]  
> **Language:** [actual language, optional]  

---

## 0. Executive Summary

[2–3 sentences: what the feature is, why it is needed, the overall solution]

## 1. Background & Problem

[Context: why is this needed? What does not work today?]

## 2. Requirements

### Functional Requirements
- **FR-1:** [Requirement] — [priority: must/should/could]
- **FR-2:** [Requirement]

### Non-Functional Requirements
- **NFR-1:** [Performance, security, etc.]

## 3. Design

### 3.1 Architecture

[How it fits into the existing system — a flow diagram if possible]

### 3.2 Data Model

[Database changes, new tables, fields]

### 3.3 API

[New/changed endpoints]

## 4. Implementation Plan

| Phase | Description | Status |
|---|---|---|
| Phase 1 | [Foundations] | Todo |
| Phase 2 | [Extensions] | Todo |

## 5. Testing

[Test plan — what is to be tested, how, acceptance criteria]

## 6. Risks & Decisions

| Decision | Options | Chosen | Rationale |
|---|---|---|---|
| [Decision] | A, B | A | [Why] |

## Changelog

| Version | Date | Change |
|---|---|---|
| 1.0 | YYYY-MM-DD | Initial spec |

---
*Version: 1.0 | Date: YYYY-MM-DD*
```

**Quality A requirements:** ✅ Every requirement has an ID + priority ✅ An implementation plan with status ✅ A test plan is present ✅ Decisions documented with their options

---

### analysis

**Purpose:** Investigation/decision brief — what we know, what the options are, what we recommend.

```markdown
# [Topic] — Analysis

> **Type:** report  
> **Status:** completed  
> **Version:** 1.0  
> **Date:** YYYY-MM-DD  
> **Area:** [area]  
> **Language:** [actual language, optional]  

---

## Summary

[3–5 sentences: the question, the most important findings, the recommendation]

## 1. Background & Question

[Why is this analysis being done? What has to be answered?]

## 2. Current state

[What does it look like today? Facts, data, the current implementation]

## 3. Options

### Option A: [Name]
- **Pros:** [...]
- **Cons:** [...]
- **Cost:** [time, money, complexity]

### Option B: [Name]
- **Pros:** [...]
- **Cons:** [...]
- **Cost:** [...]

## 4. Recommendation

[Chosen option + rationale]

## 5. Consequences

[What does the recommendation mean? What has to be done?]

## 6. Open questions

- [ ] [Question that remains]

---
*Version: 1.0 | Date: YYYY-MM-DD*
```

**Quality A requirements:** ✅ A clear question ✅ At least 2 options compared ✅ A recommendation with rationale ✅ A consequence analysis

---

### fix_summary

**Purpose:** Document a bug fix — what the fault was, why, how it was fixed.

```markdown
# [Short description] — Fix Summary

> **Type:** report  
> **Status:** completed  
> **Version:** 1.0  
> **Date:** YYYY-MM-DD  
> **Area:** [area]  
> **Language:** [actual language, optional]  

---

## Issue

[1–2 sentences: what were the symptoms?]

## Root Cause

[Why did it happen? Technical explanation]

## Fix

### Files Modified
- `path/file.php` — [what changed]
- `path/file.js` — [what changed]

### Key Changes
```[language]
// The most important code change
```

## Verification

[How was the fix verified? Test command + expected output]

## Prevention

[What keeps this from happening again? New validation, a test, etc.]

---
*Version: 1.0 | Date: YYYY-MM-DD*
```

**Quality A requirements:** ✅ Root cause identified ✅ Every changed file listed ✅ Verification method described ✅ A prevention section is present

**Lifecycle:** Fix summaries are *completed* from day one. They are rarely updated. If the code is refactored they can be archived.

---

### architecture

**Purpose:** System description — how components fit together, data flows, design choices.

```markdown
# [System/Component] — Architecture

> **Type:** description  
> **Status:** active  
> **Version:** 1.0  
> **Date:** YYYY-MM-DD  
> **Area:** [area]  
> **Language:** [actual language, optional]  

---

## Overview

[What the system/component does, why it exists]

## Components

### [Component 1]
- **File(s):** `path/file.php`
- **Responsibility:** [what it does]
- **Dependencies:** [what it uses]

### [Component 2]
[...]

## Data Flow

```
[User] → [Frontend] → [API endpoint] → [Service class] → [Database]
                                      ↓
                              [External API]
```

## Key Design Decisions

| Decision | Rationale |
|---|---|
| [Choice] | [Why] |

## Configuration

| Key | Default | Description |
|---|---|---|
| [CONFIG_KEY] | [value] | [what it controls] |

---
*Version: 1.0 | Date: YYYY-MM-DD*
```

---

### todo / plan

```markdown
# [Project/Feature] — Plan

> **Type:** plan  
> **Status:** draft  
> **Version:** 1.0  
> **Date:** YYYY-MM-DD  
> **Area:** [area]  
> **Language:** [actual language, optional]  

---

## Goal

[What is to be achieved?]

## Tasks

### Phase 1: [Name]
- [ ] Task 1
- [ ] Task 2
- [x] Task 3 (done YYYY-MM-DD)

### Phase 2: [Name]
- [ ] Task 4

## Timeline

| Phase | Estimated start | Estimated finish | Status |
|---|---|---|---|
| Phase 1 | YYYY-MM-DD | YYYY-MM-DD | In progress |

## Dependencies

- [What has to be finished first]

---
*Version: 1.0 | Date: YYYY-MM-DD*
```

**Lifecycle:** Plans should be updated continuously. When every task is done: `status: completed`.

### Test document

Before registration, fetch `specviber_lookups { category: "doc_type" }` for the
workspace. Choose an active type suited to this test document and use a status valid
for its configured lifecycle and the actual state of the work. A reusable test plan
and a completed test report may have different types. The example below is a draft
report; it does not introduce or require a `test_doc` category.

```markdown
# Test: [Feature/Component]

> **Type:** report  
> **Status:** draft  
> **Version:** 1.0  
> **Date:** YYYY-MM-DD  
> **Area:** [area]  
> **Language:** [actual language, optional]  

---

## Component under test
[Short description of what is being tested and which spec/implementation it concerns]

## Prerequisites
- [Environment requirements, data needed, services that must be running]

## Test cases

### Functional tests
- [ ] [Test case 1: describe input → expected result]
- [ ] [Test case 2: ...]
- [ ] [Test case 3: ...]

### Edge cases
- [ ] [Edge case 1: ...]

### Negative tests
- [ ] [Error handling 1: describe invalid input → expected error message]

## Results
| Test case | Status | Comment |
|----------|--------|-----------|
| — | — | — |

## Conclusion
[Summary: pass/fail, remaining problems]

---
*Version: 1.0 | Date: YYYY-MM-DD*
```

**Registration:** use the active type and valid status selected above.  
**File name:** `docs/tests/TEST_[FEATURE].md`  
**Lifecycle:** The test doc is related to the spec via `depends_on`. Its checklist items are checked off during verification.

---

## 📏 Quality checklist (universal)

Before you mark a document as finished, check:

| # | Check | Mandatory |
|---|---|---|
| 1 | The readable header carries the template fields and agrees with official metadata | ✅ |
| 2 | The title is descriptive (not "README" or "Notes") | ✅ |
| 3 | The first section summarizes the whole document | ✅ |
| 4 | Every `##` heading is informative | ✅ |
| 5 | File references (`path/file.ext`) exist in the codebase | ✅ |
| 6 | Code examples carry a language hint (```php, ```js) | ✅ |
| 7 | Tables have a header row | ✅ |
| 8 | No broken Markdown links | ✅ |
| 9 | The version in the footer matches the readable header | ⚠️ |
| 10 | Related documents linked | ⚠️ |
| 11 | A troubleshooting section (for guides) | ⚠️ |
| 12 | A changelog (for living documents) | ⚠️ |

✅ = required for quality B+  
⚠️ = required for quality A

---

## 🤖 Sub-agent prompt template: Rewrite

```
You are to REWRITE a document.

## Source document
- File: `[REPO]/[PATH]` (Doc ID: X — the absolute path comes from `specviber_doc_inspect` → `full_path`)
- Current quality: [D/C]
- Target quality: [B/A]
- Doc type: [TYPE]

## Instructions

1. Read the source document with `read_file`
2. Identify every file reference — verify with `grep_search` that they exist
3. Rewrite the document per the template for [TYPE] (see `specviber-doc-writer` → Templates per doc_type)
4. Bring the document up to the target quality, using the rubric in specviber-doc-audit
5. Run the quality checklist — check off every mandatory point
6. Create the new document with `create_file` (overwrite the original file)
7. Make NO API calls

## Return:
Choose actual field values from the workspace lookups and verified result; replace placeholders before execution.
{
  "file_path": "the full path to the file",
  "old_quality": "D",
  "new_quality": "B",
  "changes_made": ["Corrected the readable header", "Restructured to the guide template", "..."],
  "checklist_passed": ["1", "2", "3", "4", "5", "6", "7", "8"],
  "checklist_failed": ["10 — no related docs (none known)"],
  "batch_ops": [
    {"op": "update", "id": X, "fields": {"quality": "B", "doc_status": "<valid status for the actual type and verified outcome>", "summary": "...", "needed_action": "none"}},
    {"op": "log", "doc_id": X, "action": "updated", "comment": "Rewritten: quality D→B, structured per the guide template"}
  ]
}
```

---

*Related skills:*
- *`specviber-doc-manager` — API tooling, endpoints, batch ops*
- *`specviber-doc-audit` — assessment rubrics, audit workflows*
- *`specviber-doc-relations` — doc chains, consolidation*
- *`specviber-doc-extract` — knowledge extraction from chat logs*
