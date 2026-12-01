---
name: specviber-doc-manager
description: >-
  Main skill for the SpeVi (SpecViber) document management system.
  API reference for all endpoints (dashboard, doc-context, task, batch),
  batch operations (update, bulk_assess, register, relate, task, trash),
  search/filter, multi-workspace support, task management with tags,
  checklist syncing, and workflow recipes for managing markdown
  documentation across multiple repositories and workspaces, including
  moving a document's original to Google Docs.
  This is the primary skill — all other SpeVi skills complement this one.
---

# 🧠 Skill: SpeVi Doc Manager

> **Terminology:** See the [`specviber-terminology` skill](../specviber-terminology/SKILL.md) for shared terms.

## ⚙️ Knowledge sources

This skill and its direct references are authoritative for SpeVi's enum values, parameters and API formats. Read SpeVi's tool or endpoint code only as a last resort, and report it: *"NOTE: I had to read [file] for [reason] — this ought to be in the skill file."*

This governs only how SpeVi's own tool/API contracts are derived. It never restricts reading the project code or the artifact that a document describes. When reviewing and authoring specs, the relevant actual code must be inspected per the evidence rule.

If runtime behavior contradicts the skill, distinguish the required workflow from the observed mechanism. Report the mismatch and verify the affected state before another mutation; do not claim a documented safeguard happened when the runtime did something else.

## Overview

SpeVi tracks every .md file in the project, across one or more workspaces in the same
database: a document registry with metadata (status, type, M:N areas and types, quality,
relevance, needed action), tasks linked to documents, relations between documents and
version history. Use SpeVi tools for metadata and local file tools (`read_file`,
`grep_search`, `replace_string_in_file`) for markdown content.

