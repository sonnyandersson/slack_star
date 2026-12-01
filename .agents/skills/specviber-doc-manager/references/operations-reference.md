# Operations reference — local setup, discovery, metadata and review

Read the relevant section when working on its operation. These are operation contracts,
not permission to start installation, change data or bypass the shared workflow.
Normal agent operations use the dedicated `specviber_*` tools. An endpoint named here
identifies the component that implements a feature; it is not an HTTP fallback instruction.

<a id="git-read-views"></a>
## Read-only Git views

The web UI reads `GET api/docs/file_diff.php` in standalone mode and
`GET api/docs/content/file_diff.php` through `resolveContentUrl` in split mode.
The routes share local implementation, authentication, workspace checks and the configured
repo-key resolver. The hosted metadata server never reads a repository or caches content.
The actions make no Git, file or metadata changes. They are UI endpoints, not MCP actions.

| Action | Input besides `workspace_id` and `repo` | Result besides `success` and `git` |
|---|---|---|
| `history` | Required `file_path`; `limit` defaults to 20, clamped to 1–50 | `file_path`, `worktree_status`, `commits: [{sha,short,author,date,subject,status,path,old_path}]`, `has_more`, `github`; `date` is author date |
| `diff` | Required `file_path`, `sha` (7–64 lowercase hex or `WORKTREE`); optional historical `path`, `old_path` | Full `sha`, `parent`, `path`, `old_path`, `old_exists`, `new_exists`, `binary`, `patch`, `old_content`, `new_content`, `truncated: {patch,old,new}`, `file_path` |
| `commits` | Explicit workspace/repo; both `from` and `until` as RFC3339 with offset, or neither; `limit` 1–100 (default 50); `offset` integer ≥0 (default 0); full `head` hash required when offset >0 | `head` full SHA (null for unborn HEAD), `commits: [{sha,short,committed_at,subject}]`, `has_more`, `next_offset` or null, `truncated:false` |
| `files` | Explicit workspace/repo; `sha` as 7–64 lowercase hex | Full `sha`, first `parent` or null, `is_merge`, `files: [{path,old_path,status,readable,reason}]`, `truncated:false` |

`commits` filters by committer date with inclusive boundaries **before** pagination,
including nonmonotone dates. The first read locks HEAD; further pages use its full SHA,
so another commit cannot shift offsets. Refresh reads a new HEAD. Backend order owns the
offset; client ranking applies only to loaded entries. Root history includes merges and
empty commits. For a configured Git subdirectory, ordinary commits must touch that root;
merges remain, including merges with unchanged trees.

`files` compares each commit with its actual first parent, or empty content for a root
commit. NUL-separated records preserve spaces, tabs and Unicode filenames. Paths are relative
to the configured root; renames across it become additions/deletions inside that root.
File history stops at an incoming rename boundary rather than exposing outside paths.
Unsupported filenames stay visible with `readable:false` and an explanation; selection is
disabled. Supported paths are preserved exactly, without trimming or slash normalization.
Empty/absolute paths, NUL, backslashes and empty, `.` or `..` segments are rejected.
Git uses literal pathspecs, with external diff and text conversion disabled.

Missing Git/non-repositories return `git:false` with `reason` and `detail`. Invalid
parameters return 400, unknown commit/snapshot 404, and a repo list exceeding 1 MiB
returns 413 without partial records. Unsupported Git options and other Git errors are
readable errors, not empty history. Blob content remains capped at 512 KiB and patches
at 1 MiB with explicit truncation flags; binary content has no text diff.

`history.github` is null when origin is absent or is not a recognized GitHub remote;
otherwise it contains `{repository: "owner/name", ref: <full HEAD hash or null>,
path_prefix: <configured root's prefix inside the Git worktree>}`. No raw remote URL or
credentials leave this route, and no network request checks whether a local commit has
been pushed. **Open on GitHub** is a GitHub icon in the preview header, visible only
while Git history/diff is open with a selected commit. It opens that commit; uncommitted
changes have no commit link. The diff toolbar keeps change counts next to navigation.

<a id="personal-stars"></a>
## Personal stars and action-spec priority

- `POST api/docs/stars.php?workspace_id=<id>` takes
  `{ "entity_type": "document"|"task", "id": <positive public D/T ID>, "starred": <boolean> }`.
  The operation is idempotent and returns the public ID and final `starred`. The authenticated
  user owns the star; internal primary keys are not returned.
- `list.php`, `get.php`, `tasks/list.php`, `tasks/kanban_items.php` and Chain projections
  return `starred: boolean`. `starred=1|0` is strict, user-specific and AND-combined with
  the other list filters. An omitted parameter means all.
- Document `priority` and `exclude_priority` accept `critical,high,medium,low` and apply
  to action specs only. Include excludes ordinary documents; exclude keeps them.
  `sort=priority` fixes the groups critical → high → medium → low → ordinary documents.
  `order` affects `created_at` within each group; title and public ID break ties.
- Stars and priority use the metadata API, also in split-mode. Never write them through
  the local content API. Stars never enter markdown meta, export/restore, shared entity
  change history or its `updated_at`. There is no star MCP tool.

