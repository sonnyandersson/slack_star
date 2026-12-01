# Write endpoints — Detailed reference

> **MCP agents:** Use SpeVi's dedicated tool for the data being changed. Supported metadata and task operations go through `specviber_batch`; file checkboxes use `specviber_checkbox`, task-description checkboxes use batch `task_checkbox`, and inline comments use `specviber_comment`. These tools preserve their own validation, history and synchronization. Allowed ordinary document prose is edited with file tools; after changing checklist structure, rescan that document's items. Follow [metadata authority](operations-reference.md#metadata-authority) and the [checkbox guide](checklists-sync.md). The PowerShell examples below are only for an explicitly authorized manual test in a capable runtime, under the [development gate](dev-api-reference.md); they are not normal SaaS agent instructions or a missing-MCP fallback.

## Source-position writes in local content endpoints

`write_inline.php` supports `type: comment|task|highlight`; `write_md_comment.php`
supports a comment reply with `after_line`. Their local standalone, content-only
and split-mode branches share the same revision/placement checks. Use the
[complete source snapshot contract](checklists-sync.md#revision-bound-free-text-comments-and-replies)
for modern comments and replies; all fields absent selects legacy line handling.
A partial package is rejected, never downgraded.

New renderer clients derive positions from their trusted source map, preserve the
original raw file, and hash the same revision. `after_line` is only a hint for a
modern request. The server validates the revision before checking old line bounds
or deciding whether the target is a comment. `unit_source` retains comments.
File-backed comment GET responses carry each parent's complete `snapshot`; source
bodies do not move into cloud metadata/history.

Placement depends on the operation. A comment follows the full paragraph, quote
or heading, and stays inline on a list-title/table-data row. A reply follows the
parent group or stays inline with an inline list/table parent. A new task follows
the entire unit and its attached comments; in a list it has the same sibling
indent. For tables, quotes and code it follows the whole enclosing construction.
The response's `inserted_at_line` is the actual written position.

After a confirmed file-only write, browser and VS Code callers extract the local
checklist facts with `rescan_items.php` and publish a targeted `md_items.php` rescan.
This keeps inserted tasks and shifted line numbers in sync. The standalone DB-backed
endpoint already performs that rescan; callers must not register the same task again.
A metadata sync failure is reported separately from the successful file write and
never causes an automatic retry of the source write. Rejected writes perform no rescan.

Modern highlights also require these fields:

| Field | Definition |
|---|---|
| `highlight_line` | One-based original source line within the verified unit. |
| `highlight_byte_start`, `highlight_byte_end` | Zero-based UTF-8 byte offsets on that line, end exclusive. |
| `highlight_source` | Exact literal source substring, equal to request `text`. |
| `highlight_action` | `add` or `remove`. |

The renderer converts DOM Range UTF-16 positions through a verified literal text
run to original UTF-8 positions. The server checks the exact raw span and its
literal eligibility. URLs, attributes, comments, code, escapes, entities and
Markdown delimiters are not writable text spans. Literal link labels and emphasis
text can be mapped. Cross-line or unmappable selections are rejected without a
text-search fallback. Remove only accepts the complete body of an existing highlight
and removes only its two enclosing delimiters; partial removal is rejected.

| Response | Required handling |
|---|---|
| 409 `DOCUMENT_CHANGED` | No write. Keep draft, reload, let the user select the target again. |
| 409 `HIGHLIGHT_UNMAPPABLE` | No write. Explain the selection limit; do not select a different occurrence. |
| 400 `INVALID_TARGET` | No write. Report malformed/partial target fields. |
| 400 `NOT_COMMENT_TARGET` | Only the comment tool's first endpoint may route this verified content target to `write_inline.php`, preserving the snapshot. |
| Success | Close input only after actual server confirmation; replace raw source, map, DOM and hash together before the next source write. |

Client error transports preserve numeric HTTP status, `code` and payload. Error
text alone never triggers fallback. Missing trusted source mapping, supported
sanitization or hashing disables new clients' source writes. Checkbox comments by
item ID keep their separate existing preflight. Revision validation applies to
the file snapshot read for the write; it does not provide a transaction against
arbitrary external editors.

<a id="workspace-settings"></a>
## Workspace key/value settings

`api/docs/workspace-settings.php` uses the explicit query `workspace_id` (otherwise
the session's active workspace), requires authentication and workspace access, and
requires a writable workspace for POST. This is separate from lookup configuration.

| Request | Response / contract |
|---|---|
| `GET ?workspace_id=1&key=task_verification_guard` | `{ "key": "task_verification_guard", "value": false }`; boolean, missing row means OFF |
| `POST ?workspace_id=1` with `{ "key": "task_verification_guard", "value": true }` | `{ "success": true, "key": "task_verification_guard", "value": true }`; persisted in `docs_workspace_settings` |

POST accepts booleans, `0`/`1`, or `"0"`/`"1"` and stores `"0"`/`"1"`.
`null` or `""` deletes the row and returns `value: false`. Other values return 400.
Other supported keys retain their contracts: `infograf_start_doc` (positive public
document ID in this workspace) and `labs` (known lab keys). Missing/invalid keys return
400, unknown document IDs 404, and unauthenticated/unauthorized requests 401/403.

The verification guard is effective only when this setting AND the task's
`requires_verification` flag are on. OFF overrides existing flags without clearing them;
enabling the setting later restores opt-in behavior. `tasks/list.php` and
`tasks/kanban_items.php` expose boolean `task_verification_guard` on each task; clients
combine it with `requires_verification` for verification UI and prompts. Both
`tasks/update.php` and batch `task_update` enforce that condition before their existing
verification downgrade/owner/tag/comment handling. `verified: true` bypasses an active
verification guard. Existing lookup-based `task_close_guard` checks are unchanged.

## Update a task

The same operation updates all the task fields — not just the status.

**MCP (specviber_batch) — status change:**
```json
{"op": "task_update", "id": 1, "fields": {"task_status": "in_progress"}}
```

**MCP (specviber_batch) — replace the description:**
```json
{"op": "task_update", "id": 1, "fields": {"description": "New full description"}}
```
`description` is replaced in full; rewrite the whole text, including the checkbox lines that are to be preserved.

Fields that can be updated: `title`, `description`, `task_type`, `task_status`, `priority`, `sort_order`, `assigned_to`, `assigned_user_id`, `execution_target`, `visibility`, `requires_verification`, `app_area`. The fields may sit in `fields` or at the top level — `fields` is recommended. Aliases: `status`→`task_status`, `type`→`task_type`, `task_id`→`id`.

Possible task_status values: `backlog`, `todo`, `in_progress`, `waiting`, `done`, `cancelled`

Task/action-spec `priority` values are `critical`, `high`, `medium`, `low`.
The review tool's `priority` parameter instead writes `ai_priority` with
`p1`, `p2`, `p3`, `p4`; do not send those review values to task or document priority.

**PowerShell:**
```powershell
$body = '{"id": 1, "task_status": "in_progress"}'
Invoke-WebRequest -Uri "http://localhost/<installation>/api/docs/tasks/update.php" -Method POST -Body $body -ContentType "application/json" -WebSession $session -UseBasicParsing
```
The HTTP endpoint has the same field whitelist, but takes the fields **flat** (no `fields` wrapper) and handles one thing per call: the doc and tag operations respond and exit before the field update runs. It also lacks `add_tags[]`. See `batch-ops-detail.md` for the full list of differences.

## Add a comment to a task
**MCP (specviber_batch):**
```json
{"op": "task_comment", "task_id": 1, "comment": "Reviewed 3 documents, all OK", "commented_by": "copilot"}
```
**PowerShell:**
```powershell
$body = '{"task_id": 1, "comment": "Reviewed 3 documents, all OK", "commented_by": "copilot"}'
Invoke-WebRequest -Uri "http://localhost/<installation>/api/docs/tasks/comment.php" -Method POST -Body $body -ContentType "application/json" -WebSession $session -UseBasicParsing
```

## Update document metadata
**MCP (specviber_batch):**
```json
{"op": "update", "id": 5, "fields": {"doc_status": "active", "quality": "B", "relevance": "high", "needed_action": "none", "summary": "Short description"}}
```
**PowerShell:**
```powershell
$body = '{"id": 5, "doc_status": "active", "quality": "B", "relevance": "high", "needed_action": "none", "summary": "Short description of the document"}'
Invoke-WebRequest -Uri "http://localhost/<installation>/api/docs/update.php" -Method POST -Body $body -ContentType "application/json" -WebSession $session -UseBasicParsing
```
Fields that can be updated:
- `doc_status`: choose the target document's lifecycle-valid state from [metadata values](metadata-values.md#doc_status); action specs use task lifecycle states
- `quality`: null, A, B, C, D
- `relevance`: null, critical, high, medium, low, none
- `needed_action`: the target workspace's active `needed_action` lookups; `review` and `minor_update` express different work and must not be substituted for one another
- `summary`: Free text
- `title`: Free text
- `areas`: Array, e.g. `["auth", "licensing"]` — syncs the M:N table
- `types`: Array, e.g. `["guide", "spec"]` — syncs the M:N table

**Note:** All classification values are validated against the `docs_lookup_values` table. Invalid values give HTTP 400.

`update.php` keeps the `<!-- spevi:meta -->` block in sync when the request contains
`doc_status`, `doc_type`, `app_area`, `areas` or `types` — even if the value is already
the same in the database. In standalone, the endpoint writes the file directly and returns
`meta_block_synced`. In SaaS it returns `meta_blocks_to_write`; the shared browser and
MCP clients then write the block via the local content API before the metadata operation
is reported as successful. Browser document views must first prove that the current repo's
local provider is reachable; otherwise they omit/block these mirrored fields while preserving
DB-only fields such as title, summary, quality, relevance, needed action, priority and assignee.
Task writes are DB-only and are never gated by a document's provider.

## Bulk-update documents
**MCP (specviber_batch):**
```json
{"op": "bulk_assess", "docs": [
  {"id": 10, "s": "active", "a": "none", "reason": "..."},
  {"id": 11, "s": "active", "a": "none", "reason": "..."}
]}
```
**PowerShell:**
```powershell
$body = '{"ids": [10, 11, 12], "doc_status": "active", "needed_action": "none"}'
Invoke-WebRequest -Uri "http://localhost/<installation>/api/docs/bulk_update.php" -Method POST -Body $body -ContentType "application/json" -WebSession $session -UseBasicParsing
```

## Log activity
**MCP (specviber_batch):**
```json
{"op": "log", "doc_id": 5, "action": "reviewed", "comment": "Reviewed by copilot, the content is current"}
```
**PowerShell:**
```powershell
$body = '{"doc_id": 5, "action": "reviewed", "comment": "Reviewed by copilot, the content is current"}'
Invoke-WebRequest -Uri "http://localhost/<installation>/api/docs/log.php" -Method POST -Body $body -ContentType "application/json" -WebSession $session -UseBasicParsing
```

## Create a relation between documents
**MCP (specviber_batch):**
```json
{"op": "relate", "source_doc_id": 240, "target_doc_id": 241, "relation_type": "overlaps", "note": "Both describe log configuration"}
```
**PowerShell:**
```powershell
$body = '{"action": "add", "source_doc_id": 240, "target_doc_id": 241, "relation_type": "overlaps", "note": "Both describe log configuration", "created_by": "copilot"}'
Invoke-WebRequest -Uri "http://localhost/<installation>/api/docs/relations.php" -Method POST -Body $body -ContentType "application/json" -WebSession $session -UseBasicParsing
```
relation_type: `supersedes`, `depends_on`, `overlaps`, `part_of`, `references`, `conflicts`, `result`

Remove a relation:
```powershell
$body = '{"action": "remove", "id": 5}'
Invoke-WebRequest -Uri "http://localhost/<installation>/api/docs/relations.php" -Method POST -Body $body -ContentType "application/json" -WebSession $session -UseBasicParsing
```

## Create a task (with documents and roles)
**MCP (specviber_batch):**
```json
{"op": "task", "title": "Merge the auth configuration documents", "task_type": "update",
 "priority": "medium", "description": "Part 1 and Part 2 cover the same area",
 "doc_ids": [240, 241], "doc_roles": ["source", "source"],
 "tags": ["merge", "cleanup-auth-2026-02"]}
```
**PowerShell:**
```powershell
$body = '{"title": "Merge the auth configuration documents", "task_type": "update", "priority": "medium", "description": "Part 1 and Part 2 cover the same area", "doc_ids": [240, 241], "doc_roles": ["source", "source"], "tags": ["merge"]}'
Invoke-WebRequest -Uri "http://localhost/<installation>/api/docs/tasks/create.php" -Method POST -Body $body -ContentType "application/json" -WebSession $session -UseBasicParsing
```
task_type: `investigate`, `implement`, `review`, `update`, `bugfix`

doc_roles (optional, one per doc_id): `source`, `result`, `affected`

tags (optional): `"tags": ["cleanup-auth-2026-02"]` — one or more tags for grouping tasks.
