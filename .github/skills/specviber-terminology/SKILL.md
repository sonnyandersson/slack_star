---
name: specviber-terminology
description: >-
  Shared terminology reference for the SpecViber document management system.
  Defines naming conventions, process terms (tasks vs checklist items vs task
  checkboxes), three comment types (task comment, doc log entry, inline
  @comment), document status lifecycle, lifecycle classes, and relation types.
  Reference this skill when SpecViber-specific terms are ambiguous.
user-invocable: false
---

# 📖 SpecViber Terminology — Shared Process Terms

## Overview

This document defines the **shared terms** for the SpecViber process. All SKILL files reference this document instead of defining their own terms. The purpose is to eliminate ambiguity in AI-agent communication.

> **Background:** During the project's early months, confusion arose around terms like "task" (task vs checklist item vs todo), "comment" (task comment vs checklist comment vs inline @comment), and "document" (registered .md file vs unregistered file vs task description). This terminology resolves that.

> **Naming note:** **SpecViber** is the canonical product name and should be used in all docs and AI communication. **SpeVi** is a legacy short form that is being phased out; treat it only as a special-case alias when existing material already uses it.

---

## 🏷️ Naming Conventions

### The System

| Term | Definition | ❌ Do NOT use |
|---|---|---|
| **SpecViber** | The document management system. | "doc manager", "DMS" |
| **SpeVi** | Legacy short form for SpecViber, being phased out. Use SpecViber instead. | — |
| **SpecViber registry** | The `docs_registry` database table + related tables | "doc database", "metadata store" |
| **SpecViber UI** | The web interface `specviber.html` | "admin panel" (that is a different thing) |
| **SKILL file** | A package's `SKILL.md` entrypoint, distributed with its references and supporting files | "instruction file", "prompt file" |
| **Workspace** | A SpecViber project with its own docs, tasks, and lookups (`docs_workspaces`) | "repo" (a workspace can have several repos) |

### Process Terms

| Term | Definition | Context |
|---|---|---|
| **Task** | A row in the `docs_tasks` table. Has status, priority, comments, linked docs. | "Create a task in SpecViber" |
| **Checklist item** | A `- [ ]`/`- [x]` checklist line *in a .md file on disk*. Tracked in `docs_md_items`. | "Check off the checklist item in the spec" |
| **Task checkbox** | A `- [ ]`/`- [x]` checklist line *in a task's description field* (in the database). | "Check off the task checkbox in the task" |
| **Action spec** | A document with `doc_type: action_spec` that is also a kanban work item. Its `doc_status` and checklist items carry the work, so no mirror task is needed. | "Do the action spec" |
| **Zone** (1/2/3) | Work-complexity level. Defined in the built instruction body (`AGENTS.md`); the full dimension table lives in `specviber-doc-manager` → `workflow-recipes.md`. | "This is Zone 2 work" |

### Document Terms

| Term | Definition | Context |
|---|---|---|
| **Registered document** | A .md file present in `docs_registry` with an ID, metadata, relations | "The document has ID 42 in SpecViber" |
| **Unregistered document** | A .md file on disk that is NOT in the SpecViber registry | "Register this file in SpecViber" |
| **Living document** | A document whose doc type uses `living` as its lifecycle class (e.g. guide/instructions, plan/roadmap) — updated continuously while `doc_status: active` | "AUTH_GUIDE.md is a living document" |
| **Report** | A document whose doc type uses the `one-time` lifecycle class (report, log) — written once and not actively maintained | "This report does not need maintenance" |
| **Summary** | A short summary (1–3 sentences) in `docs_registry.summary` | "Update the summary in SpecViber" |

---

## 💬 Three Comment Types

SpecViber has **three separate comment systems**. They are stored in different places and serve different purposes.

### 1. Task Comment

| Property | Value |
|---|---|
| **Storage** | The `docs_task_comments` table |
| **API** | `POST batch.php {"op": "task_comment", "task_id": X, "comment": "..."}` |
| **Purpose** | Status updates, handoff notes, blocking messages |
| **Attached to** | A specific task |
| **Lifespan** | Permanent — part of the task's history |

```json
{"op": "task_comment", "task_id": 42, "comment": "Implemented endpoint + test. Remaining: UI integration."}
```