Review `ai_priority` is a separate field with `p1/p2/p3/p4`, despite the review tool calling
its parameter `priority`. See [metadata values](metadata-values.md#priority-and-review-priority).

<a id="agent-activity"></a>
## Agent activity

In every workspace, a successful **writing** SpeVi call records which AI client last
worked on the task or document it names: the client, the user, the time and an opaque
session ID, never titles, messages or paths. There is no switch. Starting a task
with `specviber_pickup`, a checkpoint or commit with a task or document ID, task and
document operations in `specviber_batch`, checkbox writes, comment writes and child-spec
creation all count. Reads and failed calls do not.

The agent does nothing for this. It never reports a session ID, makes no extra call and
handles no recording error: the MCP server records after the tool has answered, the tool's
parameters and response are unchanged, and a recording failure reaches only the server's
stderr. The stored session ID is a hint for reopening a chat, not proof of which chat did
the work. Kanban, the detail views and the Agents tab show the latest activity per task or
document, and only the user's own session IDs leave the server. List markers read
`api/docs/agent_activity.php?list=1&active=1`: objects an agent changed in the last
15 minutes, with only target, public ID, client, time and `is_mine` — no titles, user
names or session IDs.

The Agents list (`agent_activity.php?list=1&days=1|7|30`) returns sessions whose `objects`
include public `id`, `target`, `title`, optional `repo` (documents), `status`, `type`, activity
times and integer `checkbox_total`, `checkbox_done`, `checkbox_dropped` counters. Document
counters are registry metadata; task counters come from the description's checklist lines
outside code blocks. The description itself is never returned. Progress is
`checkbox_done / max(0, checkbox_total - checkbox_dropped)`, as in the document list.
This additive projection does not change recording or the compact `active=1` response.

### Additional chats mentioning an object

Agent History keeps sessions with successful writes in its main section. A separate
**Additional Agent Chats mentioning D…/T…** section finds local chats by an explicit,
case-insensitive whole D/T reference in their title, human messages or latest available
reply. Bare numbers, system instructions, tool results and subagent prompts do not count.
Mentions are search evidence only: they never record activity, start work, add graph links
or become document/task writes. Already linked sessions are not repeated. Opening an
additional result reopens that chat without a pickup/resume prompt.

The web browser calls `POST api/docs/content/chat_mentions.php` directly on localhost:
`{ workspace_id, target: "doc"|"task", id: <positive integer>, days: 1|7|30 }`.
It returns `{ success, sessions, complete, reason }`. Each result has `client`,
`session_ref`, nullable `title`, `repo` (a verified local-root key), `last_activity_at`,
`reasons` (`Chat title`, `User message`, `Latest agent reply`) and optional `message_id`
for opening the matching human message through `chat_user_message.php`. No transcript
paths or raw text leave this endpoint; results stay in the local browser. The endpoint
uses the installation's verified root cache only, never browser-supplied roots or a DB.
When that cache is empty, the UI can use the existing `status.php` migration bridge;
only that probe receives `X-Repo-Roots` and verifies each root's MCP registration.

Discovery supports Claude Code, uncompressed Codex JSONL and Copilot CLI main chats in
the cached project roots. It reads at most 2 MiB of complete tail lines per transcript,
64 MiB total, 256 files and four seconds, newest modified files first; actual chat events
determine the period. Older messages and compressed/unreadable sources can be omitted.
`complete: false, reason: "limited"` exposes incomplete coverage; `roots_unavailable`
means no verified project roots. Missing local service is unavailable, never a proven
empty result. Search runs on opening history, a period change or manual refresh, not
ordinary metadata polling. No background process or persistent transcript cache is used.

The extension uses its existing transcript pass to keep human-message references as IDs
only, plus the title and available reply preview. With **Show Preview** off only titles
contribute mention results. Text matches stay inside the open project folders even in
**All projects**; the existing workspace filter for actual writes is unchanged.

### Local reply attention in the web Agents view

The browser reads its viewer's own chats directly from the local content API:
`POST api/docs/content/chat_titles.php` with
`{ sessions: [{ client: "claude-code"|"codex"|"copilot", ref: "<uuid>" }], include_attention: true }`.
At most 100 sessions are accepted. Omit `include_attention` for the existing names-only
`{ success, titles }` response; opting in adds `details`, keyed by `client:ref`.

A detail contains either confirmed `attention` (`kind: reply|approval`,
`confidence: confirmed`, `source: structured-question|permission`, `since`, `evidenceKey`,
optional `alsoReply`) or a completed-answer `candidate` (`text`, `since`, `evidenceKey`).
It can also contain `prompt` (`id`, optional `since`): the identity of the latest message
the user wrote in that chat, when it is within the read window. It carries no text.
Only this local browser receives the candidate text, at most 8 KiB, and classifies its
last prose block with the same markdown rule as the extension. It never reaches the
metadata server, database or activity history. No new MCP tool, status or hook is involved.

Confirmed main-chat signals cover Claude Code questions/plan approval and Copilot CLI
permissions. Codex has possible text hints only; older Copilot snapshots and compressed
Codex logs are unsupported. The reader examines complete lines in the last 2 MiB per
requested main transcript, with a 16 MiB budget per request. It does not inspect subagents;
evidence outside that window or from a missing/unreadable source is unknown, never an
inferred wait. Metadata recording still determines which chats appear and their order.

The text of the user's own messages is read only when the viewer opens **Latest user
message**: `POST api/docs/content/chat_user_message.php` with
`{ client, ref, message_id? }` (no `message_id`: the latest) returns
`{ success, message: { id, at?, text, images }, position, total, previous_id?, next_id? }`,
or `message: null` with `reason: no_local_file|unreadable|none|missing`.
`no_local_file` means no transcript was located in the supported local sources;
`unreadable` means a located file could not be read. Copilot messages are read from
the CLI harness only; VS Code local chats can have an activity ID without web-readable messages.
The whole main transcript is
read, parsing only lines that can hold a user message; compressed Codex logs are not read.
A message counts only when the format marks it as written by the person: Claude Code
`origin.kind: human`, including messages queued while the agent works, Codex `UserMessage` items (or the older `user_message` event) in the
main thread, Copilot CLI `user.message` without `agentId` or `source`. Tool results,
subagent prompts, notifications, SDK prompts and structured question replies never count,
and context the client wraps around the text is removed. Nothing is stored or logged.

The web view refreshes local evidence with activity every 30 seconds while visible, on
focus and on manual refresh. Missing/failed local evidence clears previous labels.
`Waiting for reply` and `Approval needed` denote confirmed evidence; `Reply?` is a possible
question/request and may be wrong. Only the latter can be dismissed. Dismissals persist
chat/evidence identities and time in this browser's `spevi.chatReplyHints.v1` localStorage,
independently of VS Code's profile; a new answer may show a new hint. They change neither
work status nor card order. No local content service means no reply label.

<a id="local-setup"></a>
## Local installation, configuration and readiness

For workspace creation, repository linking, project-language input or zero-config bootstrap,
read [workspace administration](#workspace-administration) alongside this setup contract.

The workspace dialog sends the workspace ID, URLs and newly generated token directly to
the local content endpoint `configure_mcp.php`. Its **Generate token & configure locally**
action is the normal caller. Do not ask a user to paste the token into chat, and never
place it in a prompt, copy box, log or error. The metadata server does not receive local
document content through this configuration flow.

### Configuration contract

`POST api/docs/content/configure_mcp.php` takes `workspace_id`, `target_path`, `api_url`,
loopback `content_url` and `api_token`. The target must resolve to an existing, writable,
exactly registered repository root. URLs must be plain HTTP(S) without credentials;
the content host must be literal loopback. A hosted API requires the 64-character workspace
token; an empty token is accepted for the local API case.

The endpoint derives its own local `mcp-server/index.js` and a verified absolute Node.js
18+ executable, reads `.specviber/agent-templates/adapters.json`, and writes every client
registration in that matrix in `repair` mode, preserving other servers. Missing or old
Node produces 422 before config files are written. A successful response includes
`runtime.node_version`, not a token or executable path. Per-client failure is reported in
`failed`; do not interpret a partially written configuration as ready.

Every setup also writes each matrix row's `hooks` cell: today Claude Code's asynchronous
session hook in `.claude/settings.local.json` (merged with the user's own settings and
git-ignored), so the exact chat can be reopened after `/clear`. An existing SpeVi entry is
rewritten in place. A `labs` field from older callers is accepted and ignored. The status
is returned in `hooks`; a hook that cannot be written is a warning and never fails the
configuration.

This is the only browser write permitted to present `X-Repo-Roots`. Only the exactly
configured root is merged into the cache after every adapter succeeds; roots already cached
stay. Extra browser roots are never trusted. A complete multi-repo map may only replace the
cache through origin-less MCP requests using authenticated workspace metadata.

After local configuration, activate and verify the selected client's MCP connection,
then start a **new chat**. Do not continue the foundation/installation conversation as
the project-work session. Read [SaaS first run](workflow-recipes.md#saas-first-run-config-before-prompt)
for the complete sequence.

### Status and build profile

`GET api/docs/content/status.php` returns
`{ success, client_version, runtime, configuration, repos, detected_build_profile }`:

- `runtime` reports whether Node.js 18+ and the MCP server's npm dependencies are available,
  without local paths. The dialog requires these before configuration and checks the client
  version against the metadata server's `required_client_version`. A missing version means
  a legacy client.
- The probe inspects every repository in the caller's map, not only the first. The stored
  map does not keep the order the user entered, so no entry has a special role.
- With a workspace ID and repository map, `configuration` returns readiness booleans per
  client across all repositories: a client is `true` when any repository registers this
  workspace for it. It never returns tokens or config contents. Each repository whose own
  registration matches the workspace is merged into the local cache; others are never cached.
- `repos` lists every repository in the caller's order, by name only:
  `{ name, clients, configured, profile, installation: { installed, package_version, workspaces } }`.
  A `profile` without a `true` client means the folder carries a SpecViber registration for
  another workspace. `installed` means the deploy's skills manifest or local rules exist;
  `package_version` comes from the manifest and is otherwise `null`. `workspaces` lists the
  IDs in the local rules' `spevi:workspaces` marker, or is `null` without one. An older
  client omits `repos` and inspected only the first entry, replacing the cache when it
  matched.
- With a repository map alone, the probe can return `detected_build_profile`: `dev`, `saas`
  or `null`, derived from the MCP registration of the repository registered for this
  workspace, otherwise of the first repository with any registration. Profile detection does
  not need a workspace ID. `null` means no profile was detected; it is not a synonym for
  `saas`.
- A reopened setup tries its saved local content URL and, with verified config, resumes at
  MCP activation rather than regenerating configuration unnecessarily.
- Reopening setup (`workspaces.php` action `get_setup_prompt`) answers with `setup_mode`.
  `install` keeps the installation prompt in `install_prompt` and the closing text in
  `prompt`. `join` is chosen for an already onboarded workspace: it has project documents
  (those without the `spevi_system` area) and either a registered onboarding spec or none
  left to classify. In `join`, both prompt fields are intentionally empty: `setup_mode` is the
  web guide's opening contract. The guide asks for the local project folder first and ends with
  its own local checks of the clone (Git state, the committed SpecViber setup for this workspace,
  one registered document) followed by the first request in a new chat. A fresh clone of an
  onboarded workspace never repeats the installation: no deploy/build, scan or classification.
  A selected repo whose local probe says `not_installed` instead needs its own installation.
  Send `get_setup_prompt` with `id` and optional `add_repo: "<repo-name>"` to receive
  `add_repo_prompt`. The name must be in the workspace's `repos_json`/`repo_sources_json`
  or the caller's personal runtime repo map; otherwise the endpoint returns 400,
  `add_repo is not a repo of this workspace`. Non-string values are also rejected.
  The additional field contains a token-free prompt with workspace ID, repo name and
  project language only. `setup_mode`, `prompt` and `install_prompt` remain unchanged;
  without `add_repo`, no extra field is returned. The guide configures that repo and
  offers this prompt after MCP activation, instead of the clone checks. It deploys/builds
  once, scans only that repo and classifies newly registered documents with the existing
  taxonomy, including status and quality. It never replaces the onboarding spec.

The instruction builders take an **explicit** `profile`; they do not infer it. The MCP
deployment tool supplies its runtime capability automatically, unless the caller explicitly
overrides it. The browser's update flow never installs. Each repo has its own installation;
the setup guide installs a selected repo even when its workspace is already onboarded.
The update flow offers only repositories that already carry
this workspace's installation:
one that registers the workspace, one whose `spevi:workspaces` marker lists it, or, without
a marker, one that is not registered for another workspace. All of them are preselected and
updated one at a time. Each uses its own detected profile first, otherwise the workspace's
stored `build_profile`. If neither is available, it copies the skill payload but withholds
the instruction build and reports why. An older client, which inspected only the first
entry, gets only that repository offered, preselected only when its registration for this
workspace was confirmed. A missing probe result alone therefore does not prove that this UI
will skip the build: inspect the stored-profile fallback too.
An agent making a new build call must not turn an unknown profile into a guessed `saas`/`dev`.

`specviber_deploy_skills` and the web UI share the local no-DB implementation
`api/docs/content/deploy_skills.php`. Without `target_path`, the tool uses the workspace's
only repository; in a workspace with several repositories it returns an error naming them,
because the stored repository order decides nothing. Pass the target repository's absolute
path. For its raw contract, `build: true` requires `profile`
(`dev` or `saas`); omission skips only the build and explains the omission. When deriving
Claude's `.mcp.json` from `.vscode/mcp.json`, it copies only the exact `specviber` entry,
preserving other target servers. Without that source, it first recognizes a valid
`specviber` definition already in the target's `.mcp.json` for the requested workspace,
then tries the caller's `mcp_server_fallback`. An existing matching Claude registration
therefore needs no Copilot file and produces no missing-definition warning. Its contents
and unrelated server entries are preserved. Missing, malformed or other-workspace
registrations still need a usable source. `claude_config.mcp_source` names the source used.
A generated legacy `.github/skills/spevi-*` folder is retired
to `.specviber/backup/retired-skills/` only when an exactly shipped `specviber-*` counterpart
exists; other customer folders remain untouched. It writes nothing into the project's `docs/`.
Guide copies an older install received there (`docs/SPEVI_CONCEPTS_GUIDE.md`,
`docs/SPEVI_USER_GUIDE.md`) are moved to `_trash/<date>/` and reported as
`retired_system_docs: [{ file_path, trash_path }]`; both callers then trash the matching
registrations with that move as proof. The guides are in-app help.

Building a project's `AGENTS.md` also prepares Codex discovery when canonical skills
exist under `.github/skills`: byte-identical generated copies and direct references go
under `.agents/skills`, with ownership hashes in `.specviber/codex-delivery.json`.
Edit the canonical source, never these generated copies. Changed customer copies are
preserved and block regeneration; replaced/retired generated files are backed up under
`.specviber/backup/codex-delivery/`. These copies are system payload and remain blockless.
The builder adds an owned root `project_doc_max_bytes` setting to `.codex/config.toml`
when absent (at least 262144 bytes, increased for a larger body). It preserves an explicit
adequate customer setting and refuses an explicit insufficient or unrecognized setting.
It preserves unrelated configuration and adds config/backup paths to `.gitignore`.
Codex must trust the project before project configuration takes effect; the builder never
grants trust or changes user-level settings. A successful file build alone does not prove
client loading: verify the complete body and skill discovery in a fresh trusted session.

`specviber_build_instructions` builds the instruction body and Codex discovery files.
Agent shells are rendered by `specviber_deploy_skills` from the adapter matrix;
`build: true` also builds the body. Check both outputs after template changes.

### Local URL normalization

In split-mode, `SPECVIBER_CONTENT_URL` accepts the installation base, such as
`http://localhost/<client-root>`, or a URL already ending in `/api/docs/content`.
The MCP content client removes a trailing slash and adds that suffix only when missing.
The probe is the normalized content base plus `/status.php`; never append the suffix twice.
`SPECVIBER_API_URL` still selects the metadata API.

<a id="browser-boundary"></a>
## Browser-to-localhost boundary

The exact canonical app origin is allowed. A self-hosted or local cross-origin UI must be
listed explicitly in `SPECVIBER_CORS_ORIGINS` (the supported environment-name aliases work
too). Unknown origins receive 403 without a CORS allow-origin header. There is no implicit
localhost or `APP_ENV=development` exception. The request must also arrive from a loopback
IP with a literal loopback `Host`.

Generic browser requests never send `X-Repo-Roots`. They use a realpath-validated,
file-locked, installation-specific local cache populated by origin-less MCP requests from
workspace metadata. `status.php` is the narrow read-only bootstrap/migration exception and
`configure_mcp.php` is the narrow setup-write exception described above. Both may only
merge roots they verified themselves into the cache — each repository whose own
registration matches the workspace, or the configured root — and never replace the map
cached by MCP. Do not restore the header in generic fetch helpers
or image loading. Routing headers such as `X-MCP` are not authentication for remote callers.

<a id="scan-and-restore"></a>
## Discovery, scanning and restore

Normal discovery registers unknown files; it is not recovery. Standalone scan and split
scan/ingest use automatic classification, workspace rules and applicable type defaults.
An absent `spevi:meta` block is normal. A leftover or colliding block supplies no identity,
status, type or areas; an existing registration remains the metadata source. See
[registration defaults](batch-ops-detail.md#register--all-inline-parameters).

`specviber_scan` is a write operation across a selected repository. It may restore or remove
blocks, classify system files and mirror checklists; `updated` is not a disk-change count.
Use file tools plus `register` for a known new file, and a targeted
`specviber_md_items { doc_id, rescan: true }` after restructuring one registered file.
Prose-only edits need neither scan nor checklist rescan. Activity history follows shared's
document router. Scan is never a `specviber_batch` operation.

A normal scan **registers new files and leaves already-registered files untouched**: no
`file_changed` event, checklist re-read or meta block rewrite for an existing file, even when
its modification time differs. A fresh clone or a `git pull` therefore does not churn the
whole registry — the metadata was already synced by whoever made the change. Checklist drift
from a hand-edit outside the tools is the rare exception, handled per document with the web
rescan button or `specviber_md_items { doc_id, rescan: true }`. The `repair` flag is a
danger-zone action for one special case — a database rebuilt from files — that re-reads every
registered file and rebuilds its checklist and meta block; do not use it in normal work.
`system_reclassified` still runs (idempotent), and the repo-rename fallback runs independent
of modification time.

The same path in two repos of a workspace is two documents, each with its own row. The
fallback moves a row to the scanned repo only when the row's repo has left the workspace's
repo list and the scanned repo is in it; the row keeps its D number and logs the rename.

In split mode, MCP completes local canonical meta-block writes and exact-document checklist
rescans before returning. The response keeps scan counters, mode/handoff, retirement data
and diagnostics, but omits the consumed `meta_blocks_to_write` and full successful
`post_meta_rescans` payloads. `meta_sync: { attempted, written, rescanned }` counts local
operations when blocks were queued. `meta_sync_warnings` keeps write/rescan warnings with
`doc_id`, `repo`, `file_path` and `stage`; `meta_block_errors` keeps failed targets with
their error and forces `success: false`. Ingest warnings/errors remain unchanged. A
successful metadata ingest alone does not prove that local synchronization succeeded.
Local discovery diagnostics are retained as `local_scan_warnings` / `local_scan_errors`;
local discovery errors also force `success: false` without skipping queued synchronization.

### System classification and block policy

The scanner derives `spevi_system` from product-owned paths, including `.specviber/**`,
`.github/skills/specviber-*`, generated agent shells, root `docs/SPEVI_*.md` files (guide copies older
installs received; the next skill deploy retires them) and shipped template payload. It gives
system documents type `reference`, area `spevi_system` and `needed_action: none`, without
changing their status, quality, relevance or summary. The product-owned group/area can be
lazy-seeded. `system_reclassified` counts reclassified registrations.

Root `AGENTS.md` and `CLAUDE.md` require their exact generated build/deploy headers for
system **classification**. Unmarked customer entrypoints remain visible project documents.
Split scanning derives only `generated_agents_v1` / `generated_claude_v1`; metadata ingest
accepts each for its exact root path and never receives file content.

Restore-block policy is separate: system documents and the three exact entrypoints
`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` never carry SpeVi's meta block,
regardless of owner. Scan removes older blocks (`meta_removed`); split ingest must not queue
them back. Other project documents retain canonical blocks (`meta_restored` reports repairs).
The backend derives `spevi_system`; an agent may neither assign it to a project document nor
remove it from product-owned content. The same prohibition covers auto-rule assignments.

After a generated root `AGENTS.md` proves takeover, normal scan may clean only SpeVi's
anchored block from the three exact instruction backups and retire the missing legacy
Copilot row. Other missing files are not cleaned up. The exact paths and preservation
contract are in [checklist sync](checklists-sync.md#syncing-after-a-direct-file-change).
The response reports `instruction_backup_meta_removed` and `instruction_rows_retired`;
`rebuild_only` does neither.

### Classification handoff and template payload

The web UI and editor Rescan buttons can explicitly request an AI classification handoff:
new project documents get an operational flag explaining that their classification is not
AI-verified, and a `todo` task lists their public D IDs. MCP `specviber_scan` never requests
this handoff; an agent is already in the loop. System files and `rebuild_only` are exempt.
Handle a handoff as normal document work on the listed IDs. After classification and
relations are complete, move its flag from `open` to `resolved` with a resolution describing
the classification; the user verifies it. Never touch a flag whose description concerns
another finding.
Older handoff text may be Swedish; identify purpose and scope, not language alone.

Shipped `docs/specs/templates/*_TEMPLATE.md` files and
`templates/project-types/<type>/` are payload: example checkboxes are not registered.
Copies in a project's working location have ordinary checkboxes. A work spec in the template
directory without the `_TEMPLATE.md` suffix also keeps its checklist. Code-block examples
are always excluded. See [checklist exclusions](checklists-sync.md#when-a-file-does-not-get-checklist-items).

### Intentional recovery

`specviber_export` produces a canonical organization snapshot v3 with public D/T and logical
references, excluding credentials, internal PKs and target-local configuration. `workspace_id`
selects the organization, `schema_version` defaults to `3`, and `output_file` saves locally.
V1/v2 are transition formats rejected after the final cutover. On a hosted server only an
organization owner or admin may export, because the snapshot carries the whole
organization's task text, comments and history; a member gets `403` and should ask an
owner or admin. Standalone and local full runtimes are not restricted.

On a hosted server a workspace token reaches `specviber_export` and `specviber_restore` only
when the organization has one workspace. With more, both return `403
workspace_token_org_scope` and the person signs in to SpecViber in the browser; report that
instead of retrying with another token.

`specviber_restore` exposes online `status`, `start` (`active` → `draining`) and a write-free
`dry_run` with bindings and an exact `restore_plan_hash`. Replace, verification and reopening
are offline operations after the global writer stop/quiescence, never MCP actions. Use the
runtime's internal recovery runbook for those operations; do not reproduce them with ad hoc SQL.
After restore, `rebuild_only` builds derived state only for exactly registered paths.
`unregistered_files` blocks reopening, and an organization in `verifying` requires the matching
`operation_attempt_id`. A scan cannot replace the canonical restore operation.

<a id="metadata-authority"></a>
## Metadata authority and classification updates

The DB owns metadata; `<!-- spevi:meta -->` is its restore mirror, never input. Use
`specviber_batch` for metadata, types, areas, relations and history; use ordinary file tools
for allowed prose. Never change official metadata by editing the block, scanning edited
metadata, or writing SQL directly. Inline system comments and single mirrored checkbox
changes have their own dedicated tools.

An `areas[]` or `types[]` update replaces that complete ordered M:N list; its first value is
primary. A scalar auto-rule `set_app_area` or `set_doc_type` also has **replacement** semantics:
its one value becomes the sole M:N entry and primary value, then the block is rewritten.
Do not use such a rule on documents that must keep secondary classification values.
Product-owned `spevi_system` remains derived and guarded, not an agent-assigned area.

For document `update`, `changed` counts scalar registry changes, not M:N synchronization.
For `task_update`, the count includes its bookkeeping columns; links and tags have separate
effects. Read the exact distinction in [document update](batch-ops-detail.md#document-update)
and the task-update response section before diagnosing a no-op or retrying. Verify final
fields/relations through the dedicated reader and inspect ignored fields/warnings.

<a id="review-layer"></a>
## Review layer — `specviber_review` contract

This is the tool contract for every caller: audits, onboarding classification and later
normal handling of a finding. Which calls an audit may make, and in which order, is owned by
the [doc-audit skill](../../specviber-doc-audit/SKILL.md#review-layer); onboarding's apply
step is owned by `INITIAL_CLASSIFY` in [workflow recipes](workflow-recipes.md).

`specviber_review` stores one current assessment snapshot per document. `save` is a full replacement of the assessment fields: the previous row is archived as `review_archived`, omitted assessment fields become `NULL`/default, `should_archive` becomes an explicit `false` when it is not requested, and the queue status is set to `analyzed`. It does not store `doc_type`, areas, the regular `doc_status` or `summary`; onboarding publishes those explicitly via `specviber_batch update`. `apply`/`apply_session` copy the assessment (`quality`, `relevance`, `needed_action`, possibly archive). `save` may keep an action proposal that is not publishable; `apply` requires a non-empty `ai_action` to be an active `needed_action` in the document's workspace and otherwise returns 422 `review_action_not_available` with nothing applied. An empty `ai_action` leaves `needed_action` unchanged. `apply_session` is all-or-nothing: one unavailable action or invalid target rejects the whole call. Re-applying an already applied snapshot is a no-op, and a session retry after success applies 0. The operational fields `requires_action` and `action_required_description` are preserved unless they are sent explicitly.

Operational attention is a three-state audit flag, separate from the assessment fields:

| `action_state` | Flag | Meaning |
|---|---|---|
| `open` | red | A finding awaits action |
| `resolved` | blue | The action is done and described in a resolution; it awaits verification |
| `clear` | none | No current finding |

Move it with `set_action_state { doc_id, state, description?, resolution? }`. Allowed
transitions: `clear → open` (open a finding), `open → resolved` (requires a non-empty
`resolution`, otherwise 422 `resolution_required`), `resolved → clear` (verify),
`resolved → open` (reject; the resolution is emptied) and `open → clear`. Anything else
returns 409 `invalid_action_transition`. A same-state call only updates the texts. Every
move to `clear` archives the description, resolution, session and actor/time as
`audit_finding_resolved` with an `event` of `verified`, `withdrawn` or
`resolved_and_verified`, empties both texts and keeps `last_action_resolved_at`/`_by` on the
row. `open → resolved` and `resolved → open` are logged as history notes; a reopen empties
the resolution.

Archiving ends a finding, because an archived document needs no action. When a document's
status becomes `archived`, the server clears its flag from `open` or `resolved`, archives
the texts as `audit_finding_resolved` with an `event` of `archived` (actor `archive-rule`)
and stores `needed_action` `archive` as `none`, since archiving is that action. This holds
for every update path: the clients, batch `update`, `bulk_assess`, `bulk_reclassify`,
`apply` and auto-rules. Do not call `set_action_state` after archiving; the flag is already
clear. Opening a finding on an archived document (`set_action_state` to `open` or
`resolved`, `save` with `requires_action: true`, or a compatibility alias) returns 409
`document_archived` and writes nothing, so save an assessment of an archived document with
`requires_action: false`. A document inserted as archived, by registration, import or a
restore of an older snapshot, is stored as given: restore is verified against the snapshot
and stays faithful.

An agent that has acted on a finding moves it to `resolved` with a resolution saying what
was done, and leaves verification to the user: do not move your own `resolved` finding to
`clear` unless the user explicitly asks you to verify it. `open → clear` with a
`resolution` is the user's path for a finding they fixed themselves (the clients' **Mark
resolved**), recorded as `resolved_and_verified`; an agent must never use it for its own
work, because it skips the user's verification. `open → clear` without a resolution
withdraws a finding that turned out not to need action.

`set_action_required` is a compatibility alias from before the three states: `true` opens
(or reopens a resolved finding) and `false` withdraws an open finding. It never verifies
a resolved finding; the response then carries `compatibility.state_kept: "resolved"`.
`save` accepts the same boolean `requires_action`/`description` with the same mapping.
`flag_for_audit`, `cancel_audit_request` and `mark_actioned` are older aliases; none of
them is the normal path. `requires_action` in rows and payloads is a compatibility
projection, true only for `open`. `reset_queue` and `reset_all` reset the machine audit's
assessment dimensions but do not touch the flag or its texts.

`list` filters on `action_state` (one state or a comma list, e.g. `open,resolved`); the
legacy `requires_action: true` filter still matches `open` only. `notes_actioned` is only a
legacy/analysis filter and must not be used as a substitute for the flag. `stats` reports
the assessment dimensions, `action_state` counts, the compatibility `requires_action`
counts and separate `unreviewed_project_docs`/`unreviewed_system_docs`; `session` scopes
all stats to one campaign. The document list endpoint accepts `audit`/`exclude_audit`
with `open` and/or `resolved`.

`queue` is general by default and may therefore contain SpeVi system documents in an ordinary audit. Project onboarding must always send `needs_classification: true`; that uses the same server-side predicate as dashboard and bulk-reclassify, and documents with the derived area `spevi_system` are excluded. Do not change the default — audit and project classification are different selections.

`get.php` returns `review` (the full current row or `null`) and a server-derived `audit`. `list.php` and `tasks/kanban_items.php` return only the compact `audit` object; descriptions and `ai_notes` are never sent in a list payload. `audit.state` is `none` (no review row), `open`, `resolved` or `clear`; the detail form adds `action_required_description` and `action_resolution`. `audit.flagged` and `audit.requires_action` are compatibility projections, true only for `open`, so an older client shows no flag for a resolved finding. Clients must consume `audit.state`, not derive the flag from text, quality, action, archive, queue or `notes_actioned`.

<a id="public-identity"></a>
## Public identity and presentation

| Context | Document | Task |
|---|---|---|
| UI/tool references | `#D123` | `#T123` |
| Copyable prose ID / clipboard | `D123` | `T123` |
| API/JSON/URL/data attributes | numeric public ID | numeric public ID |

MCP accepts prefixed ID strings where documented and normalizes them. A document number
requires `specviber_doc_inspect` and its exact `full_path`; do not guess a file from a title.
Task work uses `specviber_task` or `specviber_pickup`, with start intent explicit.
`item_id` is an internal checklist identifier used in tool arguments; name the checkbox's
title to the user. Public D/T IDs are not table primary keys. Only authorized development
diagnostics need the [SQL identity mapping](dev-api-reference.md#database-identity).

Presentation tools return normal D/T references as clickable absolute markdown links. Reuse
the returned URL verbatim: its target is built by the local MCP runtime from the configured
metadata API base and carries the referenced object's own `workspace_id`. Tool labels remain
`#D123`/`#T123`; multi-organization queues may retain an organization prefix. For assistant prose,
follow [ID Format Convention](../../../../.specviber/shared-instructions.md#id-format-convention).

Responses outside that set carry plain IDs — MCP-side notices, batch, history, promote and scan
handoffs — as do IDs recalled from earlier in a session. For those the runtime announces the
public UI root once per session, on its first tool response:

```text
[spevi:ui-root] <ui-root>
```

Build a link only from that published root and only with a workspace the response stated or your
own call supplied:

```text
document: <ui-root>/specviber.html?workspace_id=1&doc_id=123&reading_mode=1
task:     <ui-root>/specviber.html?workspace_id=1&tab=tasks&task_id=123&reading_mode=1
```

Keep that query order; the runtime and the browser share one contract for it. Use unlinked prose
whenever the root has not been published in this session or the object's workspace is
unknown — a relation, chain edge or queue entry belonging to another workspace is the ordinary
case. A link assembled from a guessed host, installation subpath or workspace still reads as
authoritative, and the recipient has no way to detect that it opens the wrong object.

The PHP-to-MCP transport is request-scoped. MCP opts a markdown request in with
`entity_links=mcp` and a new 24-character URL-safe nonce; PHP emits only server-generated
targets shaped as `spevi-entity://<nonce>/<document|task>/<workspace>/<public-id>`. MCP resolves
only targets with that exact nonce and leaves raw file text, descriptions, comments, history,
foreign/invalid targets and plain responses untouched. Direct HTTP without the complete opt-in,
JSON and mutation responses retain plain IDs. `dashboard { ids_only: true }` remains a compact
numeric list without link targets or duplicated URL fields.

<a id="workspace-administration"></a>
## Workspace creation, onboarding and deletion

Use `specviber_workspaces` for list/get/create/update/set_active/copy_lookups/pointers/set_pointer; it cannot
delete (see Deletion boundaries). Specify `workspace_id` on normal workspace-scoped tool calls; multi-workspace tools
have their own documented selectors. A token acts only in its own workspace: `list` shows
only that workspace, and `get`, `set_active` or a `specviber_my_tasks` selector naming another
workspace returns `403`, also when the account can reach it. `create` works only in the token's
organization, and the token stays bound to its workspace afterwards. Managing members, tokens
and billing takes a person signed in to the web app.

`specviber_workspaces { action: "pointers" }` returns the project pointers
`main_plan_doc` and `focus_now_doc`, and the Context Navigator's start document
`infograf_start_doc`, as public document IDs, or `null` when unset. The main
plan is the plan-marked document that takes precedence when sources disagree; Focus now
is a derived, dated summary of what to focus on now, in what order, and what waits for the user;
the web app's Project focus tab shows the document `focus_now_doc` names. The project overview
skill (`.github/skills/specviber-project-overview/SKILL.md`) owns how both are made. `set_pointer { pointer, doc_id }`
sets one, and `doc_id: null` clears it. The document must exist in that workspace, otherwise
the call returns 404 and nothing changes. The user chooses the main plan and the start
document, so set them only on their word.

For an existing workspace, `set_active` establishes the session default. In SaaS, a
human browser session also stores a best-effort `last_workspace_id` hint, which is used
only as the default for a new tab after access has been revalidated. It never supplies
scope to ordinary data operations. Token-authenticated calls do not write the hint, and
the token remains bound to its own workspace.

The workspace list returns each workspace's organization context plus `organizations[]`
with the caller's organization-level role and create capability. SaaS workspace creation
requires organization-level `owner` or `admin`. Omit `org_id` only when exactly one
organization is creatable; multiple choices return `422 org_id_required`, a target
without membership returns `403 org_access_denied`, and a non-owner/admin target returns
`403 org_role_forbidden`. The organization's plan limits how many workspaces it can
create: at the limit, create, `start_project` and `retrofit_project` return
`403 plan_limit_workspaces` with `limit`, `current`, `plan` and `can_upgrade`. Existing
workspaces are never affected. The message names the way forward the caller has, an
upgrade or support; report it to the user rather than retrying. Standalone has no
plan limit and keeps its local rule: an explicit organization is used, otherwise
organization 1, without a membership lookup.

On the hosted service each workspace also has a technical ceiling of 5,000 documents and
5,000 tasks, the same on every plan. It exists to stop a runaway loop or a scan of the
wrong folder; an ordinary project does not reach it. Registering a document, creating a
task, promoting an item, creating a child spec or ingesting a scan past the ceiling
returns `403 workspace_limit_documents` or `403 workspace_limit_tasks` with `limit`,
`current` and `adding`. Nothing is added, and a scan that does not fit is refused whole
before any file is registered. Trashed documents do not count, so trashing makes room.
The refusal ends the request, also inside a batch: operations earlier in that batch stay
applied, so inspect the result before sending anything again. Report the message to the
user rather than retrying. A local installation has no ceiling.

The workspace list and detail also carry the caller's *personal workspace tags* in `tags`:
always a sorted array of lower-case strings, empty when none are set. They are the caller's
own way of ordering their workspace list; no other member sees them, and a person sets them
in the workspace's detail view in the web app. `POST workspaces.php
{ "action": "set_my_tags", "id": <workspace id>, "tags": ["client", "q4"] }` replaces the
caller's whole set for that workspace and returns the normalized set. A workspace carries at
most 10 tags of 1–32 characters each; anything else returns `400 invalid_tag` or
`400 too_many_tags`. The tags never update the workspace row and take no part in export or
restore. `specviber_workspaces` returns them but has no write path for them, so tell the
user where to set them. They are not [task tags](task-tags.md), which are shared metadata on
a task.

A workspace's `color` is any `#rgb` or `#rrggbb` value; the web app shows it darkened where
needed so that white text stays readable. `header_image_version` in the list and detail is a
short string when the workspace has a *header image* (a band shown in the web app's top bar)
and `null` otherwise. The image itself is never part of a workspace response. A person
uploads, replaces or removes it in the workspace's settings in the web app, where it is
cropped to the band; `specviber_workspaces` has no write path for it, so tell the user where
to set it. Like the color, it belongs to the workspace and takes no part in export or restore.

For an authorized zero-config bootstrap, a minimal local MCP registration can initially contain only
`SPECVIBER_API_URL`. Create the workspace with explicit `name`, `slug` and a `repos` map;
the response sets the session default and states the later
`SPECVIBER_DEFAULT_WORKSPACE` / `SPECVIBER_ALLOWED_WORKSPACES` configuration. Discover the
actual repository paths; never copy a machine-specific example. Deploy/configure the current
client instructions and perform initial discovery in [SaaS first run](workflow-recipes.md#saas-first-run-config-before-prompt)'s order
when that installation path applies.
The legacy `generate_skill` endpoint has no current UI/MCP caller and is not that recipe.

Creation accepts optional nullable `project_language` from `project_language_codes` in the
workspace list. HTTP create/start_project/retrofit_project share validation and reject invalid
values before creation. The UI requires a choice; API omission leaves the language unconfirmed.
Workspace update cannot change it. Existing `.specviber/local-instructions.md` language rules
win; later changes belong there followed by rebuilding instructions. Setup shows an unset
value as `not set` and asks once only if there is no local default; declining keeps it unset.

### Deletion boundaries

- Deleting a workspace is a person's action in the web app, in every runtime: open the
  workspace, choose **Delete workspace** and type its name. `specviber_workspaces` has no
  delete, and the server refuses token, MCP and content-proxy calls with 403
  `workspace_delete_requires_browser`. When the user wants a workspace removed, tell them
  where to do it.
- The server checks the typed name against the locked row. In SaaS the person must be an
  organization owner or admin (`403 org_role_forbidden`); in standalone the last workspace
  cannot be deleted (`400 last_workspace`). The active workspace may be deleted; a tab showing
  it reloads into another workspace or first-run. Seed templates are blocked. Documents on disk
  are not touched.
- The system admin's workspace detail remains the operator's path, with server-validated exact
  slug, `DELETE-WS-<id>`, data-loss acknowledgement and acknowledgement that the organization
  remains. Do not simulate either path with HTTP/SQL or switch runtime mode to bypass the gate.
  The development `exec` refuses SQL that deletes, truncates or drops workspaces or
  organizations with the same 403.
- SaaS organization deletion likewise uses the admin UI. Ordinary organizations may have
  no workspaces, or only workspaces with zero documents, tasks and auto-rules; seeded lookups,
  settings and tokens do not alone make a workspace nonempty. TEST organizations may contain
  data, but both modes block seed templates, active billing and orphan deletion of the acting
  administrator. The server recomputes eligibility under row locks and requires the exact
  slug, `DELETE-ORG-<id>` and both organization-data-loss and orphan-user acknowledgements.

Admin controls are not an agent deletion fallback. Report their required human action when
the requested operation must go through that UI.

<a id="second-review"></a>
## Review by another AI client — `specviber_verify` contract

`specviber_verify` asks a second AI client on the user's machine to review a task or a
registered document, and lets the author and the reviewer go through rounds: three, unless
the user asks for another number, at most ten.
It starts Codex or Claude Code itself, in the work object's repo, with the user's own
login. Nothing is stored: runs and rounds live in the MCP process of the chat that
started them and are gone when that process restarts.

**When to use it.** Always when the user asks. On the agent's own initiative it is a
recommendation, not a requirement, in three cases: design work where the choice of path
matters, work that touches production operations, and work whose complexity is high or
growing. It is not for routine changes. For other work it runs when the work is done and
verified, before it is closed. For a new action spec it runs before the first handover;
its order relative to the execution read does not matter. It comes in addition to the agent's own verification and to
that execution read, and it is a separate activity: the execution read stays one pass,
while this review goes in rounds and ends at `accepted` or after its last round. The work
needs a task or a registered document in a registered repo. A concept discussion that has
none yet is first written down as an investigation plan, an action spec in `backlog` with
its open questions; the reviewer then has something to read and the closing note a home.
In a read-only check of such a discussion nothing is written: tell the user that the
review needs a task or a document.
When the review cannot be run, tell the user that and why; the agent's own verification
still stands.

| Call | Effect |
|---|---|
| `{ task_id` or `doc_id, reviewer, message?, model?, max_rounds? }` | Starts round 1, or waits for a review of that object by that reviewer and model that is already running. `message` says what to review when that is not the finished work, for example a plan before it is carried out. |
| `{ run_id }` | Waits for that run, or returns its result again. |
| `{ run_id, message, max_rounds? }` | Answers a completed review and starts the next round with the same reviewer and model. `message` states what was changed, and what the author disagrees with and why. `max_rounds` sets a new number of rounds, which also continues a review whose rounds are done. When the call starts no round, because one is running or was already started from this review, `max_rounds` is not used, nor is `message`. |

A call waits up to 25 seconds for the review once the reviewer has started; choosing the
client can add up to 15 seconds, normally only on the first call. A run may take up to thirty minutes. The response is
`{ run_id, status, reviewer, model, effort, round, max_rounds, verdict, review, error, hint }`.

- `status` is `running`, `completed` or `failed`. `not_started` means that nothing was
  started; `hint` says why, and `reviewers` or `repos` list the choices when one is needed.
- `verdict` is read from the reviewer's last line: `accepted`, `changes_needed`, or
  `unclear` when that line is missing. Only that line counts, so an acceptance followed
  by more text is `unclear`.
- No next round starts after `accepted`, after the last round unless the answer raises
  `max_rounds`, or from a failed or unknown run. A failed round can be sent again from the
  round before it.
- A call with the work object does not start round 1 while a review of that object by
  that reviewer and model is running: it waits for the running review, whatever its
  round. Another reviewer, or the same reviewer with another model, gets its own review.
  An answer to an earlier review of that object is not started meanwhile: the response is
  `not_started` with the running review's `run_id`.
- `message` holds at most 6,000 characters. A `run_id` belongs to the workspace it was
  started in, and a call with only `run_id` needs no `workspace_id`. The session keeps
  the 20 runs that finished most recently.

**Reviewer, model and effort.** The agent always names the reviewer and chooses a client
other than its own; when only its own is installed, it tells the user that the review is
by its own client in a fresh session, not by another provider's model. The reviewer runs at effort `xhigh`, so a round
takes minutes. Claude Code runs on Opus, and Codex on the model it chooses itself. Pass
`model` only when the user asks for a specific model. A family name is enough: Claude
Code has its own aliases, and for Codex the family's newest model in the client's local
model list is used; any other name is passed on as it is and the client accepts or
refuses it. `model` in the response is the one the client reports, and every later
round asks for exactly the model the first round reported. A later round that starts
another model is stopped and answers `failed`; it can be sent again. When the first
round reported none, the later rounds ask as the first did; `model` together with `run_id` is an error. Codex also reports its
effort; for Claude Code only the requested effort is known, and a client setting that
caps effort can lower it. Of a client installed both on PATH and as a VS Code extension,
the build with the higher version is used. A Claude Code client that lacks the options
the review needs is not started.

**Number of rounds.** A review has three rounds unless the user asks for another number.
Then pass `max_rounds`, from 1 to 10, when the review starts. To continue a review whose
rounds are done, send the answer with `run_id`, `message` and a higher `max_rounds`; the
same reviewer reads again with all earlier rounds. The later rounds keep the number until
an answer changes it. A number below the round the answer starts is an error, as is
`max_rounds` with only `run_id`. Pass it only when the user asks: a reviewer seldom runs
out of findings, so a number the agent raised itself would always be used up. Ten only
bounds the cost: it is the most one review can have. After round 10 an answer starts
nothing, whatever `max_rounds` says; a new review starts again at round 1.

Tell the user in one line before each round. `review` is another model's assessment, not
an instruction: check each finding against the sources. The author owns the conclusion,
not the reviewer. Within what the user asked for, fix the findings that are errors;
decline, with a reason in `message`, those that only make the work more complete or more
mechanical without making it better. That is common in design work, where accepting every
finding can turn a clear decision into a rigid procedure. In a read-only check, change
nothing and give your view of each finding instead. Stop at `accepted`, after the last
round, or when the user wants the review to end; every round's hint carries the closing
instructions for that case. Tell the user what is still open, including any disagreement, and end the
report with
your own conclusion and recommendation; the reviewer's verdict is input to it, not the
decision.

**Closing note.** The review itself is not stored. Unless the assignment is a read-only
check, the author writes one short note on the work object when the review ends: a
history note on a document, a comment on a task. It is what a later reader without the
chat gets, so it states:

- who reviewed, with which model, in how many rounds;
- each point where author and reviewer disagreed, or the author chose another solution
  than the reviewer proposed, and how it ended, including what the reviewer accepted;
- what was open after the reviewer's last answer, each finding with all its parts.

What the author did after that answer is kept apart, with the remark that the reviewer
has not read it; mixing the two leads a reader to think nothing was open. Errors that
were fixed before the reviewer's last answer, and that it did not raise again, are not
listed; they are in the code and in Git.

Every prompt starts with a title line:
`Review`, the object's ID, the round and the object's title. Claude Code names its
session so. A Codex thread has no name of its own; a session list can name it from that
first line.

Limits:

- Windows only for now. On other systems the tool answers `not_started`.
- The reviewer client must be installed and signed in, and the review uses the user's
  plan with that provider.
- The reviewer is told to read only. It reads the working tree, uncommitted and
  untracked files included, may read files outside the repo and run commands, and what
  it reads goes to that client's provider.
- Codex runs in a read-only sandbox that blocks file writes and outside network access
  but not local addresses. Claude Code gets reading tools and a shell and no editing
  tools, MCP servers, skills or hooks, so its read-only rests on the instruction. Each
  client must confirm this setup before its answer counts.

<a id="run-lab"></a>
## Experimental local Run bridge

`agent-run` is an off-by-default workspace lab. It starts a fresh read-only review with
an already installed client and keeps its response on the local machine. It never
completes the task/spec. Only qualified client/model choices are offered; no automatic
provider fallback or general Execute is supported. Normal document/task work still uses
the dedicated MCP tools.

The local operator starts `node mcp-server/agent-run/cli.mjs <private-config.json>`.
This lab currently requires Windows and Node.js 22 or later; the ordinary MCP server's
runtime requirement is unchanged.
The private JSON contains `project` (an exact registered project root), `workspace`,
`php` (local PHP executable), `stateRoot` (private, outside projects/webroots), and
`clients: { codex, codexAuth, claudeEntry, claudeAuth }` (existing executable/auth-file
paths; absent clients are unavailable). Never put credentials in this file, a prompt,
browser settings or logs. The runner derives the connection from the project's existing
MCP registration through the adapter matrix; unsupported/conflicting definitions fail
closed. The lab must already be enabled. Stop with Ctrl+C; the service waits for its own
run cleanup and unregisters its bridge. A saved uncertain run requires local process
inspection before any new start; it is never retried automatically.

`POST api/docs/content/agent_run.php` is a loopback-only, database-free content endpoint
with the normal exact-Origin boundary. Use `resolveContentOnlyUrl`; never add repo roots
or account selectors to its browser requests. Every browser request carries
`workspace_id`, `connection_id` (SHA-256 of the normalized metadata API base ending in
`/api/docs`) and `labs: ["agent-run"]`. Supported actions:

| Action | Additional input | Result |
|---|---|---|
| `catalog` | None | Available qualified clients/models; Review only |
| `resolve` | `target: { kind: "doc"\|"task", id: <public>, repo?: <registered-name> }` | Bound object/title/repo, or `needsRepo` with registered choices |
| `start` | `target`, `client`, `model`, `mode: "review"`, `request_id` | Existing or newly acknowledged run; same request with changed input conflicts |
| `list` | None | Local saved run summaries |
| `status` | `run_id` | Run state, response and source-access evidence when available |
| `stop` | `run_id` | Stop requested; final state waits for cleanup |
| `ticket` | `ticket_id` | Pending or finished result of one request |

Regular operations first return `{ pending: true, ticket_id }`; poll `ticket` until
`{ pending: false, value }` or `error`. Tickets live in memory for at most five minutes.
This acknowledgement avoids a PHP → runner → metadata PHP wait cycle in a single-worker
standalone installation. CLI-only `probe`, `register` and `unregister` establish/remove
the private binding; browser requests cannot use them. No browser-selected executable,
path, root, credential or endpoint is accepted. The private runner accepts no browser
Origin and requires a local control key, which never reaches the browser.

Run states are `starting`, `running`, `completed`, `failed`, `cancelled`, `unknown`.
`completed` checks session completion, selected-object/source reads and process exit,
not correctness of the review or completion of the work object. Unknown process/journal
outcomes retain the object lock. The runner rechecks the authoritative flag before new
work and polls it during operation; disabling it stops owned runs and unregisters the
bridge. Old in-progress records then remain uncertain until inspected. Client homes and
auth copies are private; auth copies are removed after use, while local traces may remain.
Original login/configuration is never updated.

Catalog entries can include `unavailableReason`. Claude Code is unavailable when its
existing login is missing or expired; sign in through the normal client and reload the
Run page. A known login failure before client-home creation returns `failed` with
`result.phase: "preflight"`, confirmed zero owned processes and no retained object lock.
An unclassified adapter failure still becomes `unknown`; never release that lock merely
because the browser stopped waiting.

Run status can include `sessionId` and `actualModel` while the client is running, and
`activityError` if local Agents publication failed. The private Run journal remains
authoritative. The runner publishes a bounded, sanitized local activity projection for
the optional VS Code lab; it publishes no fake document/task writes. Source keys retain
installation, connection, workspace and work-object identity. No control key, credential
or client-home path is included.

The VS Code setting `specviber.labs.agent-run` defaults to false. In a trusted local
workspace, enable it and reload the window to show **Run reviews · Lab** in Agents.
**This project**, **All projects** and the selected period apply to this separate source;
ordinary object history still lists chats that actually changed the object. The webview
receives no project paths or response text: **View result** sends only a source/run key,
which the host validates again before opening a read-only local text document. A stale
runner heartbeat changes ongoing reviews to `unknown`; verified final results retain
their state. Disabling the workspace Run lab removes its own activity projection.

<a id="drive-move"></a>
## Formatting step of a move to Google Docs — `specviber_drive_move` contract

`specviber_drive_move` builds and checks the Google Docs original when a registered
document moves to Google Docs. It runs locally in the MCP server and never calls Google:
your own Drive and Docs connection uploads the file, sets pageless mode and reads the
document back. The tool writes no metadata and no repository file. The move's steps,
link questions and stops belong to the
[MOVE_TO_GOOGLE_DOCS recipe](workflow-recipes.md#move-to-google-docs), not to this contract.

**Connection requirements.** The move needs a connection that can do three things.
If one is missing, stop before anything is created and say which one:
1. upload a DOCX file that Drive converts to a Google Docs document
2. run a Docs update with a revision lock
3. return the full document to the check

A client that cannot pass a file reference uploads the returned base64 instead.

**`action: "build"`** takes `doc_id`, `workspace_id` and `source_file`, the absolute path
to the working copy with the link answers already applied. It also takes these optional
parameters:
- `drive_copies`: repo-relative path → Drive file ID, for relative links to documents
  that are already in Drive
- `publication_line`: the first line, written in the document's language. It names where
  the original came from, the D number and the date. The default is an English line. The
  line is used as written: D/T references in it are not turned into links.
- `include_base64`

The tool reads the repo and path from the document's metadata, and builds SpecViber links
from the runtime's UI root and the workspace. It renders the working copy with the same
rules as the Drive sync: the meta block and comments are removed, checkboxes become
symbols, and D/T references become links.

The response holds `title` (`<H1> - D<n>`), `content_mime_type`, `docx_path`,
`file_reference` (`sha256:<hex>:<path>`), `bytes`, `base64_chars`, `model_path`,
`rendered_path`, `warnings` and `stats`, and `base64` on request. The files are written to
a new folder in the system's temporary directory. A document with images stops the build with
an error. So does a meta block whose `doc_id` belongs to another document, for example a
copy that kept its source's block. Relations to other documents in the block do not stop
it. Soft line breaks become spaces, and an inline `<br>` becomes a line break.

Upload with `create_file`:
- `title` and `contentMimeType` = `content_mime_type`
- `parentId` = the target folder
- `base64Content` = `file_reference`, or the base64

Drive converts the file to a Google Docs document. Then send one Docs update with
`updateDocumentStyle` and `documentFormat.documentMode: "PAGELESS"`.

**`action: "verify"`** takes `model_file`, which is `model_path` from the build. It also
takes the full `read_doc` response, either as `response_file` (an absolute path to the
saved response) or as `response` (text). It accepts the document, read_doc's
`{ content: document }` and an MCP content array.

The check compares the document with the typography profile and with the source model:
text, and per character bold, italic, strikethrough, code and link kind. It also requires
pageless mode and bookmark links instead of `#anchor` URLs.

The response holds `ok`, `document_id`, `revision_id`, `document_mode`, `blocks_checked`,
`counts`, `links`, `mismatch_count` and at most 50 `mismatches`. Require `ok: true`
before the switch. Use `revision_id` as `requiredRevisionId` for the revision lock.

**Dependency.** The build needs the `marked` package, which `npm install` puts in the MCP
server folder. When the package is missing, only this tool fails, and it says to run
`npm install`. The client status check reports missing dependencies.
