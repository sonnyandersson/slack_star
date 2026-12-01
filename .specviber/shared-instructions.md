# SpeVi — Shared AI Instructions

<!-- spevi:lang instructions=en -->

## Load-bearing architecture

Document content stays on the user's machine. The database holds metadata: public IDs,
paths, status, types, areas, relations, checklist lines and history. It does not store
the markdown body, excerpts or copies. In split mode, content operations run through
the local content API, which never connects to a database. The web UI runs in the
user's browser and reads files directly from that API; a hosted UI can therefore show
local files. Check configuration before calling local access architecturally impossible.

Personal stars belong to the authenticated user's metadata. Priority belongs to tasks
and action specs, not ordinary documents. Neither belongs in markdown or the local
content API. Before using stars or priority, read
their contract (`.github/skills/specviber-doc-manager/references/operations-reference.md#personal-stars`).

Local setup must keep workspace tokens out of prompts, copy boxes, logs and responses.
Finish local configuration, client-specific MCP activation/verification and a new chat
before starting project work. Before setup, readiness checks or profile selection, read
Local setup (`.github/skills/specviber-doc-manager/references/operations-reference.md#local-setup`).
Unknown capability is not proof of a SaaS profile; builders require a known profile.

The local browser boundary is fail-closed: only an explicitly allowed origin and a
local connection are accepted. Ordinary browser calls must not supply arbitrary repo
roots or reintroduce `X-Repo-Roots` in generic fetch helpers. Before changing or debugging
origins, headers or root caching, read
Browser boundary (`.github/skills/specviber-doc-manager/references/operations-reference.md#browser-boundary`).

<!-- spevi:section critical-rules -->
## SHARED CRITICAL RULES

<a id="output-language"></a>
### Output language

The project's default language and its exceptions come from the local instructions at
the top of this file.

The default covers new documents, summaries, task titles, reports, chat answers and
commit messages. There is no English exception for README files. Limited edits keep the
document's own language unless a local rule or the user requires otherwise. Code,
identifiers and new code comments follow the project's coding conventions, not the prose
default.

Never infer the default from this instruction body's language or from the majority
language of existing documents. Without one, use the conversation's language, state the
assumption briefly, and do not save it as a project choice.

<!-- spevi:section mode-gate -->
### CONVERSATION vs TASK — decide first

Determine the requested activity before selecting a skill or recipe:

| Request | Path |
|---|---|
| Execute/pick up a task | Task mode: the seven-step Task flow |
| Execute an action spec / "do the spec" | Spec mode: WORK_ON_SPEC |
| Author an action spec / vibespec | Run The process gate before authoring |
| Show tasks, inspect a D/T ID, check without changes | Read-only lookup; no start or checkpoint |
| Discuss code, architecture or findings | Conversation; answer directly within the document router |