### 2. Doc Log Entry (history)

| Property | Value |
|---|---|
| **Storage** | The `docs_version_log` table |
| **API** | `POST batch.php {"op": "log", "doc_id": X, "action": "...", "comment": "..."}` |
| **Purpose** | Revision history — who changed what and why |
| **Attached to** | A specific document |
| **Lifespan** | Permanent — part of the document's revision chain |

```json
{"op": "log", "doc_id": 42, "action": "reviewed", "comment": "Reviewed: quality C→B, updated summary"}
```

**Valid actions:** use `note` for ordinary notes. `created`, `updated`, `reviewed`, `status_changed`, `merged`, `split`, `archived` and `deleted` are also accepted. The remaining values in the database enum are written by the system.

### 3. Inline @comment (in .md files)

| Property | Value |
|---|---|
| **Storage** | Directly in the .md file as an HTML comment |
| **API** | `specviber_comment { item_id: X, comment: "...", author: "copilot" }` |
| **Purpose** | A conversation *about a specific checklist item* in a .md file |
| **Attached to** | A `- [ ]`/`- [x]` line in a .md file |
| **Lifespan** | Kept in the file when resolved; deletion is a separate operation |

```markdown
- [ ] Implement PDF export
  <!-- @comment dev 2026-03-02: Hold off until the design sprint -->
  <!-- @comment copilot 2026-03-02: mPDF recommended, see ADR-005 -->
  <!-- @comment dev 2026-03-02 [done]: Verified that mPDF works -->
```

**Resolved state:** An `@comment` can be marked as resolved by adding `[done]` between the date and the colon. Toggle via `specviber_comment { action: "resolve", doc_id: X, line: Y }`. The GET response includes `resolved: true/false`.

### Summary — Which Comment Was It?

| Question | Use |
|---|---|
| "What happened with task #T42?" | Task comment |
| "Who changed doc #D42 last?" | Doc log entry |
| "What do we think about this checklist item?" | Inline @comment |
| "Log that I reviewed the file" | Doc log entry (action: reviewed) |
| "Note that I'm waiting for a reply" | Task comment (or @comment if it concerns a specific item) |

---

## 📊 Document Status — Lifecycle

```
                    ┌─────────┐
                    │  draft  │
                    └────┬────┘
                         │ (finalized)
                    ┌────▼────┐
            ┌───────┤  active ├───────┐
            │       └────┬────┘       │
            │            │            │
        (outdated)   (done, no     (no longer
                      maintenance)   relevant)
     ┌──────▼──────┐ ┌──▼───────┐ ┌──▼──────┐
     │  outdated   │ │completed │ │archived │
     └──────┬──────┘ └──────────┘ └─────────┘
            │
     (updated → back)
            │
     ┌──────▼──────┐
     │   active    │ (new version)
     └─────────────┘
```

| Status | Meaning | Typical doc_type |
|---|---|---|
| `draft` | In progress, not finished | spec, plan |
| `active` | Current and maintained | guide, spec, architecture |
| `completed` | Done, no active maintenance | report, log |
| `outdated` | Out of date — code/system has changed | older specs, guides |
| `archived` | Of historical interest, not current | superseded docs, old plans |
| `not_assessed` | Never reviewed by SpecViber | newly registered, imported |

### Lifecycle Classes

The `lifecycle_class` is derived from `doc_type` and governs which statuses are valid and how the document is expected to evolve. The status diagram above describes the document-status flow; the **task** class is a distinct case whose status flow is the task/action-spec workflow (backlog → todo → in_progress → waiting/done), not the doc-status flow.

| Class | doc_types | Typical lifecycle |
|---|---|---|
| **Living** | spec, guide, description, plan, policy | draft → active → (outdated → active) → archived |
| **One-time** | report, log | draft → completed → archived |
| **Contractual** | contract | draft → active → archived |
| **Decision** | decision | draft → active (accepted); use its valid lifecycle status when superseded |
| **Task** | action_spec | backlog → todo → in_progress → waiting/done (action-spec workflow; the spec IS the work unit) |