> **🆕 Onboarding a fresh workspace** (every doc `not_assessed`): use the spec-driven template shipped in the SaaS client ZIP as `docs/specs/templates/INITIAL_ONBOARDING_TEMPLATE.md`. Copy it into the workspace, register it as `action_spec` and run it through WORK_ON_SPEC. It orchestrates [INITIAL_CLASSIFY](references/workflow-recipes.md#process-initial_classify) and the [taxonomy rules](references/lookup-taxonomy.md). Do not improvise bulk classification manually.

## 🔑 Authentication and MCP availability

**MCP agents:** Auth is handled automatically by the MCP server: a Bearer token from `SPECVIBER_API_TOKEN`, otherwise `X-MCP` for a local connection. No manual login calls are needed. Only an explicitly authorized manual HTTP test needs the gated [authentication reference](references/auth-and-session.md).

**MCP stopped guard:** before any fallback, apply shared's [Tool failure and recovery](../../../.specviber/shared-instructions.md#tool-failure).
That rule owns the absence check, safe restart, verification and authorization boundary;
this skill does not provide another recovery procedure.

## Choose the reader for the work

| Need | MCP tool |
|---|---|
| Filtered document overview / IDs | `specviber_dashboard` (use `ids_only` for compact selections) |
| Choose candidate documents / grouped context | `specviber_search` with `view: "index"` for compact paginated metadata; omit `view` for full cards. See [search contract](references/search-and-filter.md#compact-document-index). |
| Document metadata presentation | `specviber_doc_meta` |
| Structured document work object, `needed_action`, items, children, relations and comments | `specviber_doc_inspect` |
| Task presentation, linked documents or tagged group | `specviber_task` |
| Structured task work context | `specviber_pickup`; set `set_in_progress: true` only at authorized task start |

A document number is resolved through inspect's exact `full_path`. Showing a list or
fetching context does not authorize starting the work. Built-in API errors, status
suggestions and newly generated rescan tasks use English; older rescan flags and tasks may
use Swedish wording. Identify them by their classification purpose and task scope, not by
language alone. Never clear an unrelated review finding.

## Operation-specific references

Use an explicit workspace selector for the operation; the token remains workspace-bound.
Read the matching contract before the operation — each is one link away:

| Operation | Read |
|---|---|
| Installation, MCP registration, readiness or instruction build profile | [Local setup](references/operations-reference.md#local-setup) |
| Browser access to local files or repository-root cache | [Browser boundary](references/operations-reference.md#browser-boundary) |
| Scan, discovery, system classification, template payload or recovery | [Scan and restore](references/operations-reference.md#scan-and-restore) |
| Metadata, areas/types, auto-rules or a misleading change counter | [Metadata authority](references/operations-reference.md#metadata-authority) and [document update](references/batch-ops-detail.md#document-update) |
| `specviber_review` — save, apply/apply_session, `set_action_state`, list/stats/queue | [Review layer contract](references/operations-reference.md#review-layer) |
| Systematic audit of a batch, area or repo | The [`specviber-doc-audit` skill](../specviber-doc-audit/SKILL.md) (method, sequence and boundary) |
| `specviber_verify` — review of a task or document by another AI client, in rounds | [Second review contract](references/operations-reference.md#second-review) |
| Every batch op's parameters and side effects | [Operation types](references/batch-ops-detail.md#operation-types) |
| Register: defaults, inline relations, `relation_check` | [Register parameters](references/batch-ops-detail.md#register--all-inline-parameters) and [relation check](references/batch-ops-detail.md#relation-check) |
| Composing or diagnosing `task`/`task_update` | [task_update](references/batch-ops-detail.md#task_update--full-reference) and [doc linking](references/batch-ops-detail.md#doc-linking-task--task_update--format) |
| Workspace verification guard setting and task API mode | [Workspace-settings contract](references/write-endpoints.md#workspace-settings) |
| `__REG_N__` back-references and multi-op examples | [Back-references](references/batch-ops-detail.md#back-references-__reg_n__) |
| Adding a checkbox or choosing its position | [Checklist placement](references/batch-ops-detail.md#checklist-placement) |
| File checkboxes, `@comments`, rescans, progress counters | [Checklists and sync](references/checklists-sync.md), [revision-bound comment/reply snapshots](references/checklists-sync.md#revision-bound-free-text-comments-and-replies) and [status and progress](references/checklists-sync.md#status-actors-and-progress) |
| A child checkbox changes or a child spec closes | [Parent completion](references/checklists-sync.md#parent-completion) |
| Create or adopt a child spec in an existing/new parent slot | [Child-spec modes](references/batch-ops-detail.md#child-spec-modes), including the split selector limitation |
| Document filters and sorting | [Search and filter](references/search-and-filter.md) |
| Grouping tasks with a shared tag | [Task tags](references/task-tags.md) |
| Field values, lookups API, area groups | [Metadata values](references/metadata-values.md) |
| Taxonomy changes and lifecycle configuration | [Lookup taxonomy](references/lookup-taxonomy.md) |
| Public IDs, clipboard or presentation | [Public identity](references/operations-reference.md#public-identity) |
| Workspace creation/language, onboarding or deletion | [Workspace administration](references/operations-reference.md#workspace-administration) |
| Personal stars or action-spec priority | [Stars and priority](references/operations-reference.md#personal-stars) |
| Read-only file or repository Git history/diff in the web UI | [Git read views](references/operations-reference.md#git-read-views) |
| Experimental local Run lab: read-only review from a task/action spec | [Run lab bridge](references/operations-reference.md#run-lab) |
| Move a document to Google Docs, or register a Drive-only original | The [MOVE_TO_GOOGLE_DOCS recipe](references/workflow-recipes.md#move-to-google-docs); `specviber_drive_move` parameters in the [Drive move contract](references/operations-reference.md#drive-move) |
| Delegating reading/analysis to a sub-agent | [Sub-agent pattern and prompt](references/sub-agent-prompts.md) |

Normal work uses MCP, which handles authentication and UTF-8 automatically. Only for an
explicitly authorized developer diagnostic or manual HTTP test in a capable runtime,
read the separately gated [development reference](references/dev-api-reference.md) or
[write endpoint reference](references/write-endpoints.md).
Do not read them as part of normal SaaS document work or use them to bypass a missing MCP.

## Review layer

`specviber_review` holds one current assessment snapshot per document, separate from the
official metadata. `save` replaces the whole assessment; `apply`/`apply_session` publish it
and validate `needed_action`. The audit flag (`action_state`: red `open`, blue `resolved`,
`clear`) is set only explicitly, never by quality, text or queue state. Before calling the
tool — including to open, resolve or clear a flag — read the [review layer contract](references/operations-reference.md#review-layer).
An audit also follows the [doc-audit skill](../specviber-doc-audit/SKILL.md#review-layer), which does not use `apply`.

## Batch operations

Use `specviber_batch { workspace_id, operations: [...] }` for metadata, relations, history
and task mutations. Minimum forms are in shared; each op's parameters are in
[operation types](references/batch-ops-detail.md#operation-types). Ops: `update`,
`bulk_assess`, `log`, `relate`, `unrelate`, `task`, `task_update`, `task_comment`,
`task_checkbox`, `trash`, `register`, `add_md_item`, `bulk_reclassify`.

Repo names in examples are given as `<repo>`; fetch the actual name with `specviber_folders`.

**Mutation warnings — know these before writing:**
- Inspect each result: one failed operation does not abort or roll back the others.
  Fields outside `update`'s whitelist come back as `ignored_fields`.
- `__REG_N__` back-references are **strings** (`"__REG_0__"`); never use the integer `0`.
- **Rename within the same repo:** move the file with the file tool, then `update` the same
  doc ID's `file_path` and verify the path is readable. `update` does not move a file, and
  `register` on a new path creates a new identity — it is not a rename.
- `trash` physically moves the file to `_trash/YYYY-MM-DD/<orig-path>`; do not delete it separately.
- `relate`/`unrelate` sync the restore block in project files. `unrelate` is the only legal
  way to undo a relation — never SQL.
- `register` returns `relation_check`; never finish a registration with 0 relations without
  an explicit justification. Use `relation_type: result` for a produced deliverable.
- **Action-spec close guard:** setting `done` can succeed while returning
  `doc_close_checks`. When `requires_followup` is true, immediately `update` to
  `recommended_status` (`in_progress` if AI items remain, otherwise `waiting`).
- `task` has a 60-second title dedup guard; never rerun a batch after a timeout — verify instead.
- `task_checkbox` matches the **first** checkbox containing `match`; use a unique phrase.

**Task and spec checkboxes:** a task description owns lifecycle phases
(verify/implement/test); the spec file owns implementation steps. Never duplicate a linked
spec's steps into the task. Task checkboxes have no per-item actor — the task's
`execution_target` applies to all of them. Templates are in
[task description templates](references/workflow-recipes.md#task-description-template-per-task_type).
For user handoffs, that template uses the shared Checklist rule's visible `@user:`
instruction convention; it does not introduce backend item-level ownership.

## Other tools

| Tool | Purpose |
|------|-------|
| `specviber_quality` | Aggregated quality overview: grades (A–D), status distribution, missing areas/types, stale docs, needs_attention. |
| `specviber_lookups` | List and manage lookup values. Read (default): usage counts; `action=vocabulary`: versioned icon/color vocabulary. Write: add/update/toggle_active/replace/delete/orphans/bulk_set/reorder. `icon` must be a safe Unicode grapheme. |
| `specviber_export` | Canonical organization snapshot v3 with public D/T and logical references; no internal PKs, credentials or target-local config. See [scan and restore](references/operations-reference.md#scan-and-restore). |
| `specviber_restore` | Online control plane only: `status`, `start` and a write-free `dry_run`. `replace`, verification and reopen run offline after a global writer stop and are never MCP actions. |
| `specviber_dashboard` | Overview. `project_needs_classification` is onboarding's final measure; `managed_system_docs` reports SpeVi's own files separately. Split-mode gives `file_presence_state: unknown`, not "missing". `ids_only` filters: `no_areas`, `no_types`, `no_quality`, `no_relations`, `needs_classification`, `status`, `area_group`. |
| `specviber_workspaces` | Workspace management for onboarding and repo linking: list/get/create/update/set_active/copy_lookups, plus the main plan, Focus now and Context Navigator start pointers (pointers/set_pointer). No delete: a person deletes a workspace in the web app. |
| `specviber_git` | Git status/checkpoint/commit/diff/log. `workspace_id` + `repo` select the repo; `doc_id` can derive the repo in split-mode. `paths: ["repo/relative/file"]` limits status/staging/commit and leaves other changes untouched. Credential-like assignments are stopped before staging without the value being returned. `log` takes `count` (max 30), `since`/`until` (`YYYY-MM-DD` = whole local day, or with `HH:MM`), `grep` (case-insensitive fixed text in subject and body) and `body: true` for full messages with date and author; the response says when more commits match. |
| `specviber_history` | Activity history, newest first and paginated. `doc_id` or `task_id` selects one object; without them `scope` picks the workspace-wide log: `docs` (default, document events) or `tasks` (task comments). Filters: `date_from`/`date_to` and `search`; `notes_only` (notes/reviews) and `action` filter document history only and are refused for task history. A day overview combines both scopes with `specviber_git` `log` for the same dates. |
| `specviber_drive_move` | Formatting step of a move to Google Docs: `build` writes the DOCX and the source model locally, `verify` checks the uploaded document. Your own Drive and Docs connection uploads the file. Follow the [MOVE_TO_GOOGLE_DOCS recipe](references/workflow-recipes.md#move-to-google-docs); parameters are in the [Drive move contract](references/operations-reference.md#drive-move). |

**Metadata values:** before writing a field, read its [metadata values](references/metadata-values.md)
and use `specviber_lookups` for the target workspace's active values. Task/action-spec
priority and review priority are different vocabularies. Label edits do not have the same
effect as changing lifecycle rules; see [lookup taxonomy](references/lookup-taxonomy.md).

Development diagnostics (schema, debug, migration, SQL public-ID mapping) live only in the
capability-gated [development reference](references/dev-api-reference.md). Normal
document/task flows use their dedicated tools.

## 🔄 Choosing a process recipe

Route by the requested activity, the chosen work object and the deliverable — after
shared's Document routing and Choose one work object:

- **An action spec** (execute, "do the spec"): shared's
  [WORK_ON_SPEC](../../../.specviber/shared-instructions.md#work-on-spec). No task is needed.
- **An existing task:** shared's [Task flow](../../../.specviber/shared-instructions.md#task-flow)
  plus the recipe for its deliverable. The task's `task_type` is a compatibility hint:
  `investigate` → ANALYZE_AND_REPORT, `implement` → CREATE_IMPL_SPEC or IMPLEMENT_FROM_SPEC,
  `bugfix` → IMPLEMENT_FROM_SPEC, `review`/`update` → REVIEW_AND_RESPOND (or BULK_ASSESS_AREA
  for a batch audit). When hint and deliverable disagree, the deliverable decides.
- **A systematic audit:** BULK_ASSESS_AREA together with the doc-audit skill.
- **A fresh workspace:** INITIAL_CLASSIFY via the onboarding template.

The full selection table, zone system and step-by-step recipes are in
[recipe selection](references/workflow-recipes.md#recipe-selection).

---
*Related skills:*
- *`specviber-doc-audit` — assessment criteria, audit workflows, code-vs-doc verification*
- *`specviber-action-spec` — authoring action specs and vibespecs*
- *`specviber-doc-writer` — templates per doc type, quality requirements*
- *`specviber-doc-relations` — doc chains, relation classification, consolidation*
- *`specviber-doc-extract` — knowledge extraction from chat logs*
- *`specviber-project-overview` — where the project stands and what to do next; main plan and Focus now, shown in the Project focus tab*
