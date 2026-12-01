# Search & Filter — Detailed reference

> **Tip:** Start with `specviber_search { view: "index" }` when choosing candidate documents. Open selected documents with `specviber_doc_inspect`. Omit `view` for full cards (`content: true` also returns file content).

## Compact document index

`specviber_search` accepts `view: "index"`. It returns one metadata row per document,
with a page header containing the shown count, total, offset and next offset (or end).
It never reads local files; the metadata server alone is sufficient, also in split mode.

| Parameter | Index contract |
|---|---|
| `limit` | Integer 1–200, default 100 |
| `offset` | Nonnegative integer, default 0 |
| `scope` | `project` (default) excludes `spevi_system` membership; `all` includes it |
| `include_summary` | Boolean, default true; false omits the summary |
| `repo`, `status` | Exact repository and document status filters; index only in MCP |
| Existing filters | `q`/`query`, `ids`, `area`, `area_group`, `doc_type`, `task_id`, `task_tag`, `sort`, `order` |

Filters combine with AND, including when `ids` is supplied. `q` preserves the full
substring match against title, path and summary, or a public D-ID lookup; it is not
word-based/fulltext search. Sorting uses the card fields and `updated_at DESC` default,
nulls last, with descending public D-ID as tie-breaker. Unlike cards, sorting and limits
also apply to explicit index IDs. Deleted rows are always excluded; archived, completed
and outdated rows retain their real status. Missing/filtered IDs yield an empty page.
Pages are stable for unchanged data, not a snapshot across concurrent mutations.

Rows contain public ID/link, registered title (filename fallback), status, needed action,
types, areas, repo, relative path, optional summary and `Original` when `source_url` exists.
Original means an external original, not a synchronized copy. No freshness guarantee is
implied by `needed_action: none`. Text line breaks and markdown delimiters are escaped.

Index-specific options without `view: "index"` are rejected. `content: true` is rejected
in index mode. An older metadata server without the index response produces an explicit
update-server error. Default card requests remain unchanged.

HTTP: `ai/doc-context.php?view=index&format=json&workspace_id=...` returns
`{success:true, view:"index", docs:[...], total, limit, offset, next_offset}`.
Each doc has `id`, `title`, `doc_status`, `needed_action`, `types`, `areas`, `repo`,
`file_path`; `summary` may be null/empty and is omitted for `include_summary=0`.
`source_url` is omitted when unset. HTTP uses `type` for MCP's `doc_type`, and
`include_summary=1|0`. No internal IDs or absolute file paths are returned.
`next_offset` is offset plus returned count while more rows remain, otherwise null.
Empty/beyond-end pages have `docs:[]` and `next_offset:null`. Invalid index options,
file-content requests and explicit formats other than JSON return HTTP 400.

```text
specviber_search { view: "index", area: "auth", limit: 25 }
specviber_search { view: "index", area: "auth", limit: 25, offset: 25 }
specviber_search { view: "index", scope: "all", include_summary: false }
```

The following section describes the separate `list.php` HTTP endpoint.

## Searching documents with filters (list.php)
```
GET api/docs/list.php?area=auth&status=not_assessed&limit=50
```
Filter parameters (all optional):
- `repo` — filters by repo (the names are the workspace's repo names; `specviber_folders` lists them)
- `area` — filters via the M:N table (e.g. `auth`, `billing`, if present in the workspace)
- `area_group` — filters by area group (e.g. `product`, `architecture`, `business`, `internal`)
- `type` — filters via the M:N table (e.g. `config`, `guide`)
- `status` — doc_status (`not_assessed`, `active`, `outdated`, etc.; choose a status valid for the document's lifecycle)
- `action` — needed_action; read the target workspace's active lookup values (`review` and `minor_update` are distinct, not interchangeable)
- `priority` — include filter for action specs: `critical`, `high`, `medium`, `low` (comma-separated is supported); ordinary documents never match
- `exclude_priority` — excludes matching action specs but keeps ordinary documents
- `starred` — strictly `1` (only my starred ones) or `0` (only my unstarred ones); AND-combined with the other filters
- `q` — free-text search in title, path, summary
- `sort` — sort field: `file_modified`, `file_created`, `created_at`, `updated_at`, `title`, `file_path`, `doc_status`, `priority`
- `order` — `ASC` or `DESC`
- `limit` — max count (default 200)
- `offset` — pagination offset

Returns: `{ data: [...], total: N, limit: N, offset: N }` — every doc includes `areas[]` and `types[]` arrays.

`sort=priority` always keeps the groups `critical → high → medium → low → ordinary documents`.
`order=DESC|ASC` only flips `created_at` within each group. Priority is business
metadata for action specs only; the storage's technical default on ordinary documents
must never turn them into medium-priority results.

Review priority is a different field: `specviber_review { priority: "p1" }` filters
`ai_priority`; document/task `priority` uses `critical/high/medium/low`. If a search is
empty, check the workspace, active lookup values, lifecycle and entity-specific
filters before concluding that no relevant work exists. An unsupported value or an
action-spec-only priority filter does not prove the absence of ordinary documents.

## Sorting `specviber_search`

`specviber_search` returns document cards in `updated_at DESC` order unless you say
otherwise. Two parameters change that, using the same field vocabulary as `list.php`:

- `sort` — `updated_at` (default), `created_at`, `file_modified`, `file_created`, `title`, `file_path`
- `order` — `DESC` (default) or `ASC`
- `limit` — max documents returned (max 200; default 50 with a filter, 200 without)

```
specviber_search { workspace_id: WS, sort: "created_at", order: "DESC", limit: 3 }   # three newest registrations
specviber_search { area: "auth", sort: "file_modified", order: "ASC", limit: 10 }    # ten stalest files
```

Pair `sort` with `limit` for a top-N question. Without `limit` the search returns up to
200 full document cards, so an unbounded sorted search is an expensive way to read three rows.

The four time fields answer different questions, and picking the wrong one silently
answers the wrong question:

| Field | Changes when |
|---|---|
| `created_at` | the document was registered in SpeVi |
| `updated_at` | its SpeVi metadata changed (status, areas, classification, checklist sync) |
| `file_created` | the file itself was created on disk |
| `file_modified` | the file content was last written |

An edited file that nobody reclassified moves on `file_modified` but not on `updated_at`;
a document migrated into SpeVi long after it was written has a recent `created_at` and an
old `file_created`. Rows with an empty sort value always sort last, in both directions.

For full cards, sorting applies to search mode only. With `ids`, the requested order is kept. An
unsupported `sort` value is rejected with `400`, never quietly replaced by another
order — a returned list is therefore always sorted the way you asked.
