# Checklists and syncing — Detailed reference

Checklists (`- [ ]`/`- [x]`) in .md files are tracked in the `docs_md_items` table. **File and database MUST be kept in sync.**

## Status, actors and progress

The six states and their syntax are defined in [Markdown Checklist Format](../../../../.specviber/shared-instructions.md#markdown-checklist-format).

`checkbox_total` counts every state; `checkbox_done` and `checkbox_dropped` are separate.
Displayed progress uses `effective_total = max(0, total - dropped)` and remaining work uses
`open_count = max(0, effective_total - done)`. A dropped item is resolved without becoming done.
`specviber_my_tasks` action-spec rows expose `checkbox_effective_total` and `checkbox_open`;
a targeted rescan summary reports done/effective total and separate open/dropped counts.

Document items have `assigned_actor`, derived from a leading `@user` marker; otherwise they
belong to AI. Task-description checkboxes have no per-item actor: the task's `execution_target`
applies to the whole description. Adding `@user` to a task checkbox does not create a backend user gate.
For the task handoff instruction convention, use shared's [Checklist Format](../../../../.specviber/shared-instructions.md#markdown-checklist-format)
and the [task template](workflow-recipes.md#task-description-template-per-task_type).
Promotion maps a document's user item to a human-targeted task, otherwise to an AI-targeted task.

Changing a document item's actor is a source edit because `@user` is part of the markdown line.
In split mode the local content API rewrites that prefix first; only a successful local write may
be reconciled to `docs_md_items` with `sync_only`. Never treat actor assignment as DB-only.

## Toggling checklist items in .md files

**MCP (`specviber_checkbox`):** Updates the .md file and syncs the database as a verified chain. In split-mode, `line_number` is only a hint: the expected normalised item text must match exactly and unambiguously. A locally failed operation is never synced, and after a successful mutation a targeted full rescan is run, so all line numbers/counts are derived from the file.
```
specviber_checkbox {
  operations: [
    { item_id: 42, action: "check", reason: "Done" },
    { item_id: 43, action: "uncheck", reason: "Reopened" }
  ],
  changed_by: "copilot"
}
```

> ⚙️ **For checkboxes in task descriptions** (database, not an .md file), use instead:
> `specviber_batch { operations: [{"op": "task_checkbox", "task_id": 178, "match": "Step text", "action": "check"}] }`

<a id="parent-completion"></a>
## Parent completion — required result and actual side effects

The required workflow is to verify the child's final status and the linked parent line.
Find parent lines with `specviber_md_items { linked_to_doc: <public child ID> }` and use
`specviber_checkbox` for any required correction. The parent implementation line may be done
only after the child's final `done` is verified; keep or restore it open at `waiting` or
`in_progress`. Do not blindly repeat a check if the line is already correctly done.

**Runtime behavior differs by path:**

- Standalone `specviber_checkbox` calls the metadata/file batch endpoint, which can automatically
  check a linked parent after a checkbox change when the child has at least one item and all
  child items are done/dropped. It resolves a `part_of` relation and a parent `>> #D...` line.
  This mechanism does **not** check the child's `doc_status` or document type. The response may
  include `parent_auto_checked`; inspect the linked parent's actual state rather than assuming
  it stayed unchanged until the status-close call. Reopening a child item does not automatically
  uncheck its parent.
- The split MCP path writes locally, sends only successes through `sync_only`, then rescans the
  affected child. That path does not run the standalone parent auto-check. Do not assume an
  automatic parent update happened merely because all child items are resolved.
- Closing a promoted **task** has a separate source-checkbox follow-up. Standalone can update the
  local file immediately and reports `auto_check_md` by batch (or `md_checkbox` from the HTTP task
  endpoint). A DB-backed SaaS metadata server always persists the task transition but must not
  guess or access the caller's clone; it reports `auto_check_md_deferred` (HTTP:
  `md_checkbox_deferred`) with reason `LOCAL_CONTENT_SYNC_REQUIRED`. Complete that file change
  through the local checkbox path when a writable provider exists, then verify both file and
  metadata. This is not the same as closing a child document.
- A document status update to `done` can return `doc_close_checks` and `parent_spec_review`.
  Those are advisory follow-up results, not proof of correct parent checkbox state.

After a final child checkbox change or close, verify both sides and correct a premature parent
check through the dedicated tool. Do not treat all done/dropped rows, an automatic checkbox
change or a successful status API response as proof that the child's entire deliverable is closed.

## Getting the item_id

**MCP (`specviber_md_items`):** Returns every item with ID, text and status:
```
specviber_md_items { doc_id: 123, flat: true }
```

> ⚠️ **WRONG:** `doc-context.php?id=DOC_ID` does NOT show individual items — only the aggregated checkbox_done/checkbox_total.

## @comments on checklist items

**Read all comments:**
```
specviber_comment { doc_id: 123 }
```

**Write a comment:**
```
specviber_comment { item_id: 42, comment: "Verified against the code", author: "copilot" }
```

Inline comments and replies accept up to 3,000 characters. Checkbox comments, replies
and free-text inline comments use the same limit in the API and web UI.

Comment text may quote HTML comments or arrows such as `-->`. The writer stores `<`
before `!--` as `&lt;` and `>` after `--` or `--!` as `&gt;`, so the text cannot end
its comment and break the line it sits on; every read returns the original text.

### Revision-bound free-text comments and replies

`specviber_comment { doc_id, after_line, comment }` accepts an optional complete
source snapshot. Use the fields returned with the comment's `snapshot` by a local
file-backed read when replying. Never reconstruct a parent from its display text.
These fields are passed unchanged to the local content endpoint; Markdown source
and excerpts are not stored in the metadata database or activity log.

| Field | Meaning |
|---|---|
| `base_hash` | SHA-256 of the displayed complete UTF-8 file, normalizing only CRLF to LF. Preserve BOM, final newline, whitespace, Unicode form and comments. |
| `unit_kind` | `content` for a new comment or `comment` for a reply. |
| `unit_start`, `unit_end` | One-based inclusive original source lines. |
| `unit_source` | Exact LF-joined original lines, including all comments. |
| `parent_comment_start`, `parent_comment_end` | For replies: zero-based UTF-8 byte offsets within `unit_source`, end exclusive. |
| `parent_comment_source` | For replies: exact raw `<!-- @comment … -->` at that span, including author/date/resolution flag. |

A file-backed GET of `write_md_comment.php` adds `snapshot` to each comment from
the same file read that produced its text. This includes standalone, inline and
multiline comments; exact parent spans distinguish comments on the same line.
Cloud-only branches do not fetch or store local Markdown bodies.

Validation precedes mutation: complete/typed fields, current file read, revision
hash, unit/source, parent span, endpoint classification, placement, then write.
Any changed valid revision returns HTTP 409 `DOCUMENT_CHANGED`, including changes
outside the target. Reload and choose the target again; keep the unsent draft.
There is no automatic reanchoring or retry. Malformed or partial snapshots return
400 `INVALID_TARGET` and cannot downgrade to the legacy route.

MCP tries `write_md_comment.php` first. Only structured status 400 with code
`NOT_COMMENT_TARGET` permits fallback to `write_inline.php`, forwarding the same
snapshot. A declared reply target, revision error or arbitrary matching error text
never creates a new free-standing comment. With all snapshot fields absent, the
legacy line route remains available and has no equivalent revision guarantee.

New renderer clients require a trusted source map and hash. Comments use whole
paragraph/quote/heading boundaries, or inline list-title/table-data-row placement.
Replies preserve the parent group and remain inline for inline list/table parents.
File checkbox comments via `item_id` retain their existing preflight contract.

**Delete a comment:**
```
specviber_comment { action: "delete", doc_id: 123, line: 16 }
```

**Mark a comment as resolved/open (toggle):**
```
specviber_comment { action: "resolve", doc_id: 123, line: 16 }
```

Resolved comments are stored with a `[done]` flag in the .md file:
```markdown
<!-- @comment dev 2026-03-13 [done]: Verified against the code -->
```

The GET response includes `resolved: true/false` per comment.
Write/delete/resolve through `specviber_comment`; never hand-edit its system-controlled
`<!-- @comment ... -->` lines.

## Syncing after a direct file change

If an already registered .md file has been restructured directly (not via `specviber_checkbox`), run a targeted rescan for that one document:

```
specviber_md_items { doc_id: 123, rescan: true, flat: true }
```

The same call **self-heals a missing `spevi:meta` block** from the database. The block is a
mirror of the DB, never a source — a full rewrite of the file that drops it therefore loses
nothing, and a targeted rescan is the way back without scanning the whole repo. The response
reports `meta_restored`; in split-mode the write is queued as `meta_blocks_to_write` for the
local content API. The instruction entry points (`AGENTS.md`, `CLAUDE.md`,
`.github/copilot-instructions.md`) remain block-free — the same policy decides here as everywhere else.

`specviber_scan` is for unknown files/bulk ingest and potentially writes restore blocks across the whole repo. It is not the normal sync path after a targeted file change, and it is never a batch operation.

After the exact generated marker in the root `AGENTS.md` proves instruction takeover, a normal scan can **restore the backup's customer content by removing only SpeVi's own anchored meta block** from these three exact paths:

- `.specviber/backup/AGENTS.md`
- `.specviber/backup/CLAUDE.md`
- `.specviber/backup/copilot-instructions.md`

The customer owns the rest of each file; it is preserved. Other backups and symlinks are untouched, and repeating the removal is idempotent. No proof means no backup change. A normal scan can also retire the exact `.github/copilot-instructions.md` registry row once takeover is proven and that live entrypoint is absent; this is not general missing-file cleanup. **`rebuild_only` performs neither the backup removal nor this row retirement.** The response reports `instruction_backup_meta_removed` and `instruction_rows_retired`.

A targeted rescan after `checkbox_mutation`, `meta_block_write`, `add_md_item` or `register` is part of the write contract and runs even if the background flag for automatic rescan heuristics is switched off.

## When a file does NOT get checklist items

Two kinds of `- [ ]` lines are never synced to the database:

1. **Lines in code blocks.** The parser masks fenced and indented code blocks, so example
   checkboxes in a code sample never become items. That is why you can safely show checkbox
   syntax in a guide.
2. **SpeVi's own template payload.** Shipped template files — spec templates with the
   `_TEMPLATE.md` suffix in `docs/specs/templates/` and project-type templates under
   `templates/project-types/<type>/` — carry checkbox lines that are *text to be delivered*,
   not work to be done. They are not registered, and `checkbox_total` stays at 0.

Point 2 matches **the template's home directory, never a copy**. If you copy a template into
your own project, it gets real, checkable checkboxes — that is the whole point of a template.
And your own working specs sitting in `docs/specs/templates/` are unaffected too, as long as
they are not named `*_TEMPLATE.md`.

> Seeing `checkbox_total: 0` on a file that obviously has checkboxes? First check which of the
> two rules applies — it is almost never a bug.
