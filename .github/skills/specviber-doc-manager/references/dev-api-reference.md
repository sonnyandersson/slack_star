# Development diagnostics and manual HTTP reference

**Capability gate:** Read this file only for authorized development diagnostics when
`specviber_db` is actually exposed, or an explicitly authorized manual HTTP/API test against
a runtime known to provide those endpoints. Do not load it for normal SaaS document work.
It grants no SQL/HTTP fallback when MCP is unavailable; shared's escalation rule still applies.
The `dev`/`saas` instruction profile describes available capability, not distribution ownership.

## Database diagnostics

`specviber_db` is registered when `SPECVIBER_DEV_TOKEN` is configured in the MCP runtime.
Without that capability, the tool is absent. Do not infer its availability merely because
the client is local, self-hosted or running against a development-looking URL.

| Need | Correct route |
|---|---|
| Normal document/task reads and writes | Dedicated SpeVi tools, including `specviber_batch` |
| Table structure | `specviber_db { action: "schema", table: "<table>" }`; omit table for all |
| Authorized data diagnostics | `specviber_db { action: "query", sql: "SELECT ..." }` |
| Small diagnostic sample | `specviber_db { action: "sample", table: "<table>", limit: 5 }` |
| An independently authorized migration | `specviber_db { action: "exec", sql: "ALTER TABLE ..." }` |

`exec` refuses SQL that deletes, truncates or drops `docs_workspaces` or `docs_orgs` with
403 `workspace_delete_requires_browser`; a person deletes a workspace in the web app.

A normal metadata/task/relation/history write must keep the dedicated tool's validation,
history and local-file synchronization; equivalent-looking SQL does not preserve that chain.
When this diagnostic capability is appropriate, use the MCP tool instead of manually calling
`dev_db.php`. A tool miss requires shared's escalation sequence, not a direct SQL retry.

<a id="database-identity"></a>
## Database identity

`docs_registry.org_local_id` is the public D number and `docs_tasks.org_local_id` the public T
number. Their `id` columns are internal primary keys. Public and internal numbers may coincide
on older rows; never rely on that coincidence. Feed MCP tools the public number.

```sql
SELECT r.org_local_id AS public_document_id, r.title
FROM docs_registry r
WHERE r.workspace_id = :workspace_id AND r.is_deleted = false
```

Joins still use internal PK/FKs, for example `docs_doc_areas.doc_id` and relation endpoints.
Only the exposed product identity uses `org_local_id`. Inspect the actual schema before
assuming every metadata, authentication or runtime table has a `workspace_id` column.

## Manual HTTP endpoints

These endpoint examples are for the authorized developer test, not an alternate normal
agent workflow. Verify endpoint availability in the selected runtime first. Use the
[authentication reference](auth-and-session.md) only when the test itself needs HTTP.

| Endpoint | Purpose |
|---|---|
| `GET api/docs/ai/dashboard.php?workspace_id=<id>&format=md` | Overview; `ids_only=1` returns IDs |
| `GET api/docs/ai/doc-context.php?workspace_id=<id>&ids=<ids>&content=1&format=md` | Documents and local content where this runtime supports it |
| `GET api/docs/ai/doc-context.php?workspace_id=<id>&q=<text>&sort=created_at&order=DESC&format=md` | Search mode; `sort` accepts `updated_at` (default), `created_at`, `file_modified`, `file_created`, `title`, `file_path`. An unsupported value returns 400 |
| `GET api/docs/ai/task.php?workspace_id=<id>&id=<id>&format=md` | Task detail; `ids` selects several; `tag` includes all task statuses |
| `GET api/docs/ai/doc-inspect.php?workspace_id=<id>&id=<id>&format=md` | Structured document work object |
| `POST api/docs/ai/batch.php?workspace_id=<id>` | Batch; also accepts top-level JSON `workspace_id` if the query selector is absent |

### Structured metadata for local integrations

These are product integration formats, not an HTTP fallback for ordinary agent work.
Use authenticated metadata requests with the intended workspace explicitly supplied:

- `ai/doc-inspect.php?id=<public-D>&workspace_id=<ws>&format=json` returns `doc`,
  `checklist`, `relations`, `child_specs`, `tasks`, `notes` and `inline_comments`.
  `doc.id` is public; `repo` and `file_path` identify the registered file. `doc.needed_action`
  is always a value, `none` when nothing is flagged. The document projection does not itself
  carry `workspace_id`: retain the authenticated request scope.
  Relations include `related_id`, `related_workspace_id`, type and direction; validate
  the related workspace before following a link. There is no markdown body in this format.
- `ai/task.php?id=<public-T>&workspace_id=<ws>&format=json&content=0` returns `task`,
  `docs`, `tags`, `comments` and a presentation `markdown` field. Use structured fields,
  not markdown parsing, for identity. `task.id` and linked `docs[].id` are public IDs;
  validate their `workspace_id`. `content=0` avoids requesting linked document bodies.
- `workspaces.php?action=get&id=<ws>&workspace_id=<ws>` returns `workspace`. Use its
  authenticated, caller-projected `repos` and `local_content_api_url`; hosted local
  paths are personal runtime metadata, not proof of server filesystem access.

Responses may contain additional fields. IDs without their object kind and authenticated
connection/workspace are not a globally unique key. File content is read locally.

Token authentication fixes the workspace; a conflicting query selector returns 403. Without
token binding, the metadata selector uses query parameter then session default. SaaS without
either returns 400; only standalone retains a legacy fallback. Always send the intended
workspace explicitly. Batch gives the query selector precedence over its JSON body; the
token binding still applies. A fallback workspace is never authority for a write.

Dashboard filters include `status`, `action`, `repo`, `no_quality`, `no_areas`, `no_types`,
`no_relations`, `needs_classification` and `area_group`. Document context accepts `area`,
`area_group`, `repo`, `status`, `type`, `action`, `q`, `task_id`, `task_tag`, `limit`;
`include_history=1` includes automatic history events instead of just notes/reviewed entries.
For precise write contracts see [batch operations](batch-ops-detail.md) and the gated
[manual write examples](write-endpoints.md).

When a manual PowerShell test sends non-ASCII text, encode the JSON as UTF-8 bytes and send
`Content-Type: application/json; charset=utf-8`. MCP already handles UTF-8; it needs no manual
login or encoding ceremony.