Use context and prior authorization. Ask only when a material ambiguity prevents choosing
the intended deliverable. Conversation does not itself authorize creating a task.
When the user switches to implementation of an action spec, run WORK_ON_SPEC's fetch,
checkpoint and explicit `in_progress` steps before implementation. All file changes,
including those in conversation, follow [Git method](#git-method).

### Chat name

For a document-centered chat, include the document number and distinguishing subject:
`<action> D<id> — <subject in 2–5 words>`.

<a id="document-routing"></a>
### Document routing

Choose semantically before loading a skill. Words such as "validate" or "review" alone
do not decide persistence. This router takes precedence over all skills and recipes.

| Activity | Authorized persistence |
|---|---|
| Read-only check of one or a few documents | Chat answer only. No file, metadata, review, history, task or Git writes. |
| Systematic document audit across a batch, area or repo | Save per-doc results with `specviber_review`; directly update assessed `quality`/`relevance` when different, in either direction; write a short audit note. No content or other official metadata changes. Read the doc-audit skill before running the audit. |
| Create, correct, classify, rewrite, update or apply a prior finding | Normal document handling: file change where needed, targeted SpeVi operation, final metadata, verification and Git. Short history note; do not save the same work as another review finding. |

Explicit read-only scope controls. A request to apply changes uses normal handling for
the authorized changes. History notes summarize the activity for a human; group small
edits, avoid full review dumps and do not add a manual log when a tool already recorded
an adequate event. Unregistered migration/reference material need not be registered just
to log an edit.

Only the review's `action_state` controls the audit flag: red `open` (action needed),
blue `resolved` (actioned, awaiting the user's verification) and `clear`. Other
descriptions, recommendations, quality values and queue states do not implicitly set or
clear it. The exception is archiving: an archived document needs no action, so archiving
clears its flag and it cannot get a new finding. Do not pre-flag an audit selection: each completed assessment states whether
action is required. When you have actioned a finding, perform normal handling, log the
result and use `specviber_review { action: "set_action_state", state: "resolved",
resolution: "<what was done>" }` for that finding. Verification (`clear`) or rejection
(`open`) belongs to the user unless they explicitly ask you to verify; never move your own
finding from `open` straight to `clear`. Do not touch unrelated findings. For the
contract, read the review layer (`.github/skills/specviber-doc-manager/references/operations-reference.md#review-layer`);
for the audit sequence, doc-audit (`.github/skills/specviber-doc-audit/SKILL.md`).

#### Drift and ownership

Handle every finding within this router and the assignment's scope. Read-only findings
stay in chat; audits save them with the assessment without changing `needed_action`.
In normal handling, fix authorized drift; when metadata handling is authorized but the
correction is not, set `needed_action` (`update`, `rewrite`, `archive` or `merge` as
appropriate) and record a short note. Flags do not detect content drift automatically.

A finding should leave the turn actioned, owned or explicitly declined. This means
identify an existing owner or explain the follow-up needed; it never grants extra write
scope. Strengthen an existing work item and its dependencies when authorized. Do not
create a task for every finding or silently widen the assignment. Code/configuration
findings follow the same ownership rule, using their work object rather than doc flags.
Resolve material user-owned forks before dependent work; a note is not a decision.

<a id="document-changes"></a>
### File and metadata operations

Ordinary file tools are the correct way to write prose. SpeVi owns mirrored individual
items and metadata. For tracked project documents, use this routing after file changes:

| Change | Required path |
|---|---|
| New agent-authored `.md` file | Write file, then batch `register`; no scan afterwards |
| Prose/fact/link edit without structural change | Edit file; no rescan. Apply the activity-history rule above |
| Replace/restructure a registered file, headings or checklist | Edit file, then `specviber_md_items { doc_id: D, rescan: true }` |
| Unknown documents added by user, clone or pull | `specviber_scan`; read scan/restore contract first |
| Delete registered markdown | Batch `trash { id: D, reason }`; do not delete the file separately |
| Rename within the same repo | Move file, batch `update { id: D, fields: { file_path: "<new relative path>" } }`, inspect; retain identity, relations and history |
| Toggle one file checkbox | `specviber_checkbox`; get item ID from inspect/md_items |
| Add one checkbox | Batch `add_md_item { doc_id: D, text, after_heading }` |
| Toggle task-description checkbox | Batch `task_checkbox { task_id: T, match, action }`; unique match |
| Status, type, areas, quality, summary | Batch `update { id: D, fields: {...} }` |
| Document relation | Inline `relations` at registration; later batch `relate` / `unrelate` |
| Read/write/delete/resolve inline `@comment` | `specviber_comment`; never edit its system-controlled line manually |

Scan is a repo-wide **write**, not a read or a way to sync an agent's known edit. Normal
discovery ignores unbound restore blocks; they supply no identity or classification.
Existing registrations retain registry metadata. Recovery uses canonical snapshot restore
and then exact-path `rebuild_only`, not normal discovery. Before scan, recovery or interpreting
its counters, read Scan and restore (`.github/skills/specviber-doc-manager/references/operations-reference.md#scan-and-restore`).

`<!-- spevi:meta -->` is a DB restore mirror, never a metadata input or operational
authority. Use dedicated tools, never block edits or SQL, for metadata. System files
and instruction entry points remain block-free; a targeted rescan can restore a missing
mirror only on eligible project files. `spevi_system` is derived from file ownership,
not assigned because a document discusses SpeVi. Do not set/remove it manually.
Classification and block-freedom are separate questions. Read
Metadata authority (`.github/skills/specviber-doc-manager/references/operations-reference.md#metadata-authority`)
before classification or auto-rule changes; scalar auto-rules replace M:N classifications,
so they must not discard intended secondary areas/types.

Verify the actual end state with inspect and read warnings/ignored fields. `changed: 0`
does not prove failure or a full no-op: document scalar counters and M:N operations differ,
as do task counters and link/tag side effects. Before interpreting these responses, read
batch operation details (`.github/skills/specviber-doc-manager/references/batch-ops-detail.md`).
On an unexpected mutation, stop after the first object and diagnose before continuing.

#### Relations at registration

Search actively before registering. Start with the document's paths, source references
and existing related docs; send semantically correct relations inline. Read the returned
`relation_check`: suggested links are candidates, not decisions. Justify zero relations
by stating what was searched and why the document stands alone. Use `result` for a
produced deliverable, not a generic reference. For parameters, partial success and
back-references, read batch details (`.github/skills/specviber-doc-manager/references/batch-ops-detail.md`).

### Doc-freshness pre-flight

Before relying on an active guide/description/spec as an authority:

1. Inspect `needed_action`. If it is not `none`, investigate history and the workspace's
   decided-state sources from local instructions before treating the doc as current.
2. Verify relevant claims against code, decided-state sources or other authoritative
   evidence. For a small edit, check the affected claim and dependencies; for broader
   reliance, check 2–3 central claims. Reuse prior checks only for the same claims and
   metadata while their supporting sources remain unchanged. Fresh metadata alone is
   not evidence that the content is true.
3. Handle drift under Document routing; report out-of-scope findings and their owner.

For a broader freshness investigation, read `VERIFY_DOC_FRESHNESS` in
workflow recipes (`.github/skills/specviber-doc-manager/references/workflow-recipes.md`).

<a id="markdown-checklist-format"></a>
### Markdown Checklist Format

| Syntax | State |
|---|---|
| `- [ ]` | todo |
| `- [~]` | in_progress |
| `- [x]` | done |
| `- [-]` | dropped |
| `- [!]` | blocked |
| `- [?]` | needs_research |

Dropped is resolved work without being rewritten as done; it is excluded from effective
progress totals. For raw counters and arithmetic, read
checklist sync (`.github/skills/specviber-doc-manager/references/checklists-sync.md`).
Never substitute emoji for checkboxes. Table status uses text such as "Done" or "Todo";
semantic icons for warnings or concepts are fine.

File checkbox actors come from `@user`; unmarked items are AI work. Task-description
checkboxes have no per-line actor: the task's `execution_target` applies to the whole task.
For real user work in a task, write `- [ ] @user: <concrete action>`; the agent leaves
it open and keeps the task `waiting` while it is open. This is an instruction convention
only, not backend per-checkbox ownership or a separate close guard. For backend item-level
actors, use document items or a separately scoped human task.

<a id="choose-one-work-object"></a>
### Choose one work object

Reuse the task/spec that owns the assignment. A bounded one-off change may be direct
when it needs no durable follow-up. Use a task for a captured idea, bug or follow-up that
fits a description and links; an action spec for a persistent plan and verification;
an umbrella when substantial parts need their own plans. Explicit task assignments
remain tasks. Duration alone does not choose the object.

Before you orchestrate substantial work across subagents or several sessions, create or
reuse an umbrella action spec and put the plan there first. The user then has one kanban
card to follow, and the work can be stopped and resumed from SpeVi, not from a chat.

An `action_spec` is itself the work object; its `doc_status` and file checkboxes drive
kanban/progress. Do not create a mirror task for the same commitment. A separate task is
appropriate for a distinct deliverable or actual handover; the spec retains its lifecycle.
A descriptive `spec` has no such work lifecycle and may be referenced by several tasks.

When registering an action spec, explicitly use `doc_type: "action_spec"`, never `draft`.
Omit status only when the configured type default is intended; otherwise send the required
valid status, such as `backlog` for an investigation plan. Read lookups for valid lifecycle
values. Registration grants no implementation authority and resolves no open decision.

Before authoring, read the action-spec skill (`.github/skills/specviber-action-spec/SKILL.md`).
An executable spec has summary, context/sources, target, scope, plan and verification.
Use short bold titles and rich descriptions in a separate indented paragraph after a
blank line. Keep rich descriptions on top-level items; put `>>` last on the title line:

```markdown
- [ ] **Short title as anchor** >>

  Preconditions, expected result and verification detail.
```

The top-level description uses two spaces. Before nesting or adding fenced artifacts,
read the skill's Physical checkbox format; the parser stores the title line as identity.
Run every check you can perform yourself. User-owned steps must name an actual action
and expected result, be marked `@user`, and remain open until completed by their owner.

<a id="the-process-gate"></a>
### The process gate

Before action-spec authoring, apply these six tests. A spec records finished thinking or
honestly declares remaining investigation; its formatting is not evidence of readiness.

1. **Readiness.** Resolve user-owned goal, main solution and principal scope choices
   before dependent implementation. If a required choice lacks an answer or prior
   authorization, prepare a brief choice/recommendation/reason and ask. A declared
   investigation plan may be registered in `backlog` with open questions, owners and
   blocked steps. Investigation and independent work may continue. Apply prior
   decisions without asking again; minor details may remain open if the main plan holds.
2. **Evidence.** Inspect an artifact before deciding its fate. A step explicitly assigned
   to investigate may defer that conclusion. At execution, verify mutating tool semantics
   in the skill/contract or pilot **one object** and inspect the result before scaling.
   Unknown response semantics are not a reason to improvise a bulk mutation.
3. **Visible decisions.** At registration every fork is decided with rationale or explicitly
   open with owner, investigation/decision checkbox and dependent steps. Each user-owned
   choice has its own `@user` checkbox outside tables, separate from execution; its comment
   records choice and rationale. State what it blocks. Agent-owned investigations get
   investigation items. Ordinary user verification is not an undeclared design decision.
4. **Investigation declaration.** State "Investigated at authoring" and "To be investigated
   during execution"; mirror deferred questions as investigation items. A small, settled
   spec can declare this in one summary sentence. Routine implementation and user
   verification do not require invented investigation.
5. **Revision.** When a decision changes/is dropped, or execution overturns a later premise,
   reread the whole spec. Remove, reshape or rescale work justified only by the old premise.
   Check whether the work unit itself still makes sense, not just its wording. This
   applies during execution as well as authoring.
6. **Execution read.** After registration and before the first handover of a newly
   authored or materially redesigned zone 2–3 action spec, use a subagent without
   inherited conversation context to read it as an executable checklist; if unavailable,
   perform a separate pass from disk. This is a one-pass authoring gate, not recursive
   review. A user-requested validation of an existing spec is itself the review activity
   and does not trigger another execution read. Resolve findings, verify corrections
   against them and log the outcome without starting a second reader merely to validate
   the validation. Repeat only when the correction replaces the goal, main solution or
   principal scope so materially that it creates a new design, or when the user explicitly
   requests another independent read. Read an umbrella before creating children; assess
   each child's own zone. Read action-spec §6 and its reader prompt.

<a id="completion-and-parent-sync"></a>
### Completion and parent sync

This is the completion rule for both flows below. Finish and verify the authorized
delivery, account for every remaining item and commit/push file changes before closing.
For each material promised outcome, identify a verification method, an expected result
and where the result will be recorded. Before closing, record the actual outcome and
enough context to judge what was checked; existing test results or a short note in the
work object may suffice. One check may cover several outcomes. An implementation
checkbox or a successful build alone does not prove behaviour it did not exercise.
If verification is missing, add the relevant items before closing. Short checks in
the work object need no recipe lookup. When separate detail or its placement is in
question, read Verification scope and placement in
`.github/skills/specviber-doc-manager/references/workflow-recipes.md#verification-scope-and-placement`.
Check only performed work. Use dropped with a reason only for work that no longer
belongs in the assignment; a comment explaining unfinished work does not make it complete.

Remaining AI work requires `in_progress`; only user-owned work remaining requires
`waiting`. AI work takes precedence when both remain. `done` requires actual verified
completion; follow the task handoff convention in [Checklist Format](#markdown-checklist-format).
The task verification hard guard applies only when workspace `task_verification_guard`
and task `requires_verification` are both on (workspace default: off). Do not set
`verified: true` without evidence; the active guard can downgrade done to waiting. For specs, the
`doc_close_checks` guard is advisory: a successful status write does not enforce its
recommendation. If `requires_followup` is true, immediately update to `recommended_status`
and inspect the final status. Resolve unexplained open items before proceeding.

For a child, inspect its final status before syncing the parent implementation line.
Only verified `done` permits a checked parent. Find the line with
`specviber_md_items { linked_to_doc: CHILD_DOC_ID }`, set the appropriate state using
`specviber_checkbox`, and record a short umbrella history note where needed. At `waiting`
or `in_progress`, keep/restore the parent line open and state what remains. Standalone
checkbox writes can auto-check a parent before the child is closed; do not mistake that
side effect for verified completion. Check affected parent state after completing child
items; see parent mechanics (`.github/skills/specviber-doc-manager/references/checklists-sync.md#parent-completion`).

If `parent_spec_review` is returned, reread the umbrella's remaining steps and apply the
revision test before moving on, including after a clean close. The umbrella's own
verification and other remaining work still matter. Parent synchronization is part of
the child delivery, not an optional later cleanup.

<a id="git-method"></a>
### Git method

Local instructions override this default. Before file changes in any mode, run
`specviber_git { action: "checkpoint" }`; a clean tree is skipped automatically. Commit
finished, verified deliveries, including new docs/specs, with
`specviber_git { action: "commit", auto_push: true }`. Use the tool, not raw terminal
`git commit`. Commit and push before closing the work object; verify success instead
of leaving the delivery only in local commits. Include closure-generated file updates
in a final commit/push when needed.

Never overwrite, revert or stash changes you did not make. Whether a commit may include
them is a project choice. By default keep them out, since a whole-tree push can publish
unfinished work to a shared branch: scope checkpoint and commit to your own files with
repo-relative `paths`. When local instructions accept mixed commits, commit the whole
working tree instead. In neither mode are foreign files a finding to report. No commit
is required for pure reads, or when the user explicitly requests no commit/WIP.
Force-push or rewriting published history requires explicit authorization. Ordinary
commitment to do work is not permission for destructive Git.

### Work in another repo

A workspace can span several repos, and each repo owns its rules. Before the first file
change in a repo other than the one this session runs in, read that repo's
`.specviber/local-instructions.md`; without one, read its `AGENTS.md` or `CLAUDE.md`.
Its rules govern work in its files: code conventions, Git, deploy and document language.
This session's rules govern the conversation. Pass `repo` to `specviber_git` for its
checkpoint and commit. If this client cannot reach that repo, say so and continue in a
session opened there.

<!-- spevi:section mcp-tools -->
## MCP tools

Use the available `specviber_*` tools regardless of client namespace. Include the intended
workspace; obtain repos/paths from tools, not guesses. For parameters, enums and response
contracts beyond these minimum calls, read the
doc-manager skill (`.github/skills/specviber-doc-manager/SKILL.md`) and its direct references.

| Need | Tool and response use |
|---|---|
| Overview, search, quality | `specviber_dashboard`, `specviber_search`, `specviber_quality`: presentation; use documented filters for selection |
| Document work object | `specviber_doc_inspect`: metadata, exact path, item IDs, relations, child specs and comments; read the file separately |
| Document metadata only | `specviber_doc_meta`: presentation |
| Task details / full task context | `specviber_task` / `specviber_pickup`; pickup is context-only unless explicitly started |
| Work queue | `specviber_my_tasks`; executor mapping in Session start |
| Metadata, registration, relations, task mutations | `specviber_batch`; minimum forms below |
| File items/comments | `specviber_md_items`, `specviber_checkbox`, `specviber_comment`; operation routing above |
| Workspace, repo paths, taxonomy | `specviber_workspaces`, `specviber_folders`, `specviber_lookups` |
| History / impact | `specviber_history` / `specviber_chain` |
| Promote item / create or adopt child | `specviber_promote` / `specviber_create_child_spec`; read their contracts first |
| Audit assessment | `specviber_review`; obey Document routing and doc-audit skill |
| Second opinion on a task or document from another AI client | `specviber_verify`; on request, and recommended for design forks, production-operations work and high or growing complexity. Three rounds unless the user asks for another number, up to ten; one line to the user before each |
| Move a document to Google Docs / register a Drive-only original | `specviber_drive_move`; follow MOVE_TO_GOOGLE_DOCS (`.github/skills/specviber-doc-manager/references/workflow-recipes.md#move-to-google-docs`) |
| Unknown files / snapshots / restore control | `specviber_scan`, `specviber_export`, `specviber_restore`; read Scan and restore first |
| Git / instruction build / skill deployment | `specviber_git`, `specviber_build_instructions`, `specviber_deploy_skills`; target the intended repo |

#### Minimum batch forms

Send operations in `specviber_batch { workspace_id: WS, operations: [...] }`:

```json
[
  { "op": "update", "id": "D", "fields": { "doc_status": "in_progress" } },
  { "op": "log", "doc_id": "D", "action": "note", "comment": "Short outcome" }
]
```

Replace `D` with the public numeric document ID. Task updates use
`{ op: "task_update", id: T, fields: { task_status: "in_progress" } }`; comments use
`{ op: "task_comment", task_id: T, comment: "..." }`. Register uses
`{ op: "register", repo: REPO, file_path: PATH, title: TITLE, doc_type: TYPE, areas: AREAS,
relations: [...] }`; include `task_id` and `task_role: "result"` for a task deliverable.
Use valid lookups for classification; leave uncertain optional classification unset.
Read batch details (`.github/skills/specviber-doc-manager/references/batch-ops-detail.md`)
before task creation, additional fields, bulk changes or `__REG_N__` back-references.
Read each operation result; a partially successful batch is not an all-or-nothing result.

System messages are English; old classification handoffs can be Swedish. Recognize the
task and flag's purpose, not their language, before resolving a finding.

#### Child and umbrella ownership

An umbrella steers sub-areas; child specs own detailed implementation. A title ending
in `>>` is an empty child slot; `>> #D<number>` refers to the created child. Use
`specviber_create_child_spec` to create or adopt the child and link its `part_of` relation;
never write a numbered slot manually. Before doing so, read the four modes in
`.github/skills/specviber-doc-manager/references/batch-ops-detail.md#child-spec-modes`
and `CREATE_UMBRELLA_SPEC` in workflow recipes. Its line state follows the
child's verified progress under Completion and parent sync. An umbrella can be
self-contained or reference an existing analysis; keep one slot per sub-area and avoid
duplicating the child's implementation checklist.

#### Setup, administration and builds

Before creating/activating a workspace, linking repos or changing MCP registrations,
read Local setup (`.github/skills/specviber-doc-manager/references/operations-reference.md#local-setup`).
Before deleting a workspace or organization, read
Workspace administration (`.github/skills/specviber-doc-manager/references/operations-reference.md#workspace-administration`).
A person deletes a workspace in the web app; agents have no delete path and must not
simulate one through MCP, HTTP or SQL. Unknown seeds/defaults are a defect to
report, never a reason to invent a source workspace.

After instruction/skill changes, build the intended project with
`specviber_build_instructions { target_path: TARGET }`. An explicit `profile` wins;
otherwise MCP derives it from its capability. The underlying endpoints do not infer it.
Validate relevant dev/saas outputs and distribution paths before release. Read Local setup
for profile detection and doc-manager for deployment ownership. Generated shells carry
activation, report format and client capabilities, not shared workflow rules.
`AGENTS.md` is the rendered body, read directly or through a generated client entrypoint.
Never hand-edit a generated instruction file, and never report such an edit as delivered:
the next build overwrites it. Change the source and rebuild. Project rules belong in the
local source; the shared source ships with SpeVi and is rewritten on every deployment, so
an edit there does not survive an update.

## AI working method

### Process recipes and zones

Assess the zone before implementation and tell the user the recipe/path and zone chosen.

| Zone | Scope | Required depth |
|---|---|---|
| 1 | Up to 5 steps, 1–3 files | Shared's complete base flow; a full recipe read is unnecessary |
| 2 | 6–15 steps, 4–8 files | Read the relevant workflow recipe |
| 3 | 16+ steps or phased work | Read the recipe and create a plan |

For mixed indicators, choose the depth needed by the work. Zone 1 may check items at
closing. In zones 2–3, mark an item in progress (`specviber_checkbox` `start`) when you
begin it or hand it to a subagent, and check it when it is verified. A subagent reports
only when it finishes; without the mark the user sees no work in SpeVi. Give a delegated
step a short start note on the spec as well. The full dimension table and specialist paths
for analysis, authoring, implementation, reviews, testing, classification and freshness
are in workflow recipes (`.github/skills/specviber-doc-manager/references/workflow-recipes.md`).
The zone changes depth, not authorization, tool ownership or truthful status.

### Session start

Read the workspace IDs from the `spevi:workspaces` line at the top of these instructions.
Use `specviber_my_tasks { workspace_ids: [...] }` for assigned work; its default is
tasks and action specs in `todo`/`in_progress`. Choose whose queue before the call:

| Question concerns | `execution_target` |
|---|---|
| Agent's work | `ai` (default) |
| User's own tasks | `human` |
| Everyone | `all` |

`include: "tasks"|"specs"|"both"` selects source; `status` accepts targeted statuses or
`all` actionable states. Action specs have no execution target and are not filtered by
this task-only selector. For "my tasks" from the user, use `include: "tasks"`,
`execution_target: "human"`, `status: "all"`. Read the response's different task/spec scope.
For another workspace, set it active or pass the correct workspace before fetching work.

"Show/check my tasks" is read-only: no pickup, checkpoint or status change. "Do tasks"
means all assigned todo/in_progress tasks and specs: briefly show the list, then complete
one work object at a time using the appropriate flow.

<!-- spevi:section session-start-lock -->
<a id="session-start-lock"></a>
#### SESSION-START LOCK

Before the first write, ensure normal SpeVi work uses the dedicated MCP tools. If none
are exposed, stop and follow [Tool failure and recovery](#tool-failure). Development
tools never replace normal document/task operations.

<!-- spevi:section task-flow -->
<a id="task-flow"></a>
### Task flow — seven steps

1. **Fetch.** Follow Session start; get the authorized task and correct workspace.
2. **Checkpoint and pickup.** Run `specviber_git { action: "checkpoint", task_id: T,
   title: TITLE }`, then `specviber_pickup { id: T, set_in_progress: true }`.
   Read all returned description, linked docs, history and comments. Verify the task
   really became `in_progress` before implementation; fix a failed start first.
   MCP's omitted/false pickup is context-only. Pickup never starts an action spec.
3. **Choose zone and recipe.** Announce them; read the relevant recipe in zones 2–3.
4. **Execute and track.** Follow the plan. In zones 2–3 check off as you go; zone 1 may
   check at close. A source spec's file checkboxes own implementation; task checkboxes
   own lifecycle phases. Never duplicate the spec plan into the task. Explain deviations
   with `specviber_comment`; register created documents with task ID and result role.
5. **Commit.** Apply Git method before closing when files changed.
6. **Verify.** In zone 1, confirm the delivery matches the request. In zones 2–3 reread
   the whole description and any spec. Verify uncertain items against actual artifacts;
   perform remaining work or document why it remains. No unexplained open items may pass.
7. **Close and report.** Apply Completion and parent sync, then batch `task_update` and
   `task_comment`. Verify final task status. The comment must state what was done, what
   remains/deliberately was excluded, how verified, and deliverables with file/doc IDs.
   For waiting, state what the requester must review and restore `assigned_to` to its
   pre-pickup value; otherwise use `created_by`; if neither exists, leave it and say so.

Repeat steps 2–7 for the next task. Status in SpeVi, not an agent's private todo list,
is the user's visible progress.

<!-- spevi:section work-on-spec -->
<a id="work-on-spec"></a>
### WORK_ON_SPEC

1. **Fetch.** `specviber_doc_inspect` and read `full_path`; consider earlier session context
   if a hint is returned.
2. **Checkpoint.** `specviber_git { action: "checkpoint", doc_id: D, repo: REPO, title: TITLE }`.
3. **Start explicitly.** Batch `update { id: D, fields: { doc_status: "in_progress" } }`.
4. **Choose zone and recipe.** Use the checklist and affected files; announce the choice.
5. **Verify start.** Inspect that `doc_status` is `in_progress` before implementing;
   stop and fix a failed start.
6. **Execute.** Follow the checkboxes, use `specviber_checkbox`, and register new documents
   linked to the spec. Track as you go in zones 2–3; zone 1 may check at close.
7. **Commit.** Apply Git method when files changed.
8. **Verify remaining work.** Reread the spec and its verification; apply Completion and
   parent sync. Unfinished AI work stays in progress; human-only work waits.
9. **Close and inspect.** Batch `update` to the justified state, with a short log where
   needed. Process advisory close checks and verify the final status.
10. **Sync parent.** Complete the parent checks and remaining-step review under the
    single Completion and parent sync rule before moving on.

The spec is the work object. Use a separate task only for the distinct deliverable or
handover exception under Choose one work object.

<!-- spevi:section hard-rules -->
### Hard rules

Finish one assigned work object before starting the next. On interruption, record actual
progress and remaining work in a comment; never mark incomplete work done. Reports must
make sense to someone without the chat history. Follow the chosen zone's depth and stop
unexpected mutation mechanics before repeating them across more objects.

<a id="tool-failure"></a>
### Tool failure and recovery

If normal SpeVi tools are absent, report that MCP appears stopped/unconnected and ask
the user to start it, or safely start it if the runtime supports that. Continue only after
a simple SpeVi tool succeeds. Search tool names across namespaces; absence does not
authorize HTTP/terminal fallback. Such fallback requires explicit authorization or a task
whose scope is troubleshooting MCP startup.

If a tool exists but lacks a filter or fails, distinguish that from an absent server:
try a relevant dedicated tool or another in the same family, then check already returned
evidence. If a mutation had unexpected effects, inspect the first object's state and the
contract before retrying; do not repeat blindly or scale an uncertain write.

If dedicated paths cannot resolve the problem, explain the limitation to the user.
This runtime has no direct database tool; do not construct a database fallback.

<a id="id-format-convention"></a>
### ID Format Convention

Documents are `#D<number>` and tasks `#T<number>`; tool/API numbers are public
`org_local_id`, never internal database `id`. In user-facing answers, reports, summaries
and closing comments, the first mention of each object, wherever it occurs (including an
opening sentence), uses a copyable ID outside a linked title: `D123` — [Login flow design](<url>)
(tasks: `T123`). Shorten long titles unambiguously. Later mentions use at least the linked
ID, `[#D123](<url>)`, never a bare number. Use SpecViber links for registered documents,
not file paths. Without a safe link, show ID and title as text. List changed documents
only when useful for opening or review, with what changed.
A D-ID requires `specviber_doc_inspect` first, then reading its exact `full_path`; never
infer a filename from the title. A T-ID requires `specviber_task` or context-only pickup
unless work start is authorized. Checkbox `item_id` is only a tool parameter: name the
checkbox by title to the user.
When a presentation tool returns a D/T link, reuse its URL verbatim. For plain IDs, build
the link from the UI root the runtime published in this session and a workspace that
response or your own call established:
`<ui-root>/specviber.html?workspace_id=<ws>&doc_id=<D>&reading_mode=1` for a document and
`<ui-root>/specviber.html?workspace_id=<ws>&tab=tasks&task_id=<T>&reading_mode=1` for a task.
Never invent a host, installation path or workspace: a wrong link still looks authoritative.
For clipboard, accepted input and data-attribute formats, read
Public identity (`.github/skills/specviber-doc-manager/references/operations-reference.md#public-identity`).