> The class labels above are the `lifecycle_class` enum values stored in the data model. In prose, the maintained case is a **living document**; the write-once case is described directly by its doc types (**report**, **log**) rather than as a standalone term. The **task** class is set automatically for `action_spec` documents — an action spec is both a document and a work unit, so its lifecycle is the work workflow rather than the doc-status flow.

---

## 🔗 Relation Types

| Type | Direction | Meaning | Example |
|---|---|---|---|
| `supersedes` | New → Old | "This doc replaces the other one" | AUTH_GUIDE_v2 supersedes AUTH_GUIDE_v1 |
| `depends_on` | Dependent → Dependency | "This doc needs the other one" | IMPLEMENTATION_SPEC depends_on REQUIREMENTS_SPEC |
| `overlaps` | Symmetric | "These docs partly cover the same topic" | AUTH_GUIDE overlaps SESSION_GUIDE |
| `part_of` | Part → Whole | "This doc is part of the other one" | CHAPTER_3 part_of FULL_GUIDE |
| `references` | Referrer → Referenced | "This doc mentions the other one" | FIX_SUMMARY references AUTH_GUIDE |
| `conflicts` | Symmetric | "These docs contradict each other" | SPEC_V1 conflicts SPEC_V2 |
| `result` | Work doc → Deliverable | "This work produced the other doc" | ACTION_SPEC result REPORT |

**Direction rule:** Source = the doc that *does* something. Target = the doc that *receives*.
- "A supersedes B" → source: A, target: B
- "A depends_on B" → source: A, target: B
- "A part_of B" → source: A, target: B

### Doc↔Task Linking

Documents are linked to tasks via `docs_task_docs` with a `doc_role`:

| Role | Meaning | Behavioral implication | Example |
|---|---|---|---|
| `source` | The document is input/basis for the task | Has source-doc impl steps → they ARE the plan, the task carries lifecycle phases | Spec to be implemented |
| `result` | The document was produced by the task | Created during the work, not pre-described | Report created during an investigation |
| `affected` | The document is affected/touched by the task | Mentioned in the task, detailed at implementation time | Guide that needs updating |

**Create the link via batch** with `task_update` (or `doc_ids` when creating a `task`); `relate` is doc↔doc only:
- `{ "op": "task_update", "id": 5, "add_doc": { "doc_id": 42, "role": "source" } }`

### Task Types (task_type)

Each task has a `task_type` that drives recipe selection (which work process to use).

| Value | Semantics | Recipe link |
|---|---|---|
| `investigate` | Read → analyze → report | ANALYZE_AND_REPORT |
| `implement` | Spec → code/document | CREATE_IMPL_SPEC, IMPLEMENT_FROM_SPEC |
| `review` | Read → assess → comment/update | REVIEW_AND_RESPOND, BULK_ASSESS_AREA, CREATE_TEST_DOC |
| `update` | Existing → improved | REVIEW_AND_RESPOND |
| `bugfix` | Problem → diagnosis → fix → verification | IMPLEMENT_FROM_SPEC |

**Secondary operations** are handled as tags (not task_type): `rewrite`, `merge`, `split`, `archive`, `delete`.

---

## 📋 Glossary (quick reference)

| Term | Definition |
|---|---|
| Task | A row in `docs_tasks` |
| Checklist item | A `- [ ]` line in a .md file, tracked in `docs_md_items` |
| Task checkbox | A `- [ ]` line in a task description (DB) |
| Document | A registered .md file in `docs_registry` |
| Action spec | A document that is also a kanban work item (`doc_type: action_spec`) |
| Relation | A link between documents in `docs_relations`; a document and a task are linked through `docs_task_docs` |
| Area | A functional area (auth, billing, etc.) |
| Area group | A grouping of areas (`area_group` lookup category) |
| Type / Doc type | A document category (spec, guide, etc.) |
| Status / Doc status | A lifecycle stage (draft, active, etc.) |
| Lifecycle class | The class derived from doc_type (living, one-time, contractual, decision, task) |
| Quality | An assessment grade A–D |
| Relevance | Importance to the project (critical–none) |
| Needed action | What needs to be done (none, update, rewrite, etc.) |
| Summary | A short summary of a document in the SpecViber registry |
| Workspace | A SpecViber project context with its own docs/tasks |
| SKILL file | Distributed process knowledge |
| ADR | Architecture Decision Record |
