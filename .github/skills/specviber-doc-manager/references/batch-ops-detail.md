# Batch Operations — Detailed Reference

`<repo>` in the examples is replaced with the workspace's actual repo name from `specviber_folders`.

Use this through `specviber_batch`. Endpoint/PowerShell examples require the separately
authorized, capability-checked [manual HTTP path](dev-api-reference.md#manual-http-endpoints).
An error in one operation does not roll back successful operations or abort later ones;
read each result and verify final state before retrying.

<a id="operation-types"></a>
## Operation types and side effects

| Op | Purpose | Key parameters |
|---|---|---|
| `update` | Update a doc | `id`, `fields: { title, doc_type, app_area, doc_status, quality, relevance, summary, needed_action, doc_date, doc_version, file_path, priority, sort_order, assigned_to, assigned_user_id, execution_target, visibility, source_url, areas[], types[] }` — fields outside the whitelist are returned as `ignored_fields` in the response. See [document update](#document-update). |
| `bulk_assess` | ⭐ Mass-assess | `docs: [{ id, s, q, r, a, t, ar, sum, reason }]`; keep assessment rounds to 20 or fewer (larger calls warn rather than being rejected). See [bulk_assess](#bulk_assess--detailed). |
| `log` | Log | `doc_id`, `action`, `comment` |
| `relate` | Create a doc↔doc relation | `source_doc_id`, `target_doc_id`, `relation_type`. Doc↔doc only: a doc↔task link is `task_update` with `add_doc: { doc_id, role }` (or `doc_ids` on `task`); `relate` with `target_task_id` is rejected. **Side effect:** syncs the restore block in restore-bearing project files; system paths and the three instruction entry points are skipped/cleared. The result is returned as `synced_meta_blocks` (successful/no-op) / `meta_block_errors` (per-doc errors). |
| `unrelate` | Remove a relation | `source_doc_id` + `target_doc_id` (+ optional `relation_type`), **or** `relation_id`. Without `relation_type`, all relations in that direction are removed. Direction-sensitive: if only the reverse relation exists, `deleted: 0` + a `hint` to swap source/target is returned. **Side effect:** syncs the restore block in restore-bearing project files; system paths and the three instruction entry points are skipped/cleared; logs `Relation removed: ...`. The only legal way to undo a relation — never use SQL. |
| `task` | Create a task | `title`, `task_type`, `task_status`, `priority`, `description`, `assigned_to`, [doc linking](#doc-linking-task--task_update--format), `tags[]` — **dedup guard:** the same title+workspace within 60s → returns the existing one |
| `task_update` | Update a task | `id` (alias `task_id`), `fields: { title, description, task_type, task_status, priority, sort_order, assigned_to, assigned_user_id, execution_target, visibility, requires_verification, app_area }` · aliases `status`→`task_status`, `type`→`task_type` · doc linking + `add_doc`/`remove_doc` · tags `add_tag`, `add_tags[]`, `remove_tag`, `set_tags[]`. See [task_update](#task_update--full-reference). |
| `task_comment` | Comment | `task_id`, `comment` |
| `task_checkbox` | Checkbox in a task | `task_id`, `match`, `action`. Task checkboxes have no per-item actor; the task's `execution_target` applies to the whole description. See [matching](#task-checkbox-matching). |
| `trash` | Trash | `id`, `reason` — **side effect:** physically moves the file to `_trash/YYYY-MM-DD/<orig-path>` and sets the DB flag. In split-mode the metadata API prepares ownership, the client proves the local move, and only then is the DB flag set; a failed local move leaves metadata untouched. Auto-skip if another active doc owns the same `file_path`. Restore = copying it back manually from `_trash/`. |
| `register` | Register a file | `repo`, `file_path`, `title`, `doc_type`, `doc_status`, `task_id`, `task_role`, `relations[]` (several) or `relate_to` + `relation_type` (one), `log_comment`, `areas[]`, `types[]`. `areas`/`app_area` may be omitted in an empty canonical workspace — the document deliberately stays unclassified, with no fallback to `other`. **Side effect:** writes/updates a canonical restore block and runs a targeted checklist rescan after the block write in split-mode; an unbound old block is never metadata input. On `spevi_system` and the three instruction entry points the block is skipped/removed; a customer-owned entry point remains a project document. **The response always contains [`relation_check`](#relation-check).** |
| `add_md_item` | Add a checkbox | `doc_id`, `text`, `after_heading`, `after_item_id`, `status` — creates the line locally and registers a post-write snapshot in the DB; works in both standalone and SaaS split-mode. See [checklist placement](#checklist-placement). `@user` at the start of the text gives `assigned_actor: user`; otherwise `ai`. |
| `bulk_reclassify` | Filter-based mass update | `filter: { status, area, area_group, repo, no_quality, no_areas, no_types, needs_classification, doc_type }`, `fields: { doc_status, quality, ... }`, `reason` — max 100 docs; `needs_classification` uses the same predicate as dashboard/review queue and excludes `spevi_system` |

<a id="checklist-placement"></a>
**Checklist placement (`add_md_item` and child creation):** `after_heading` must identify one real ATX heading; it inserts after the last outer checklist item's entire block in that section, or at the section end when there are no checkboxes. Descriptions, nested lists and code remain with their original item. `add_md_item.after_item_id` takes precedence and inserts a sibling at that item's indentation, resolving its unique current text even when the stored line has moved. Missing or ambiguous targets fail before insertion; code examples are not targets. Only `add_md_item` with neither target appends at EOF. Unsafe insertion inside an unclosed code block fails.

<a id="task-checkbox-matching"></a>
**`task_checkbox` matching:** it matches the **first** checkbox where `match` occurs as a substring. Use a **unique phrase** — not general words that may appear in several lines.

<a id="document-update"></a>
## Document update — fields, classification and response

Use `{ "op": "update", "id": <public D ID>, "fields": { ... } }` for an existing document.
The mutable registry fields are `title`, `doc_type`, `app_area`, `doc_status`, `quality`,
`relevance`, `summary`, `needed_action`, `doc_date`, `doc_version`, `file_path`, `priority`,
`sort_order`, `assigned_to`, `assigned_user_id`, `execution_target`, `visibility` and `source_url`.
`areas[]` and `types[]` replace their complete ordered M:N lists; the first entry is primary.

`source_url` records where a document's original lives when the repo file is only a pointer.
It accepts an `https` URL on `docs.google.com` or `drive.google.com`; `null` or an empty
string clears it, and anything else fails the operation with `invalid_source_url`. When it is
set, inspect, doc_meta, search cards, pickup and task output show an `Original: …` line: read
and edit the original with your connector instead of the repo file.
Use action-spec priority only for action specs, not ordinary documents.

Unknown registry fields are returned in `ignored_fields` with a warning. An intended rename
requires moving the file first, then updating `file_path` on the same document ID and verifying
inspect's new `full_path`. Neither `update` nor `register` moves a file.

`changed` counts **scalar registry differences**, not every side effect. Arrays `areas` and
`types` are synchronized separately, and can change classification and history while
`changed: 0` is returned. `updated_fields` names the changed scalar fields when present.
Do not add M:N counters or compare `changed` to the number of input keys to infer success.

The metadata block is synced/queued after scalar and M:N classification agree when the request
contains status, scalar type/area, or types/areas arrays. That synchronization may be needed
even when supplied values equal the DB values. System paths and instruction entrypoints follow
the separate [block policy](operations-reference.md#scan-and-restore).

Archiving has server-side effects beyond the requested fields: it clears the document's
audit flag and stores `needed_action` `archive` as `none` (see the
[review layer](operations-reference.md#review-layer)). The same rule stores `none` when
`needed_action: "archive"` is sent for an archived document, while `updated_fields` and
the update's own history entry still show the requested `archive`. Inspect shows the
stored value; do not retry.

Verify requested scalar fields, areas/types and relations with `specviber_doc_inspect`.
Read ignored fields, warnings and synchronization failures before deciding whether to retry.
The task-update `changed` counter below has different semantics: its written bookkeeping
columns count too; links/tags remain separate.

An action-spec status change to `done` can return advisory `doc_close_checks` without rejecting
the write. When `requires_followup` is true, apply `recommended_status` and verify the result:
AI work takes precedence (`in_progress`); only user work remaining means `waiting`.
`parent_spec_review` separately asks for a reread of remaining parent steps; it does not prove
the parent checkbox is in the correct state. See [parent completion](checklists-sync.md#parent-completion)
for the actual checkbox side effects and shared's close rule for the required final workflow.

<a id="child-spec-modes"></a>
## Child-spec creation and adoption — four modes

Use the dedicated `specviber_create_child_spec` tool, not a batch operation. Every call
takes `parent_doc_id` (public D ID) and the intended `workspace_id`. Choose one checkbox
selector and whether the child is new or already registered:

| Parent checkbox | Child | Arguments in addition to the parent/workspace |
|---|---|---|
| Existing empty `>>` slot | Create a new child | `item_id` or `line_text`; optional `content` |
| Existing empty `>>` slot | Adopt a registered child | `item_id` or `line_text`, plus `child_doc_id` |
| New checkbox | Create a new child | `after_heading`; optional `content` |
| New checkbox | Adopt a registered child | `after_heading`, plus `child_doc_id` |

`item_id` is the parent's checklist ID from `specviber_md_items` or inspect. `line_text`
matches a substring of its current checkbox text; choose a distinctive match. The standalone
path can rescan before lookup when the item is not yet indexed. `after_heading` identifies one
real, unique heading and creates the checkbox after its last outer checklist block, preserving
descriptions, nested lists and code. See [placement](#checklist-placement).

**Current split-path limitation:** the MCP schema accepts `item_id`, but the local content
handler requires `line_text` or `after_heading`, and the MCP bridge does not resolve an
item-only call into text. In split-mode use the verified current `line_text` for an existing
slot, or `after_heading` for a new one. An item-only error is not a missing-MCP condition and
must not be retried through another transport. This limits the selector, not explicit adoption.

`child_doc_id` links an already registered document without creating/re-registering its file;
use it when that public document ID already exists. Do not add a separate register just to
adopt it. `content` supplies the full prepared markdown for **creation** instead of the default
template. It is not an update command for an adopted child's content. Optional `title`,
`filename` and `directory` control creation; defaults derive the title from the checkbox,
the filename from the title and the directory from the parent. A file that exists without
a registration is different from `child_doc_id` adoption: inspect the intended path before
supplying content, which can target that path rather than generating a suffixed copy.

The operation creates/adopts the child, establishes `part_of` (child → parent), stamps the
parent line as `>> #D<public child ID>` and synchronizes the parent checklist. Never write
that numbered slot manually. If the slot is already linked, inspect the returned existing
child instead of creating another one. `specviber_md_items { linked_to_doc: CHILD_DOC_ID }`
finds the parent items; a later close follows [parent completion](checklists-sync.md#parent-completion).

In split-mode this is a local-file/metadata/local-marker/rescan chain, not a single rollback
transaction. Inspect `parent_file_modified`, `parent_checklist_rescanned`, `parent_rescan_error`,
`_saas_sync`, `_sync_warning` and ordinary warnings when present, then verify the child identity,
relation and parent text through inspect/md_items. A created file or successful first response
does not prove all stages finished. After partial failure, inspect the actual state before
repairing only the missing stage through the supported tools; do not repeat creation blindly.

## Back-references (`__REG_N__`)

Later operations can reference the result ID from earlier operations in the same batch:

```json
{"operations": [
  {"op": "register", "repo": "X", "file_path": "docs/NEW.md", "title": "...",
   "doc_type": "spec", "doc_status": "active"},
  {"op": "relate", "source_doc_id": "__REG_0__", "target_doc_id": 100,
   "relation_type": "supersedes"},
  {"op": "log", "doc_id": "__REG_0__", "action": "created", "comment": "New spec"}
]}
```

- `__REG_0__` = the ID produced by the operation at index 0 (register → `id`, task → `task_id`)
- Works in every field that takes a numeric ID
- If the referenced op failed (no ID) → `__REG_N__` is left unchanged → the downstream op fails with a clear error
- The placeholder is always a **string**; never use the integer `0` as a placeholder

**Replace a document (the most common multi-op pattern):**
```json
{"operations": [
  {"op": "register", "repo": "X", "file_path": "docs/NEW.md", "title": "...",
   "doc_type": "spec", "doc_status": "active"},
  {"op": "relate", "source_doc_id": "__REG_0__", "target_doc_id": 504, "relation_type": "supersedes"},
  {"op": "update", "id": 504, "fields": {"doc_status": "archived"}},
  {"op": "log", "doc_id": 504, "action": "status_changed", "comment": "Replaced by NEW.md"}
]}
```
> Alternatively: `"relate_to": 504, "relation_type": "supersedes"` directly in the register op (shorter, but `__REG_N__` is more flexible).

### Register + task in one call (common pattern)

```json
{"operations": [
  {"op": "register", "repo": "<repo>", "file_path": "docs/NEW.md",
   "title": "New investigation",
   "areas": ["auth"], "types": ["report"],
   "relate_to": 548, "relation_type": "references",
   "log_comment": "Created as part of an investigation"},
  {"op": "task", "title": "Verify investigation", "task_type": "review",
   "priority": "high", "doc_ids": ["__REG_0__"], "doc_roles": ["source"],
   "tags": ["verify"]}
]}
```

> 2 steps instead of 7: register (with inline relate_to + log_comment) + task (with the `__REG_0__` back-reference). Register also supports `task_id` + `task_role` for linking to an existing task.

### Register — all inline parameters

Successful registration returns the public document identity in `results[].id`. Agent
activity and local transcript readers count that document as changed by the chat, also
without `task_id`; an associated task is retained as a separate target. Failed operations
do not count. Reply mentions and Git commit-message text alone do not establish a change.
After updating the local MCP/Reflect runtime or installing a rebuilt extension, restart
that runtime (reload the VS Code window for the extension) and reopen the history to
reparse retained transcripts. These caches are in memory. This restores local associations
when the successful result is retained; it does not backfill server activity. The activity
endpoint records the current time, so replaying old writes to it would misdate history.

| Parameter | Purpose |
|-----------|---------|
| `relate_to` + `relation_type` | Create a relation inline (instead of a separate relate op) |
| `task_id` + `task_role` | Link to an existing task inline |
| `log_comment` | Custom log comment (default: "Registered via batch") |
| `areas[]` | Set areas directly at registration |
| `types[]` | Set doc_types directly at registration |

> **Defaults for a newly registered project document, in standalone and split-mode:** type selection is explicit `doc_type` → first entry in `types[]` → file-name detection → `description`. Status selection is explicit `doc_status` → the selected type's configured default, only when that type has a `lifecycle_class` → `not_assessed`. Areas come only from explicit `app_area`/`areas[]`; omission leaves them unclassified. A leftover `spevi:meta` block supplies neither identity nor classification. Its absence is normal, and the restore flow is separate.
>
> **Send a required start state explicitly.** An action spec should be registered as `doc_type: "action_spec"`; send `doc_status: "backlog"` when the inbox is required, instead of assuming a workspace's default. Registering an existing document does not replace its status: use `update` for an intended metadata change. SpeVi-owned documents retain their system classification and protected-area rules. Never edit a restore block to control metadata.
>
> **Lifecycle validation:** The backend validates that `doc_status` is valid for the type's lifecycle_class. Reports (one-time), for example, cannot be `active` — use `completed`.

<a id="register-relations"></a>
**Several relations in one register call** (prefer this over separate `relate` ops):
```json
{"op": "register", "repo": "<repo>", "file_path": "docs/guides/NEW.md", "title": "...",
 "relations": [
   {"target_doc_id": 449, "relation_type": "depends_on"},
   {"target_doc_id": 1152, "relation_type": "references", "note": "optional"}
 ]}
```
An invalid `relation_type` or a missing target does **not** fail the whole registration — each row is reported individually in the response's `linked_relations`. Use `result` when a spec/task produces a report document as the deliverable (not `references`).

<a id="relation-check"></a>
**`relation_check` in the register response:**
```json
"relation_check": { "relations": 0,
  "suggested": [{"id": 449, "title": "...", "via": "path:docs/guides/DEPLOY.md"}],
  "hint": "Registered with 0 relations. ..." }
```
`suggested` is filled only at 0 relations and is derived **mechanically** from the document's body text — `#D` mentions and `.md` paths that match registered docs in the workspace. They are candidates, not an answer key: relate the semantically correct ones and ignore the rest. Never finish registering a doc with 0 relations without an explicit justification for why it needs no relations to other documents.

> All created relations are logged in `docs_version_log` (the comment `Relation: <type> → #D<id>` on the source document). Find them via `specviber_history { search: "Relation:" }`. Find orphans via `specviber_dashboard { no_relations: true, ids_only: true }`.

**Register examples per lifecycle class:**
```json
{"op":"register", "repo":"X", "file_path":"docs/specs/MY_SPEC.md", "title":"...", "doc_type":"spec", "doc_status":"active"}
```
```json
{"op":"register", "repo":"X", "file_path":"docs/reports/ANALYSIS.md", "title":"...", "doc_type":"report", "doc_status":"completed"}
```
```json
{"op":"register", "repo":"X", "file_path":"docs/decisions/ADR-005.md", "title":"...", "doc_type":"decision", "doc_status":"active"}
```

## Full batch example
```json
{
  "changed_by": "copilot",
  "operations": [
    { "op": "register",     "repo": "<repo>", "file_path": "docs/NEW_DOC.md", "title": "New guide", "doc_type": "guide", "doc_status": "active", "summary": "...", "areas": ["auth"], "types": ["guide"], "relate_to": 240, "relation_type": "supersedes" },
    { "op": "update",       "id": 240, "fields": { "doc_status": "active", "quality": "B", "summary": "..." } },
    { "op": "log",          "doc_id": 240, "action": "reviewed", "comment": "Reviewed" },
    { "op": "relate",       "source_doc_id": 240, "target_doc_id": 241, "relation_type": "overlaps" },
    { "op": "task",         "title": "Merge docs", "task_type": "update", "doc_ids": [240,241], "doc_roles": ["source","source"], "tags": ["merge"] },
    { "op": "task_update",  "id": 3, "task_status": "done", "add_doc": {"doc_id": 243, "role": "result"} },
    { "op": "task_comment", "task_id": 3, "comment": "Done, merged into one document" },
    { "op": "trash",        "id": 241, "reason": "Replaced by AUTH_CONFIG.md" }
  ]
}
```

## Dedup guard for `task`

The `task` operation has built-in dedup: if a task with the same title + workspace was created within the last 60 seconds, the existing one is returned instead of creating a new one. The response contains `"deduplicated": true`. **NEVER** rerun the same batch after ^C/timeout — verify via `GET task.php` instead.

## `bulk_assess` — Detailed

**Short keys (saves ~80% JSON):**

| Short | Full field | Description |
|---|---|---|
| `s` | `doc_status` | active, outdated, completed, archived, draft |
| `q` | `quality` | A, B, C, D |
| `r` | `relevance` | critical, high, medium, low, none |
| `a` | `needed_action` | Active workspace values from `specviber_lookups { category: "needed_action" }`; `review` and `minor_update` have different meanings and availability |
| `t` | `doc_type` | spec, guide, description, plan, policy, report, log, contract, decision |
| `ar` | `app_area` | the workspace's own areas — `specviber_lookups { category: "app_area" }` |
| `sum` | `summary` | Short description |
| `reason` / `rsn` | assessment_reason | **⚠️ Justification — auto-logged as `reviewed`** |

**Agent requirement: justify each assessment.**
For an actual assessment, state a short evidence-based reason that another reader can understand without the chat history. When `bulk_assess` is the permitted workflow, every assessed document must include `reason` (or `rsn`); it creates the `reviewed` history entry. In document audit, keep the justification in the review result and the prescribed short audit note instead. Do not run a second assessment through batch just to supply this field.

**API behavior is separate:** the API can accept an assessment without `reason`, report missing reasons and validation warnings, and log generic field changes. It does not enforce the agent requirement with a blocking validation error.

**📏 Max batch size: 20 docs**
More than 20 docs yields a `batch_size_warning` in the response. Large batches lead to shallow assessments. Split into rounds of 10–20 with documented analysis per group.

**🔍 Automatic validation:**
The API checks and warns if:
- The file header contains "Draft", "TODO" or "DRAFT" but the doc is classified as active/high
- The file has been unchanged for >90 days but is classified as active with high relevance
- A spec/architecture doc is classified A/B + high/critical without `reason`

Example:
```json
{"op": "bulk_assess", "docs": [
  {"id": 152, "s": "active", "q": "B", "r": "medium", "a": "none", "t": "spec", "ar": "billing", "sum": "Invoice-line rendering.", "reason": "Grep in ui.js confirms 5 active references. Last modified Dec 2025."},
  {"id": 153, "s": "completed", "q": "B", "r": "low", "a": "archive", "t": "log", "ar": "auth", "sum": "One-time fix.", "rsn": "One-off fix, no longer current."}
]}
```

The response includes:
```json
{
  "assessed": 2,
  "missing_reasons": 0,
  "validation_warnings": ["Doc 152: File unchanged for 95 days but classified as active/medium. Consider if still current."]
}
```

## `task_update` — full reference

### Mutable fields

| Field | Note |
|---|---|
| `title` | |
| `description` | Replaced in full — no append form |
| `task_type` | Validated against the `task_type` lookup |
| `task_status` | Validated against the `task_status` lookup |
| `priority` | |
| `sort_order` | |
| `assigned_to` | |
| `assigned_user_id` | Resolves `assigned_to` from the user's `display_name` if `assigned_to` is not sent |
| `execution_target` | |
| `visibility` | |
| `requires_verification` | |
| `app_area` | |

Fields outside the list are silently ignored.

**Validation:** batch pre-validates only `task_status` and `task_type`, and then throws an error that enumerates the valid values. Other lookup fields go to the database unvalidated — an invalid `priority` is therefore stopped by the column's enum with a raw `SQLSTATE[22P02]` error instead of a readable list. No write happens in either case. (`tasks/update.php` also pre-validates `priority` and gives the readable error.)

An error in one op does not abort the batch: the other operations run and the error is reported at its own `index` in `results`.

### The `fields` wrapper and top level

The fields are accepted both in `fields: { ... }` and directly at the operation's top level — the backend merges them into the same operation before the whitelist is applied. On a clash, the value in `fields` wins.

**Use `fields`** for ordinary field updates: the same form as doc `update`, and the task fields are kept separate from the operation's own keys (`op`, `id`, `add_doc`, `doc_ids`, tag keys).

```json
{ "op": "task_update", "id": 1, "fields": { "description": "New full description" } }
```

When replacing a description, the whole text must be rewritten, including the `- [ ]` lines that are to be preserved.

### Aliases

| Alias | Equivalent to |
|---|---|
| `task_id` | `id` (the operation's task reference) |
| `status` | `task_status` |
| `type` | `task_type` |

The aliases apply only when the canonical name is missing — if both are sent, the canonical one wins.

### Combination in one call

Field updates, doc linking and tags are handled in the **same** op:

```json
{ "op": "task_update", "id": 1,
  "fields": { "task_status": "done", "description": "..." },
  "add_doc": { "doc_id": 42, "role": "result" },
  "add_tag": "reviewed" }
```

Doc linking accepts the same formats as `task` (see the Doc-linking section below). Tags: `add_tag`, `add_tags[]`, `remove_tag`, `set_tags[]` (`set_tags` replaces all).

### Interpreting the response

```json
{ "op": "task_update", "id": 1, "success": true,
  "changed": 2, "docs_linked": 1, "tag_changes": 1 }
```

| Field | Meaning |
|---|---|
| `changed` | Number of **columns written by the primary task-field update** — including its automatic bookkeeping fields, see below |
| `docs_linked` | Link counter; may be negative on removal or zero when replacement keeps the same count |
| `tag_changes` | Tag counter; clearing existing tags with `set_tags: []` can leave it at zero |
| `doc_warnings` | Only on invalid doc references |
| `task_close_checks` | Only on `task_status: done` |

**`changed` is not the number of fields you sent.** The backend adds bookkeeping fields before counting:

- `completed_at` — set on a status change to `done`, cleared on a change away from `done`
- `updated_at` + `last_activity_at` — set when `title`, `description`, `task_status` or `priority` changed

A call that sends only `task_status: "done"` therefore answers `changed: 4`. Never reconcile `changed` against the number of fields sent.

`changed: 0` with `success: true` means **no fields changed in the primary task update**. Links, tags and side effects are handled separately; a link operation can also update timestamps outside this counter. Replacing links with the same number of different links, or clearing tags with `set_tags: []`, can mutate state even when every reported counter is zero. Read the result fields and warnings, then verify the requested final links/tags/fields via `specviber_task` or `specviber_pickup` before deciding whether anything needs retrying. Counter totals alone never prove a complete no-op.

### Side effects

- **A status change auto-comments** the task (`Status changed: X → Y`).
- **`done` sets `completed_at`**; a change from `done` to another status clears it.
- **Verification hard guard:** only when workspace setting `task_verification_guard` AND task `requires_verification` are on, `task_status: "done"` is downgraded to `waiting`, assigned to the owner, given the `wait:review` tag and a system comment. Send `verified: true` in the same op to actually close. Missing/off workspace setting disables this guard even for previously flagged tasks; stored task flags are preserved. Lookup-based closing checks are independent. See the [workspace-settings API contract](write-endpoints.md#workspace-settings).
- **Promoted source checkbox:** closing the task never depends on document-provider writability. In standalone a matching source line may be checked and returned in a separate `auto_check_md` result. In DB-backed SaaS the task still closes, but the metadata server returns `auto_check_md_deferred` with `LOCAL_CONTENT_SYNC_REQUIRED` and does not touch file-backed checkbox state. Use the local checkbox path when available and verify the represented source line.
- **Auto-linking on close:** see the section at the bottom.

### Differences from the HTTP endpoint

`api/docs/tasks/update.php` has the **same field whitelist**, but is otherwise not equivalent:

| | batch `task_update` | `tasks/update.php` |
|---|---|---|
| Fields + docs + tags in one call | Yes | No — the doc and tag branches respond and exit before the field update |
| `add_tags[]` | Yes | No (only `add_tag`, `remove_tag`, `set_tags`) |
| Change comparison | Strict — a JSON `5` against a stored `"5"` counts as a change | String comparison — the same value counts as unchanged |
| Pre-validation of `priority` | No — the enum error comes from the database | Yes — readable error with the valid values |

MCP is the normal route; the HTTP form exists as a manual reference.

## Doc-linking (task + task_update) — format

Both `task` (create) and `task_update` accept all of these formats (auto-normalised via `normalizeDocLinks()`):

| Format | Example |
|--------|--------|
| Flat arrays (recommended) | `"doc_ids": [42, 55], "doc_roles": ["source", "affected"]` |
| Object array (id) | `"doc_ids": [{"id": 42, "role": "source"}]` |
| Object array (doc_id) | `"doc_ids": [{"doc_id": 42, "role": "source"}]` |
| docs alias | `"docs": [{"id": 42, "role": "source"}]` |
| Single shorthand | `"doc_id": 42, "doc_role": "source"` |
| Mixed | `"doc_ids": [42, {"id": 55, "role": "source"}]` |

Invalid items are skipped, with a clear `doc_warnings` array in the response. Default role: `affected`.

**`add_doc` (single format in task_update):**
- As an int: `"add_doc": 243, "doc_role": "result"`
- As an object: `"add_doc": {"doc_id": 243, "role": "result"}` or `{"id": 243, "role": "result"}`

## ❗ Common AI mistakes to avoid

| Mistake | Symptom | Right way |
|---|---|---|
| Wrapping fields in `"data": {}` | `id required` | Keep `id` at the top level and put document fields in `fields`: `{"op":"update", "id":19, "fields":{...}}` |
| Omitting or misspelling the registration path | `repo and file_path required` | Send `file_path` with `repo`; `filepath` is a supported compatibility alias, not the preferred spelling. |
| Invalid `relation_type` | Error / invalid relation result | Use a supported relation type: `supersedes`, `depends_on`, `overlaps`, `part_of`, `references`, `conflicts`, `result` |

## 📊 relation_type (enum values)

| Value | Meaning | Example |
|---|---|---|
| `supersedes` | The source replaces the target | A new spec replaces an old spec |
| `depends_on` | The source depends on the target | A test guide depends on a user guide |
| `overlaps` | The documents overlap | Two docs describing the same feature |
| `part_of` | The source is part of the target | A sub-guide is part of a main guide |
| `references` | The source references the target | A changelog refers to a spec |
| `conflicts` | The documents contradict each other | Two docs with conflicting instructions |
| `result` | A work document produces a deliverable | An action spec produces a report |

## 🔗 Auto-linking

### `relate_to` on register

The `register` operation supports `relate_to` + `relation_type` to create a relation to an existing doc in the same call:

```json
{"op": "register", "repo": "<repo>", "file_path": "docs/NEW_SPEC.md",
 "title": "New spec", "doc_type": "spec", "doc_status": "active",
 "relate_to": 240, "relation_type": "supersedes"}
```

The response includes `linked_relation`:
```json
{"op": "register", "success": true, "id": 509,
 "linked_relation": {"target_doc_id": 240, "relation_type": "supersedes"}}
```

- `relation_type` default: `references` (if omitted)
- Invalid `relation_type` → `relation_error` in the response (the registration still succeeds)
- Duplicate-safe: if the relation already exists, no new one is created
- **Also works on "already exists":** If the file is already registered, `relate_to` and the `task_id` link are still run

### `task_id` + `task_role` on register

Register + link to a task in the same op:
```json
{"op": "register", "file_path": "docs/X.md", "repo": "<repo>",
 "title": "...", "doc_type": "spec", "doc_status": "active",
 "task_id": 224, "task_role": "affected"}
```

### Auto-link on task close

If a batch contains a `task_update` with `task_status: done` AND there are `update`/`log`/`register` operations for docs that are **not** already linked to that task, they are linked automatically with the role `affected`. This prevents the most common AI mistake: forgetting `add_doc` when closing a task.

The result then includes an extra `auto_link` entry: `{"op": "auto_link", "linked": [{"task_id": 6, "doc_id": 246}]}`
