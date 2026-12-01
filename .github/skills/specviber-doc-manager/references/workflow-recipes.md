# Workflow Recipes — Process recipes for SpeVi tasks

> Reference file for `.github/skills/specviber-doc-manager/SKILL.md`
> Version: 1.0 | 2026-03-14

---

## Common rules (all recipes)

Apply [Document routing](../../../../.specviber/shared-instructions.md#document-routing)
and [Choose one work object](../../../../.specviber/shared-instructions.md#choose-one-work-object)
before selecting a recipe. A recipe refines the chosen assignment; it does not create
a task, authorize writes or change read-only work into an audit. Examples containing
`T`, `task_id`, `task_role`, `task_update` or `task_comment` apply only when an existing
task owns the work. Omit those fields/operations for document-only work.

<a id="verification-scope-and-placement"></a>
### Verification scope and placement

Apply shared's Completion and parent sync for outcome coverage and recorded results.
Choose checks proportional to the change and its risks, including relevant failure
paths and regressions. Reuse existing tests and results when they cover the claim.

Keep short verification steps in the owning task or action spec. Put detail in an
existing test suite, a child spec or a separate test document when setup, independent
scenarios, environments or handover would otherwise make the work hard to execute,
track or resume. Link the detail and its results from the owning work object; do not
copy it into a second checklist. Zone and test count alone do not require a new document.

Group checks that share setup, but preserve separate completion states for outcomes
that may independently fail or remain untested. A summary checkbox is useful when it
reconciles distributed results; check it only after those results support the promised
outcomes. A separate summary checkbox or coverage table is not required for a small plan.

These rules apply equally to task-driven work and direct WORK_ON_SPEC. An umbrella
also verifies its overall outcomes; completed children alone do not prove integration.

### Task-status lifecycle

When resuming a UI rescan handoff, use its document ID list and inspect each current
flag before changing it. New generated task/flag text is English; older handoffs may
use Swedish. The language difference alone neither proves completion nor identifies
an unrelated finding as a rescan flag. Keep the normal metadata/relation verification
and the explicit `open → resolved` sequence (with a resolution) in either case.

Start authorized task work with [Task flow](../../../../.specviber/shared-instructions.md#task-flow)
and document-driven action-spec work with [WORK_ON_SPEC](../../../../.specviber/shared-instructions.md#work-on-spec).
These shared flows own checkpoint, explicit start, status verification and sequential
handling. Read-only task inspection does not start work.

**At closing:**

| Situation | task_status | assigned_to |
|-----------|-------------|-------------|
| Everything finished, nothing more needed | `done` | *(keep)* |
| Requires human review | `waiting` | the requester |
| Blocked by an external factor | *(keep `in_progress`)* | *(keep)* |
| Aborted/irrelevant | `cancelled` | *(keep)* |

> Apply [Completion and parent sync](../../../../.specviber/shared-instructions.md#completion-and-parent-sync) before choosing a final status. `waiting` is for remaining human action; it does not conceal unfinished AI work or external blocking.

When a promoted task closes in DB-backed SaaS, `auto_check_md_deferred` means the task
transition succeeded but its source checkbox still requires a local file write. Do not retry
or roll back the task. If a writable local provider is available, complete and verify the source
line through `specviber_checkbox`; otherwise report that represented follow-up explicitly.

### Doc–task linking

If a task produces a document, the register operation **MUST** include `task_id` and `task_role`:
```json
{ "op": "register", ..., "task_id": T, "task_role": "result" }
```

### Classification at registration

The register op **SHOULD** include `areas` and `types` based on the document's subject. Assess the area from the content — not just from the task's metadata. Use `specviber_lookups` if you are unsure about the valid values. If evidence is insufficient, leave optional areas/additional types unclassified instead of inventing a value. A requested action spec must still explicitly use `doc_type: "action_spec"`; the exception does not erase its necessary work type.

Active auto rules run after the scan's first classification. `set_app_area` and
`set_doc_type` mean **replace**: the rule value becomes the only M:N entry and the primary value,
and the restore block is mirrored after the sync for restore-bearing project documents.
`spevi_system` and the three instruction entry points carry no block; a customer-owned entry
point still remains a project document. Secondary areas/types must therefore be expressed via
a normal metadata update, not through a scalar auto rule.

### Relations at registration

Relations are created at registration or never — measure it in the workspace: a doc that lands without relations almost never gets them afterwards. So look **before** you register: file paths and `#D` references in the document's own body text usually point straight at the sources.

```json
{ "op": "register", ..., "relations": [
    { "target_doc_id": 449, "relation_type": "depends_on" },
    { "target_doc_id": 1152, "relation_type": "references" } ] }
```

Inline `relations[]` in register is preferred over separate `relate` ops (one call, no `__REG_N__` dependencies). The response contains `relation_check` — at 0 relations with `suggested` candidates derived from the body text. **Never report a doc as finished with 0 relations without an explicit justification** for why it is standalone.

### Requester

`[requester]` = the person who is to receive the delivery:
1. The `assigned_to` on the task while it was `todo`
2. The `created_by` on the task
3. If unknown: leave it unchanged and write it in the task comment

### Ad hoc tasks

Use [Choose one work object](../../../../.specviber/shared-instructions.md#choose-one-work-object).
The [create-threshold discussion](#the-create-threshold-should-this-become-an-action_spec-at-all)
below explains how persistent context and design choices affect that decision.

### Workspace deletion

Workspace deletion is never an agent action. When the user wants a workspace removed, tell
them to open it in the web app and choose **Delete workspace**; [Workspace administration](operations-reference.md#workspace-administration)
describes what the server enforces. A workspace token, HTTP or direct SQL is not a fallback.

### Organization deletion

A SaaS organization deletion requires the system-admin flow in
[Workspace administration](operations-reference.md#workspace-administration).
Report the required human action when the assignment cannot be completed through the agent's tools.

### Task comment at closing — preserving context

Task comments are **critical** for task-driven work. In a chat session, context builds up organically — but at task closing it disappears. The next session (a correction, a verification, a continuation) has only the task title, the linked docs and the comments to go on.

**Mandatory at `done` or `waiting`** — include it in the closing batch:

| Question | Content |
|-------|----------|
| **What was done?** | Changed files, created docs, modified endpoints |
| **Why this solution?** | A short justification, alternatives considered if relevant |
| **What was NOT done?** | Deliberately left out, known limitations, future improvements |
| **Verification** | How was it tested? Manually/automatically? Known edge cases? |
| **Deliverables** | File names, doc IDs, task links |

If `waiting`: also state *why* and *what the requester is to review*.

**Example:**
```
❌ "Done."
✅ "Added a compact toolbar in kanban embed mode. Changed kanban.css:
    replaced display:none on .kb-toolbar with selective display.
    Polling already correct — no JS change. NOTE: the 12px font-size
    may need adjusting if more buttons are added."
```

> **Rule of thumb:** Write as if the next person has no access to your chat history — because they don't.

### Task close guards (doc-status suggestions)

When a task is closed as `done`, the backend may return `task_close_checks` in the response. It contains:
- `suggested_doc_updates[]` — suggested doc_status changes for the linked documents
- `task_unchecked_count` / `task_total_checkboxes` — unchecked checkboxes in the task's description

**AI agents:** If `task_close_checks` is present in the batch response, review the suggestions. Apply the confirmed changes via separate `update` ops in a new batch. If unsure, mention the suggestions in the task comment and let the requester handle them.

### Git commit after file changes

Apply [Git method](../../../../.specviber/shared-instructions.md#git-method), including
local overrides, checkpoint, verified commit/push and completion before task/spec closing.
Use `specviber_git`; the recipe assigns neither a separate branch policy nor a shell route.

### An action_spec without a task is the default

When a persistent plan is needed, follow the shared work-object rule. Author it with
[`specviber-action-spec`](../../specviber-action-spec/SKILL.md) and execute it with
[WORK_ON_SPEC](../../../../.specviber/shared-instructions.md#work-on-spec).
A separate task is for a distinct deliverable or an actual handover; a user-verification
checkbox alone does not require one.

### SaaS first run: config before prompt

For authorized installation or repair, follow this order:

1. **Check local readiness.** Read [Local setup](operations-reference.md#local-setup)
   for runtime, client version, URL normalization and adapter readiness. Resolve an update
   requirement before configuration. On reopening a ready setup, resume at MCP activation.
2. **Configure locally through the workspace dialog.** Follow the setup contract for all
   client registrations. Keep credentials out of chat and prompts. For cross-origin UI or
   repository-map problems, read [Browser boundary](operations-reference.md#browser-boundary).
3. **Activate and verify MCP in the user's client.** Only after connection succeeds, open
   a new chat and run the token-free installation prompt; do not continue the foundation chat.
4. **Resolve instruction language before the prompt's single deploy/build.** Preserve
   existing local language rules and apply a confirmed workspace choice only where a default
   is missing. For an unset choice, follow [Workspace administration](operations-reference.md#workspace-administration).
   Explain where defaults/exceptions live and that later changes require an instruction rebuild.
5. **Deploy/build, then discover project documents as the installation requires.** Read
   [Local setup](operations-reference.md#local-setup) for profile and client-file preservation,
   and [Scan and restore](operations-reference.md#scan-and-restore) before the initial scan.
   Continue with INITIAL_CLASSIFY when the assignment includes initial classification.

Later skill updates use the same setup contract; they do not repeat first-run onboarding.
A workspace that is already onboarded (reopened setup answers `setup_mode: "join"`) needs no
prompt after step 3 and skips steps 4–5: the setup guide checks the clone itself, and the first
request in a new chat is ordinary project work. A new clone or another machine does not repeat
deploy/build, scan or classification. Read [Local setup](operations-reference.md#local-setup)
for the reopened-setup response. Exception: a new repo in that onboarded workspace gets
the guide's add-repo prompt after configuration and MCP activation. That prompt installs
in the selected repo, scans only it and classifies only its new project documents with
the existing taxonomy. It does not copy or execute an onboarding spec.

### Scan special rule for SpeVi system docs

Before authorized discovery, system-document backfill or instruction-takeover cleanup,
read [Scan and restore](operations-reference.md#scan-and-restore). It owns system-path
classification, block-free entrypoints, allowed cleanup and scan result fields.
Verify the affected registrations and reported counters; do not reinterpret a customer-owned
instruction file as a system document or use a repository scan to sync your own prose edits.

### doc_role behavioral implications

| doc_role | Label | Behavior for the task description | Behavior during the work |
|----------|---------|-------------------------------|---------------------|
| `source` | Input/basis | If the source doc has implementation steps → the task has lifecycle phases, NOT copied steps | Progress is checked off in the spec via `specviber_checkbox` |
| `result` | Produced by the task | The task describes the goal, not the document's content | The document is registered with `task_role: result` |
| `affected` | Affected | The task mentions what is affected; the detailed changes come at implementation time | Updated during the work, logged afterwards |

### Task description template per task_type

| task_type | Has a source spec? | Template |
|-----------|-------------------|------|
| `implement` | Yes (with implementation steps) | Goal + lifecycle phases (verify/implement/test) + a spec reference |
| `implement` | No | Goal + its own checkboxes (a work plan) |
| `investigate` | Yes/No | Goal + the question + scope checkboxes |
| `review` | Yes | Goal + a review checklist |

Task checkboxes and spec checkboxes serve different purposes: the task description owns
lifecycle phases (verify / implement / test), while the spec file owns granular
implementation steps. Never duplicate implementation details that already exist in a
linked spec. A spec-driven task description looks like this:

```
Implement [FEATURE] per [SPEC].

## Sub-tasks
- [ ] Verify the spec
- [ ] Implement (check off the steps in the spec as you go)
- [ ] Test
- [ ] @user: <concrete action>
```

Use [Verification scope and placement](#verification-scope-and-placement) when separate detail or its placement is in question; short checks and results stay in the owning work object.

A standalone task (no source spec) uses Goal + checkboxes as usual — these ARE the work plan.

Include the template's `- [ ] @user: <concrete action>` only for real user work, replacing
the placeholder with an executable action. Follow shared's [Checklist rule](../../../../.specviber/shared-instructions.md#markdown-checklist-format):
the agent leaves it open and keeps the task `waiting` while it is open.
This is an instruction convention only, not backend per-checkbox ownership. Task
checkboxes have no `assigned_actor`; the task's overall `execution_target` still applies.
Document/spec checkboxes do support item-level actors. On promotion via
`specviber_promote`, `assigned_actor: user` maps to the task's `execution_target: human`,
otherwise to `ai`, with the current user as task owner.

### Master plan pattern

Master plans (spec, plan) use `- [ ]` / `- [x]` as an overview of a larger piece of work.
Choose an existing or suitable work object for each commitment; do not create a task for every row automatically. A row can be executed directly or belong to a task or child action spec. When its work is verified complete, update the matching master-plan entry.

**After the task's represented commitment is verified complete:**
1. Check whether the task has linked documents (role `source` or `affected`)
2. If the document has checkboxes → check off the matching entry via `specviber_checkbox`
3. Log the change: `specviber_batch → { "op": "log", "doc_id": D, "action": "updated", "comment": "Checked off: [text]" }`

**Traceability:** Master-plan entry → its actual work object → verified completion → check off the entry. Use child specs for independently planned parts, without inserting mirror tasks.

<a id="recipe-selection"></a>
### Recipe selection

Choose the recipe from the requested activity, the chosen work object and the deliverable.
An action spec is routed directly to WORK_ON_SPEC; it needs no task. For an existing task,
its `task_type` is a compatibility hint that usually points at the same recipe; when the
hint and the actual deliverable disagree, the deliverable decides.

| Deliverable | Recipe | Existing task's `task_type` hint |
|-----------|--------|-------------------|
| Report / investigation | ANALYZE_AND_REPORT | `investigate` |
| Specification | CREATE_IMPL_SPEC | `implement` |
| Umbrella spec with child specs | CREATE_UMBRELLA_SPEC | — |
| Working code | IMPLEMENT_FROM_SPEC | `implement`, `bugfix` |
| Comment replies / an updated document | REVIEW_AND_RESPOND | `review`, `update` |
| Test doc | CREATE_TEST_DOC | `review`, `implement` |
| Batch audit: review + direct quality/relevance | BULK_ASSESS_AREA | `review` |
| Classify everything in a fresh workspace after a scan | INITIAL_CLASSIFY | — |
| Work on an action_spec without a task | WORK_ON_SPEC | *(no task)* |
| Pre-flight: is this doc current before I trust it? | VERIFY_DOC_FRESHNESS | — |
| A document's original moves to Google Docs, or a Drive-only original is registered | MOVE_TO_GOOGLE_DOCS | — |

---

## The operational zone system

### The create threshold: should this become an action_spec at all?

Decide *before* any spec exists — that is, **without** counting md tasks (they only come into existence once the spec has been written). The threshold is **content-based**, not numeric:

**Leans toward a registered action_spec** (the more that apply, the stronger):
- Touches several files or spans several sessions.
- Contains at least one non-trivial design choice that must be locked *before* implementation.
- Produces context that is likely to be revisited (a resumable unit of work).
- Requires human verification of the design before execution.

**Leans toward no spec:** a single file, one session, no design choice to lock → do it directly.

**The middle ground — a disposable lightweight plan:** the task has several steps but is disposable and will not be revisited. Then write a short, **unregistered** plan in the session (chat/todo), not a kanban-tracked action_spec. It does not live in SpeVi and may go obsolete without a trace — the point is to avoid the full cost of a spec for disposable work.

> **Anchor rule:** the design-choice criterion weighs heaviest. "Touches several files" and "requires verification" are *not* enough on their own — always ask "is there a design choice that must be locked *before* implementation?". If the answer is no and the work is disposable → a lightweight plan, not a spec. (Verification *of the delivery* justifies only an @user checkbox, not a spec of its own — it is verification *of the design* that leans toward a spec.)

> The line count below (≤5/6–15/16+) **classifies a spec that already exists** into a zone. It does *not* decide whether a spec is to be created — the create threshold above does that.

Assess the zone early, based on scope. Upgrade the zone if the complexity turns out to be higher.

| Dimension | Zone 1 | Zone 2 | Zone 3 |
|-----------|-------|-------|-------|
| **Sessions** | 1 | 2–3 | 4+ or phased |
| **Deliverable/tracking** | No spec — possibly a disposable plan in the session | One action_spec (kanban-tracked) | Umbrella spec + child specs |
| **Planning** | Direct implementation | Check the spec, estimate the steps | Create/update a plan doc |
| **SpeVi reporting** | Task comment | Task comment per session + check off md tasks | Detailed per phase + @comments |
| **Documentation** | Task status + a log entry if needed | Keep the spec updated; place verification under the common rule | Plan doc + umbrella/child specs; linked verification detail as needed |
| **Spec handling** | Read the spec, implement | Check off md tasks after every step | Check off + @comments on deviations |
| **On interruption** | Comment: "Finished up to X, remaining: Y" | Comment + progress in the spec | Comment + an @comment in the spec/plan |
| **Testing** | Short checks and results in the work object | Inline or linked detail under the common rule | Traceable sub-area and overall checks under the common rule |
| **Sub-agents** | Rarely | When needed | Actively — parallel per phase |

For every zone, use [Verification scope and placement](#verification-scope-and-placement); zone depth does not by itself require a test document.

**From zone to the right recipe:**
- **Zone 1** → no spec (do it directly, or a disposable plan). If a small spec is created anyway → WORK_ON_SPEC.
- **Zone 2** → one action_spec: the task-less default (WORK_ON_SPEC) + CREATE_IMPL_SPEC ("Choosing the doc_type").
- **Zone 3** → umbrella spec + child specs: CREATE_UMBRELLA_SPEC.

> This discussion elaborates the shared work-object rule; it does not override it. `specviber-action-spec` owns the authoring format. Zone 1 uses the self-contained shared flow without needing this reference.

---

## Process: ANALYZE_AND_REPORT

**Trigger:** An investigation/analysis with a report as the deliverable.  
Keywords: "analyze", "investigate X", "write a report", "examine", "map out".  
task_type: `investigate`.

**Input:** A task with a question + any source docs.  
**Output:** A report (.md) registered in SpeVi, linked to the task.

**Steps:**

1. If a task owns the assignment, start it via the shared Task flow; read its linked docs and history.
2. `read_file` → read all the source docs (full_path from pickup)
3. Analyze — for a complex question, use a sub-agent
4. `create_file` → write the report (the doc-writer report template)
   - File name: `docs/reports/[SUBJECT]_INVESTIGATION.md` or `[SUBJECT]_ANALYSIS.md`
5. `specviber_batch` → register + closing:
   ```json
   [
     { "op": "register", "repo": "...", "file_path": "docs/reports/...",
       "doc_type": "report", "doc_status": "completed",
       "areas": ["<subject area>"], "task_id": T, "task_role": "result" },
     { "op": "task_update", "id": T, "task_status": "waiting",
       "assigned_to": "[requester]" },
     { "op": "task_comment", "task_id": T, "comment": "Report done: [file name]" }
   ]
   ```

**Conventions:**
- The report must carry a clear recommendation — not just facts
- If the report leads to a next step (a spec, a plan), mention that in the conclusion

**Zone adaptation:**
- Zone 1: A short report (1–2 pages), direct analysis
- Zone 2: A full report with a comparison of alternatives
- Zone 3: A report + appendix, several sub-agents for parallel tracks

---

## Process: CREATE_IMPL_SPEC

**Trigger:** A requirement/idea → an implementable specification.  
Keywords: "write a spec", "specification", "design".  
task_type: `implement`.

**Input:** A task with source docs (an investigation, a requirements description, an ADR).  
**Output:** A spec (.md) with md tasks, registered, linked.

**Choosing the doc_type:**
- `action_spec` when the document is executable work that is to appear in the kanban and be checked off.
- `spec` when the document is a longer-lived requirements/design spec that is not itself the unit of work.

**Steps:**

1. Start the existing authoring task via the shared Task flow when one owns the assignment; otherwise use the document-authoring path. Fetch the source documents.
2. `read_file` → read all the source docs
3. Design the solution — for a complex design, use a sub-agent
4. `create_file` → write the spec
   - For `action_spec`: follow [`specviber-action-spec`](../../specviber-action-spec/SKILL.md)
   - For `spec`: follow the doc-writer `spec` template
   - File name: `docs/specs/[FEATURE]_SPEC.md`
   - The md tasks must be granularly implementable (each = one code change)
   - Group them under headings (Backend, Frontend, Tests)
5. `specviber_batch` → register and link only; keep the authoring task in progress:
   - For `action_spec`: omit `doc_status` if its configured default is intended, otherwise send the required valid start status
   - For `spec`: normally set `doc_status: "active"`
   ```json
   [
      { "op": "register", "repo": "...", "file_path": "docs/specs/...",
        "doc_type": "<action_spec|spec>",
        "areas": ["<subject area>"], "task_id": T, "task_role": "result" }
   ]
   ```
6. **Only for a newly authored or materially redesigned `action_spec` in zones 2–3:**
   perform one execution read per
   `specviber-action-spec` §6 and the execution-reader prompt in `sub-agent-prompts.md`.
   Use a subagent without inherited conversation context, otherwise a separate author
   pass from disk. An ordinary `spec` and a zone 1 action spec skip test 6.
7. Resolve any findings and verify the result. If headings or checkbox structure
   changed, use `specviber_md_items { doc_id: D, rescan: true }`; no rescan for prose-only
   changes. Log the execution-read outcome only after its findings are resolved.
   Unresolved review findings block handover. Preserve declared open decisions in an
   honest work plan and do not claim that registration authorizes implementation.
   Verifying these corrections closes the same read; do not start a second reader unless
   the corrections create a materially new design or the user explicitly requests one.
8. Commit and push the verified delivery using `specviber_git` per the Git method.
9. Only then hand over the authoring task: `task_update → waiting`, assign it to the
   requester and write the closing task comment, including the file, doc ID, verified
   readiness and execution-read outcome when applicable. Follow the common close rules
   if the assignment is fully complete without human review. Creating the spec does
   not complete its implementation lifecycle.

**Conventions:**
- Include an "Open questions" section if uncertainties remain

**Zone adaptation:**
- Zone 1: A short spec, at most 5 md tasks and 1–3 files
- Zone 2: A full spec with sections, 6–15 md tasks or 4–8 files
- Zone 3: Phased, each phase has its own md tasks, possibly a separate plan doc

---

## Process: IMPLEMENT_FROM_SPEC

**Trigger:** Implementation based on a specification.  
Keywords: "implement X", "code", "build", "fix a bug".  
task_type: `implement`, `bugfix`.

**Input:** A task with a linked spec.  
**Output:** Working code, an updated spec and recorded verification results under the common rule.

> **⚠️ The task description in IMPLEMENT_FROM_SPEC:**
> The spec's md tasks ARE the detailed implementation plan — check them off in the spec as you go.
> The task's checkboxes are *lifecycle phases* (verify/implement/test) — not copied spec steps.
> If the task already has duplicated steps, ignore them and follow the spec.

**Steps:**

1. Start the existing task via the shared Task flow and fetch its linked spec. For direct action-spec work, use WORK_ON_SPEC instead.
2. `read_file` → read the spec in full
3. **Assess the zone** (this classifies a spec that *already exists* — the create decision was made by the create threshold in "The operational zone system" before the spec was written):
   - ≤5 md tasks, 1–3 files → Zone 1
   - 6–15 md tasks, 4–8 files → Zone 2
   - 16+ md tasks OR a phased spec → Zone 3
4. Implement in code per md task or group
5. `specviber_checkbox` → check off md tasks *as you go* (it gives visible progress)
6. Verify under [Verification scope and placement](#verification-scope-and-placement); use CREATE_TEST_DOC or CREATE_USER_TESTPLAN only when separate detail is needed.
7. Close per the common rules — state the zone, verified outcomes, remaining work and where the results are recorded.

**Conventions:**
- Check off md tasks as you go in zones 2–3. Zone 1 may check off at closing under the shared zone rule.
- Read checklist progress as done/effective total: dropped is resolved work and is removed from
  the denominator, but the raw fields `checkbox_total`, `checkbox_done` and `checkbox_dropped`
  never change meaning. Use the derived `checkbox_effective_total`/`checkbox_open`
  when the response contains them; otherwise compute `max(0, total - dropped)` and then
  `max(0, effective_total - done)`.
- If a step deviates from the spec, add an @comment: why, and what was changed
- On interruption: a task comment with the progress + the remaining steps

---

## Process: REVIEW_AND_RESPOND

**Trigger:** Review @comments/feedback, reply/update.  
Keywords: "read the comments", "review the feedback", "reply to", "review comments".  
task_type: `review`, `update`.

**Path:** Normal document activity per the router in `shared-instructions.md`. This is not a document audit and creates no new entries in `specviber_review`.

**Input:** A document with @comments or a feedback instruction.  
**Output:** An updated document, resolved comments.

**Steps:**

1. `specviber_comment { doc_id, action: "read" }` → read all the @comments
2. `read_file` → read the document in full
3. Per comment, decide:
   - **Agree + fix:** Update the doc, resolve the comment
   - **Agree + defer:** An @comment reply with a plan, keep it
   - **Disagree:** An @comment reply with a justification
   - **Question:** An @comment reply with a question
4. Carry it out:
   - `replace_string_in_file` → update the document text
   - `specviber_comment { action: "write" }` → write the reply
   - `specviber_comment { action: "resolve" }` → mark the handled ones
5. `specviber_batch` → log + closing:
   ```json
   [
     { "op": "log", "doc_id": D, "action": "updated",
       "comment": "Handled N @comments: X updated, Y answered, Z resolved" },
     { "op": "task_update", "id": T, "task_status": "done" },
     { "op": "task_comment", "task_id": T, "comment": "Review done" }
   ]
   ```

**Conventions:**
- Always reply to every comment
- Write the reply *before* resolving (the history is preserved)
- If a comment needs durable follow-up, use its existing work owner or choose a task/spec according to the work-object rule. Size alone does not require a new task.
- A user-requested validation of an existing action spec is the review activity, not a
  new authoring cycle. Applying its findings does not trigger an execution read merely
  to validate the validation; verify the corrections against the findings and sources.
  Follow the action-spec skill's materially-new-design exception when it actually applies.
- A short history note must summarize the document change. Do not create an extra manual log entry if a tool you used already wrote a sufficiently clear history event.

---

## Process: CREATE_TEST_DOC

**Trigger:** Separate verification detail is needed under [Verification scope and placement](#verification-scope-and-placement). Reuse existing tests and link their results when sufficient.  
Keywords: "test doc", "test plan", "manual tests".  
task_type: `review`, `implement`.

**Input:** A spec or an implementation to test.  
**Output:** A test doc (.md) with md tasks per test case.

**Steps:**

1. Identify the component under test and the spec. Fetch `specviber_lookups { category: "doc_type" }`; select an active type suited to the test document and a status valid for its configured lifecycle and actual state. Do not assume a `test_doc` category exists.
2. `read_file` → read the spec and/or the code
3. `create_file` → write the test doc (the test-doc template in doc-writer)
   - File name: `docs/tests/TEST_[FEATURE].md`
   - Test cases = md tasks that can be checked off after verification
4. `specviber_batch` → register with the known relation inline:
   ```json
   [
     { "op": "register", "repo": "...", "file_path": "docs/tests/TEST_...",
       "doc_type": "<active type from workspace lookups>", "doc_status": "<valid status for that lifecycle>",
       "areas": ["<subject area>"], "task_id": T, "task_role": "result",
       "relations": [{ "target_doc_id": SPEC_DOC_ID, "relation_type": "depends_on" }] }
   ]
   ```

**Conventions:**
- Test cases must be concrete: a specific input → a specific expected result
- Group them: functional / edge cases / negative
- The test doc is related to the spec via `depends_on`
- Personal client metadata must be verified with at least two user identities, the same public
   number for different entity types when the contract supports it, composition with the other
   filters, and proof that the operation does not mutate a shared `updated_at`, the history or
   local content. For stars, the test must in addition pin strict `starred=1|0`, an idempotent
   boolean write, rollback in the client, the public D/T ID and the metadata API in split mode too.

---

## Process: CREATE_USER_TESTPLAN

**Trigger:** Manual verification needs a separate, resumable handover under [Verification scope and placement](#verification-scope-and-placement), for example because setup or several scenarios would overwhelm the owning spec.
Keywords: "test plan", "verification protocol", "user testing", "manual tests", "user verification".
task_type: `review`, `implement` (often paired with spec creation or IMPLEMENT_FROM_SPEC).

**When NOT to use it:**
- The spec has 1–2 simple verifications — inline in the spec's Verification section is enough
- Existing automated tests cover the claim — link the suite and its results; use CREATE_TEST_DOC only if separate explanatory detail is needed.
- Only endpoint verification with a curl snippet or the like — inline is enough

**Input:** A finished or in-progress action spec with many @user verifications.
**Output:** A test plan document (.md) with runnable scenarios and its own checkable steps, registered and related to the spec. The spec's Verification section is updated to point at the test plan.

**Guiding principle — pedagogical self-sufficiency:**
The test plan must be handable to a person who has basic SpecViber knowledge but has **not** written the spec, has **not** followed the design discussion, and does **not** carry the implementation context in their head. Everything needed to carry out the verification must be in the test plan — file paths, URLs, exact button names, preconditions, cleanup steps, common pitfalls. An agent or developer who opens the test plan must be able to start running it without asking "where do I find X?".

**Steps:**

1. **Identify the scenarios — group the @user verifications by shared setup.** Three verifications that all require "Apache stopped + a new user + 0 workspaces" → ONE scenario, not three. Map the scenarios to spec item IDs.

2. **For every scenario, document it fully:**
   - **Preconditions:** OS config, app state, dependencies on other scenarios that must be run first
   - **Setup:** explicit commands/clicks to put the system into a testable state
   - **Steps:** numbered md checkboxes — the tester checks off one at a time and can pause in between
   - **Expected result per step:** what the user is actually to see (a confirmation string, a UI state, a status color)
   - **Check off in the spec:** list the scenario's spec steps by title (IDs belong in the MCP snippet, not in the prose)
   - **Cleanup:** the reset needed before the next scenario can be run

3. **`create_file` → `docs/specs/TESTPLAN_[SPEC_NAME].md`** (the same folder as the spec — discoverability via the file-name prefix `TESTPLAN_`).

4. **`specviber_batch` → register + relate:**
   ```json
   [
     { "op": "register", "repo": "...", "file_path": "docs/specs/TESTPLAN_[NAME].md",
       "doc_type": "action_spec", "areas": ["<same as the spec>"],
       "task_id": T, "task_role": "result",
       "relations": [{ "target_doc_id": SPEC_ID, "relation_type": "references" }] }
   ]
   ```

   **Important — doc_type: action_spec, NOT plan.** A test plan is a piece of work for the user to carry out — it is to live in the kanban with a task lifecycle (backlog → todo → in_progress → done) just like other action_specs. `doc_type: plan` would give `lifecycle_class: living`, which does not show in the kanban. Omit `doc_status` when its configured type default is intended, or explicitly send `backlog` when the test plan must start in the inbox. The user drags it to "To do" in the kanban when they prioritize running the test.

5. **Update the spec's Verification section** — replace the inline scenarios with a pointer:
   ```markdown
   ## Verification

   Detailed scenarios in [TESTPLAN_X.md](TESTPLAN_X.md). Check off per step there, then
   mark the spec items green below.

   - [ ] @user Scenario A — [short title] → [TESTPLAN_X.md§A](TESTPLAN_X.md#scenario-a)
   - [ ] @user Scenario B — [short title] → [TESTPLAN_X.md§B](TESTPLAN_X.md#scenario-b)
   ```

**Conventions — pedagogical rules for the test plan doc:**

- **Self-contained per scenario.** Every scenario states its starting state and explains the setup, including any required previous scenario. Do not assume the reader remembers earlier work or has seen the spec.
- **Concrete UI elements.** Say `click "Manage SpecViber workspaces" (the gear in the topbar)`, not `open the manager`. Say `click "+ New workspace"`, not `click the create button`.
- **Full paths and URLs.** `http://localhost/<app>/public/register.html` — not `the register page`. A repo-relative path or `full_path` from `specviber_doc_inspect` — not `the client folder`.
- **OS adaptation.** When commands differ between platforms (`net stop Apache2.4` vs `sudo systemctl stop apache2` vs `brew services stop httpd`), give all the relevant ones or tag it as "Windows-specific".
- **The precondition chain, explicitly.** If Scenario B requires that A has been run first, say so. If they are all independent, say that too. On a lateral dependency (Scenario X needs a localStorage flag from Scenario Y), say so.
- **Expected result per step.** Not just the overall result. Every meaningful step gets a confirmation string the user can compare against — *"The button reads 'Done' for about 2.5s, then disappears"*, *"The status box turns orange (`rgba(245,158,11,0.15)`)"*.
- **Pitfalls are documented.** Common sources of error are marked explicitly. Example: *"⚠️ Local dev friction: If you stop Apache, the whole local environment goes down — you cannot even reach the app. Workaround: block `http://localhost/` via the DevTools Network tab."*
- **Cleanup is mandatory.** Every scenario that changes system state (`localStorage`, file state, Apache status) lists reset steps so the next scenario has a known starting point.
- **Item mapping at the end of a scenario.** Name the spec items by title for the reader. Put their actual internal `item_id` values only in an MCP snippet for bulk checking.

**Template for the TESTPLAN doc:**

```markdown
# Test Plan: [Spec title]

<!-- spevi:meta automatic — do not write it manually -->

## Background

Verification protocol for [#DXXX — Spec title](SPEC_X.md).

This test plan can be carried out by any person with basic SpecViber knowledge.
It does not assume that you wrote the spec or followed the design discussion.

## Preconditions (common to all scenarios)

- [Environment config — e.g. APP_MODE=saas in .env]
- [External services — e.g. MailHog running in Docker, port 8025 web UI]
- [A browser with DevTools open on Console + Network]
- [Account/access — an invite code, a test user, etc]

## How you check off

Every scenario has its own step checkboxes in this file — check them off in the order you verify them.
When all the steps in a scenario are green, check off the corresponding spec items in [SPEC_X.md](SPEC_X.md).

Quick snippet for spec items via SpeVi MCP:
\`\`\`
specviber_checkbox { operations: [{ item_id: 42, action: "check" }] }
\`\`\`

## Scenario A — [Title]

**Covers spec items:** [First verification title], [Second verification title]

### Preconditions
- [Specific requirements beyond the common ones]

### Setup
- [Steps to put the system into a testable state]

### Steps
- [ ] @user **[First concrete action]**

  Expected: [exactly what you are to see].

- [ ] @user **[Second concrete action]**

  Expected: [...].

- [ ] @user **[Third concrete action]**

### ⚠️ Pitfalls
- [Common sources of error — if relevant to this scenario]

### Cleanup
- [Reset steps]

### Check off in the spec
\`\`\`
specviber_checkbox { operations: [
    { item_id: 42, action: "check" },
    { item_id: 43, action: "check" }
]}
\`\`\`

---

## Scenario B — [...]
```

**Lifecycle:**
- The test plan is registered with `doc_type: action_spec` (lifecycle_class is set to `task` automatically). Omitted status uses the type's configured default; send `backlog` explicitly when that start state is required.
- The user drags the test plan from the inbox to "To do" (`todo`) in the kanban when they want to run the test.
- Read the test-plan document with `specviber_doc_inspect { id: TEST_PLAN_DOC_ID }`. At authorized start of its action-spec lifecycle, separately use `specviber_batch update { id: TEST_PLAN_DOC_ID, fields: { doc_status: "in_progress" } }` and verify it. The user runs the assigned scenarios and checks off step by step. `specviber_pickup { id: TASK_ID, set_in_progress: true }` starts only a task; a D number must never be passed as a T number.
- Use the shared completion rule: the scenario checkboxes are user-owned via `@user`; remaining user checks keep the plan `waiting`, while any remaining AI work takes precedence as `in_progress`. Verify final `done` only after all required scenarios are complete.
- On a spec revision affecting its tests: assess the test plan under the shared drift rule. Within the authorized scope, update the scenarios or set the appropriate needed action; do not assume a flag appears automatically. Reopen a closed test plan before re-verification.
- The TESTPLAN doc is related to the spec via `references`. The spec automatically gets the corresponding `references_by` relation ← which is shown in `specviber_doc_meta`.

**Related recipes:**
- CREATE_TEST_DOC — for developer-centric tests (a unit/integration/E2E suite). User testing is handled by this recipe; code testing by CREATE_TEST_DOC. They can coexist for the same feature.
- IMPLEMENT_FROM_SPEC and WORK_ON_SPEC — use CREATE_USER_TESTPLAN when manual verification needs a separate handover under the common placement rule.

**A shared TESTPLAN for several overlapping specs:**

When two (or more) specs are closely coupled — typically a parent spec + one or more polish specs that specify polish passes on the same flow — the testing can overlap considerably. In that case: **create ONE shared TESTPLAN instead of one per spec.** Reasons:

- The setup overhead is too large to duplicate (the same APP_MODE, MailHog, browser config)
- Scenarios that naturally pass through several specs' surfaces (e.g. the registration chain → the post-verify view) become artificial to split
- Testers should not have to navigate between several test docs while following one user journey

How:

1. **File name:** `TESTPLAN_<shared-domain>.md` (e.g. `TESTPLAN_MVP_ONBOARDING.md`, not `TESTPLAN_<spec-name>.md`).
2. **Background:** Open with a table of which deliveries from which specs are being verified. Explain why the test plan is shared (overlap).
3. **Relations:** The TESTPLAN gets a `references` relation to BOTH (or all) the specs.
4. **Per scenario:** the "Covers spec items" line lists items from several specs, e.g. *"Covers spec items: #D<spec-a> verification base part + #D<spec-b> item #<id>"*. The "Check off in the specs" snippet checks off in every relevant spec in one MCP call.
5. **The spec side in each spec:** the Verification section points at the same TESTPLAN. The text may mention *"Scenarios that primarily concern <the other spec> live in the shared test plan but are checked off in that spec."* to make the ownership clear.
6. **The closing section in the TESTPLAN:** "When all the scenarios are green" lists the closing snippet for BOTH (or all) specs, not just one.

Rule of thumb for shared vs separate:
- **Separate per spec:** The specs touch different surfaces (e.g. a backend API spec + a UI spec). The tests share no setup.
- **Shared:** A polish spec + a parent spec on the same flow. The setup overhead is naturally shared. The user would otherwise scroll back and forth between test plans.

---

## Process: BULK_ASSESS_AREA

**Trigger:** A systematic quality audit of the assigned area, repo or document selection.
Use [Document routing](../../../../.specviber/shared-instructions.md#document-routing)
first; checking one or a few documents without changes stays read-only.

**Input:** The authorized selection, including any explicit status filter.
**Output:** Per-doc assessments and cross-doc findings using
[`specviber-doc-audit`](../../specviber-doc-audit/SKILL.md)'s persistence sequence.

1. Fetch the selection and metadata with native tools. Match its actual scope; do not
   silently limit an "all documents" assignment to `active` documents.
2. For an area-wide selection, build the audit skill's **Level 2: Area Audit** map:
   read the selected documents, note coverage, and identify overlaps and contradictions
   before finalizing individual assessments. Relations, titles, summaries and prior
   notes guide which cross-document claims need deeper inspection; topical similarity
   alone does not establish replacement.
3. For a large area, compare documents where subjects actually cross, rather than every
   pair. State deliberate coverage limits in the audit note. Repo-wide work instead
   uses the skill's Phase 0 triage and Level 3 flow.
4. Assess each doc using the skill's rubric and relevant code/source evidence. Name any
   document and section that supports a merge/archive recommendation. Genuine replacement
   can justify that recommendation even for a well-written document; do not force it
   from shared topics alone. Record when no actual overlap was found.
5. Use one session name and persist each finished assessment through the skill's
   [Review Layer sequence](../../specviber-doc-audit/SKILL.md#review-layer).
6. Report the assessed selection, findings and limits. Close any owning task/spec via
   the shared lifecycle only after its authorized work is complete.

The audit skill owns its save/update/log procedure and field semantics. Classification
from scratch is the separate INITIAL_CLASSIFY process below, with its own write scope.

---

## Process: INITIAL_CLASSIFY

**Trigger:** Fresh workspace, just-scanned, classify everything from zero.
Keywords: "classify everything", "initial onboarding", "first classification", an action_spec that is an instance of the onboarding template.
task_type: none — run as a spec via `specviber_doc_inspect`, not task-only `specviber_pickup`.

**Definition:** the taxonomy rules in `lookup-taxonomy.md`; the onboarding template in the client distribution.
**Reference:** `lookup-taxonomy.md` for what may be extended.

**Input:** The workspace has been scanned (`specviber_scan` already run). The initial taxonomy is seeded per `lookup-taxonomy.md`.
**Output:** All docs classified (`area`, `doc_type`, `doc_status`, `summary`) via official batch metadata. The review layer's assessment (`quality`, `relevance`, the recommended action/archive) applied separately. Cross-doc relations created. A report doc in `docs/reports/`.

**Prerequisites (Phase 0 — pre-flight):**
- The `area_group` set confirmed with the user
- `app_area` values seeded
- Any extensions of `doc_type`/`task_type`/`needed_action` seeded
- If anything is missing: STOP and seed the taxonomy per `lookup-taxonomy.md` first. Never patch the taxonomy mid-recipe.

**Steps (5 phases, run as checkboxes in the onboarding template):**

### Phase A — Sampling (context, not a taxonomy proposal)

```
specviber_dashboard { workspace_id, ids_only: true }
→ exclude SpeVi system payload; read all project docs if there are at most ten, otherwise pick 5–10 representative project docs (largest, newest, README-like, high inbound refs)
→ read_file for each
→ purpose: build a mental model of the project ahead of classification
```

For a new project, zero existing project documents is valid. Separate the customer's
starting documents from SpeVi system payload and the onboarding's newly created spec/report.
With no starting documents, record the empty inventory and drop only the missing sampling
step with a reason. Use available project context to propose retaining or minimally adapting
the already seeded taxonomy; without enough domain context, retain the base and say so.
Write the proposal under the template's existing `@user` review row and wait for approval
before changing taxonomy. Never invent document findings or create documents to fill a sample.
Keep matching seeded values without duplicate additions. The onboarding's own registered
deliverables still need classification under the approved taxonomy. Skip only document
batches or relation operations without input, with a reason; retain approval and Phase E's
final check after registering the classified report. Do not call `apply_session` for a
session that has no reviewed documents.

No `specviber_review save` here — the sampling is only for the agent's own context.

### Phase B — Pre-flight check

```
specviber_lookups { action: "list", category: "app_area" }
specviber_lookups { action: "list", category: "area_group" }
specviber_lookups { action: "vocabulary" }
→ verify that the seeded set matches what the user confirmed at the taxonomy seeding
→ on a mismatch: stop, escalate to the user
```

When the proposal contains new or changed icons: pick the emoji key from `vocabulary` by meaning, avoid sibling duplicates when a suitable free icon exists, and let an area inherit the group icon when none of its own fits. A safe unknown emoji is allowed, but it must be a deliberate fallback choice.

### Phase C — Per-doc classification (queue-driven)

```
// Per batch (~20 docs). The batch lines are created in the onboarding template with exactly
// add_md_item { after_heading: "Classification batches" } — the whole heading string, no abbreviation (the literal must match the shipped onboarding template):
specviber_review { action: "queue", workspace_id, limit: 20, needs_classification: true }
→ project onboarding chooses the filter explicitly; derived `spevi_system` is not to be reclassified

// Per doc:
read_file
→ assign doc_type (locked-core or a seeded extension; Level 2b per lookup-taxonomy.md)
→ assign app_area from the seeded values (Level 3)
→ assign doc_status (locked: not_assessed/draft/active/completed/outdated/archived/backlog/todo/in_progress/waiting/done)
   default rules:
   - action_spec → backlog (unless clearly finished)
   - decision → active or draft
   - report/log → completed (one-time)
   - unclear → not_assessed
→ write a 1–3 sentence summary in the project language
→ note the cross-doc refs in the text

specviber_review { action: "save", doc_id, quality, relevance, ai_action, priority,
               notes: "summary + synopsis + any don't-fit reason", session: "<onboarding-session-label>" }

// Review save does NOT store the classification fields above. Publish them explicitly,
// preferably as one batch per ~20 docs:
specviber_batch { operations: [
  { op: "update", id: D, fields: {
      doc_type: "<chosen type>", areas: ["<chosen area>"],
      doc_status: "<chosen status>", summary: "<1–3 sentences>" } },
  ...
]}
```

**Don't-fit handling per the mid-run extension flow in `lookup-taxonomy.md`:**
- An empty field + explanatory notes when a value is missing
- Never a silent fallback to `general` or another wrong-but-close value
- Never a silent `specviber_lookups action=add` mid-batch

### Phase C.2 — Mid-run extension (if don't-fits accumulate)

```
// At ~30 deferred, or at the end of Phase C:
→ cluster the don't-fits by theme
→ present a combined extension proposal to the user (one gate, not 30)
→ wait for the @user confirmation
→ specviber_lookups { action: "add", category, value, ... } per approved value
   (FK order: area_group before app_area)
→ run Phase C on exactly the deferred subset (filter the review list on the missing fields)
→ loop if a second wave of don't-fits shows up (rare)
```

### Phase D — Apply + relations + cleanup

```
specviber_review { action: "apply_session", workspace_id, session: "<label>" }
→ copies the review layer's assessment fields (quality, relevance, needed_action and any archive) to docs_registry
→ all-or-nothing: an ai_action that is not an active needed_action rejects the whole session (422 review_action_not_available);
  save a corrected review (a lookup change needs its own decision), then run it again — a retry after success applies 0
→ doc_type, areas, the ordinary doc_status and summary are already published explicitly in Phase C

// Cross-doc refs collected in Phase C → relations:
specviber_batch { operations: [
  { op: "relate", source_doc_id: A, target_doc_id: B, relation_type: "references" },
  ...
]}
// relation_type only from the locked set: supersedes/depends_on/overlaps/part_of/references/conflicts/result
// The zero check is NOT run here — it comes last in Phase E, after the report has been registered.
```

### Phase E — Reflect + report

```
specviber_review { action: "stats", workspace_id, session: "<label>" }
→ use `unreviewed_project_docs` for onboarding; `unreviewed_system_docs` is reported separately
→ write docs/reports/INITIAL_CLASSIFICATION_<date>.md with:
  - The number of docs classified per area / doc_type
  - Taxonomy extensions added during the run (a rationale per cluster)
  - Remaining don't-fits the user chose not to extend for
  - Clusters of overlapping docs that may deserve a merge task
// The report is registered COMPLETELY classified — otherwise it becomes the next gap itself:
specviber_batch { op: "register", file_path: "docs/reports/...", repo, doc_type: "report", doc_status: "completed",
              areas: ["doc_management"], quality: "B", relevance: "medium", needed_action: "none", summary: "...",
              relations: [{ target_doc_id: <orchestrator_spec_id>, relation_type: "result" }] }

// Final pass — last, after the report:
specviber_dashboard { workspace_id, ids_only: true, needs_classification: true }
→ an empty array is required for completed classification, together with completed work and final user approval.
→ if gaps remain: record document IDs, missing fields and declined additions; perform available AI follow-up and keep that work open.
→ if only the user can resolve a gap, add a separate @user decision row with concrete options and what it blocks, and set waiting.
→ drop only work actually removed by the decision. Declining a category does not complete classification; not_assessed does not empty the queue.
→ do not repeat the same check without changed input. A small project may have a short report with the same decisions and checks; there is no quota for category additions.
```

**Conventions:**
- One session label per run (`onboarding-<date>`) — it makes `apply_session` safe
- Resume: if interrupted, `specviber_doc_inspect { id }` on the orchestrator spec → read `full_path` and continue at the next unchecked checkbox
- Never assign a fully-locked value (Level 2a per lookup-taxonomy.md) outside the locked set — stop instead
- @user gates accept a chat answer: write the decision material under the row before asking, record the answer and check it with `specviber_checkbox`. Checking in the UI is an alternative. Only user-owned work remaining requires `waiting`; remaining AI work takes precedence as `in_progress`.

**Related:**
- `lookup-taxonomy.md` — what may be extended, an action matrix per level
- `metadata-values.md` — the exact enum values per category
- `BULK_ASSESS_AREA` above — for **recurring** quality assessment of already-classified docs (a different use case)

---

## Process: ORGANIZATION_SNAPSHOT_RESTORE_V3

**Trigger:** An authorized technical organization backup or metadata recovery.
**Input:** An existing organization and, for recovery, a canonical schema v3 snapshot.
**Output:** A snapshot file, or a verified reopened organization with an unchanged target shell.

Read [Scan and restore](operations-reference.md#scan-and-restore) for the tool contract
and recovery boundaries, then follow the runtime's version-matched internal recovery runbook.

1. **Backup:** Select the organization through a workspace, export its canonical snapshot
   to a protected local file, and preserve the snapshot hash and field manifest version.
2. **Online preparation:** Inspect status, start one attempt and perform its write-free dry
   run with the snapshot and explicit bindings. Review the resulting plan hash.
3. **Offline execution:** Hand over to the operator runbook for writer quiescence, atomic
   replacement, technical verification and reopening. Ordinary MCP/API mutations do not
   perform these phases. Preserve any operator journal according to that runbook.
4. **Verification:** Rebuild derived state only for registered paths with the matching
   attempt. Unregistered files block reopening. Restore writers only after the offline
   verification receipt, then smoke-test the reopened installation.

A failed attempt remains in maintenance until the recovery procedure resolves it;
a timeout, ordinary scan or ad hoc SQL is not a substitute.

<a id="move-to-google-docs"></a>
## Process: MOVE_TO_GOOGLE_DOCS

**Trigger:** The user asks to move a registered document's original to Google Docs, or to
make a document that exists only in Google Docs or Drive known in the project.
**Input:** A registered document (case 1) or a Google Docs or Drive link (case 2), and the
user's answers to the link and folder questions.
**Output:** The original in Google Docs. In the repo, a pointer file at the same path keeps
the D-ID, relations, task links and history. `source_url` is set, so presentation
responses say where the original is. Inbound links are handled, and there is a commit and
a note.

Read the [Drive move contract](operations-reference.md#drive-move) for the tool's
parameters and responses. This recipe owns the steps, the link questions and the stops.
`source_url` accepts Google Docs and Drive addresses; see
[document update](batch-ops-detail.md#document-update).

### Case 1: move a local original

1. **Requirements and stops.** Your Drive and Docs connection must do the three things
   the contract lists:
   - upload a DOCX file that Drive converts to Google Docs
   - run a Docs update with a revision lock
   - give the check the full `read_doc` response

   It can be your client's own connection or a server that another client also uses. If a
   capability is missing, stop and say which one. Also stop with a reason, before
   anything is created, when any of the following applies:
   - the document is an action spec
   - it already has `source_url`, so it has been moved
   - it has active checkboxes: todo, in_progress, blocked or needs_research in
     `specviber_md_items`
   - it has unresolved inline comments (`specviber_comment`)
   - it has images
   - a sync that publishes documents to Drive lists it, for example in a register that
     `.drive-sync/config.json` in the repo root names
2. **Links.** Inventory the document's links and D/T references. Also inventory inbound
   links from other documents in the repo, by searching for the file name. A reader in
   Google Docs cannot reach the repo, so every link must lead somewhere that reader can
   open; otherwise it becomes text. The defaults:

   | Link | Default |
   |---|---|
   | Web address | Keep it. |
   | Anchor within the document (`#section`) | A bookmark link to the heading. The build makes it. The user may choose text instead. |
   | Document or file already in Drive | A link to the Drive file through `drive_copies` in the build. Find targets among documents with `source_url`, among links the user gives, and with your connection's search. A section anchor is dropped, so the link opens the start of the document. |
   | Document or file only in the repo | The link text stays, followed by the path in parentheses, without a link. |
   | Relative link to a file that exists neither in the repo nor in Drive | Text, as for a file only in the repo. Mention the missing target in the questions. |
   | Link outside the repo | Text. |
   | D/T reference | A SpecViber link when the readers have access to the workspace. Otherwise text: write `D<n>` without `#` in the working copy. |
   | Image | Stop (step 1). |
   | Inbound link | It works unchanged, because the path remains and the pointer links to the original. |

   For a target that is only in the repo, the user may instead choose to:
   - move or upload the target first
   - use a SpecViber link to its D-ID, when the readers have access to the workspace
   - use another address
   - remove the link

   A target with a published copy at a public address can link there. Its anchor can
   stay when that page uses the same heading rule.

   The user may want an inbound link to go straight to Google Docs. Then fix it in step 7
   and restore it on revert.

   Ask only what the defaults do not decide:
   - targets that are only in the repo
   - D/T references, when it is unclear whether the readers can open SpecViber
   - inbound links

   Ask all of it in one round in the chat, together with step 3. Log the decisions as a
   note on the document.
3. **Target folder and audience.** Ask which folder the document goes in and who will
   read it. Confirm the access the document inherits from the folder.
4. **Build.** Apply the answers to a working copy of the source, for example text instead
   of a reference, another URL or a kept anchor. Keep the working copy outside the repo,
   for example in the system's temporary directory, so that it is never committed. Then run
   `specviber_drive_move { action: "build", workspace_id, doc_id, source_file, drive_copies, publication_line }`.
   - `source_file` is the absolute path of the working copy.
   - `drive_copies` maps repo-relative paths to Drive file IDs, for relative links to
     documents that already have `source_url`.
   - `publication_line` is written in the document's language. It says where the original
     moved from, the D number and the date.

   The build stops on images.
5. **Create.** Call `create_file` with these values:
   - `title` and `contentMimeType` = `content_mime_type` from the build
   - `parentId` = the target folder
   - `base64Content` = `file_reference`

   A client that cannot fill in file references builds with `include_base64: true` and
   sends `base64` instead. Keep the file ID.
6. **Format and check.**
   1. Set pageless mode with one `update_doc`: `updateDocumentStyle` with
      `documentFormat.documentMode: "PAGELESS"`.
   2. Read the document with `read_doc`.
   3. Run `specviber_drive_move { action: "verify", model_file }` with the response.
      `model_file` is `model_path` from the build.
   4. Require `ok: true` and keep `revision_id`.

   When `ok` is false, do not switch. Read the mismatches:
   - **The working copy can fix them:** check `canTrash` and trash the failed upload, so
     that a restart search finds only one copy. Then build, upload and check again.
   - **They point at the tool:** stop and report them with the document and the first
     mismatches.

   Where the steps run:
   - **In the main agent,** when your client saves large tool results to a file. Claude
     Code does. It can report a saved result as an error that names the file ("exceeds
     maximum allowed tokens … saved to <path>"). Pass that path as `response_file`.
   - **In a subagent,** for the read and the check, when your client keeps the response in
     the context. The response then does not stay in the main context.
   - **Passing the response as `response` text** costs its size once more and is untested
     for large documents.
   - **Stop before the switch** when the response can be neither saved nor passed whole.
     The connection then lacks the third capability.
7. **Switch.**
   1. Check the revision with an empty `update_doc`: `replaceAllText` on a text that does
      not exist, with `writeControl.requiredRevisionId` = the kept `revision_id`. If the
      call is rejected, the document has changed since the check, and the move pauses.
      An accepted empty call also creates a revision. To check again, use the
      `requiredRevisionId` that its response gives.
   2. Write the pointer file from the template below.
   3. Set `source_url` with a batch `update`.
   4. Fix inbound links per the answers.
   5. Run `specviber_md_items { doc_id, rescan: true }`.
   6. Commit with `specviber_git`.
   7. Log a note with the link and the SHA of the commit before the switch.
8. **Revert.**
   1. Get the SHA from the move's note or from `specviber_git log`.
   2. Read the earlier content with `git show <sha>:<path>`, for the pointer file and for
      files whose inbound links were fixed.
   3. Write the content back, set `source_url` to `null`, run a targeted rescan and
      commit with `specviber_git`.
   4. Log a short note that the move was reverted, with the commit.

   The Google Docs document may stay.
9. **Restart.** When it is unclear whether the document was created, search the target
   folder with `search_files` for `title contains ' - D<n>'`, created after the move
   started. Keep only results whose title ends with ` - D<n>`. Reuse a single hit, and ask
   the user when there are several.

### Case 2: a document that exists only in Drive

1. Write a pointer file at a path the user agrees to. Its title is the document's own
   heading, without a D number or other suffix from the Drive title.
2. Register it with a batch `register`.
3. Set `source_url` with `update`.
4. Check the hint with `specviber_doc_inspect`.
5. Commit with `specviber_git` and log a short note with the link.

### Pointer file

Write the pointer in the document's language; the template below is English. When the file
has a `spevi:meta` block, keep it under the heading.

```markdown
# <Title>

> **The original is in Google Docs:** [<Title>](<source_url>)
> This file is a pointer. Read and edit the original.

<Summary in 1–3 sentences.>
```

## Process: WORK_ON_SPEC

**Trigger:** Authorized work directly on an `action_spec`, without a mirror task.
**Input:** The document ID and its checkbox plan.
**Output:** Verified progress, delivered files and an honest final or continuing status.

Follow [WORK_ON_SPEC](../../../../.specviber/shared-instructions.md#work-on-spec) in the
shared instructions. It owns the complete start, checkpoint, implementation, verification
and closing sequence. Use [Completion and parent sync](../../../../.specviber/shared-instructions.md#completion-and-parent-sync)
for close responses and a child spec's parent commitment.
Use [Verification scope and placement](#verification-scope-and-placement), with the same requirements as task-driven implementation.

The kanban progress belongs to the spec's own checkboxes. A distinct deliverable or
an actual handover may have a linked task under the shared work-object rule. Authoring
or correcting the spec's structure uses `specviber-action-spec`; it does not silently
complete the implementation lifecycle.

---

## Process: CREATE_UMBRELLA_SPEC

**Trigger:** A large piece of work (zone 3) that needs breaking down into independent sub-areas with child action specs of their own.  
Keywords: "umbrella spec", "umbrella", "a parent spec with child specs".  
task_type: `implement` (if a task exists) or none (task-less).

**Input:** An investigation report, a requirements description, or a complex task that requires phasing.  
**Output:** A parent action_spec with a steering view — one checkbox per sub-area with a `>>` spec-slot marker.

### Two variants

| | Self-contained umbrella | Reference-driven umbrella |
|-|----------------------|------------------------|
| **Context** | Carries its own analysis and investigation | Points at a separate report/investigation as its basis |
| **Content** | Goal, background, architectural principle, design decisions, dependency analysis — all in the same document | Goal, a reference to the source document (`#DXXX`), short expectations per sub-area |
| **Scope per sub-area** | May be more detailed — the umbrella is the only source of truth | A short summary — the details are in the source document |
| **Risk** | A long document, but self-contained | Duplication if the basis is repeated — keep it thin |
| **Typical scenario** | A new project with no prior investigation | The investigation is already done (ANALYZE_AND_REPORT), the umbrella drives the execution |
| **Relation** | May have `references` to ADRs, but owns its analysis | **MUST** have `depends_on` to the source document |

**Reference-driven umbrella — rules:**
- NEVER duplicate the investigation's content — point at it via `#DXXX`
- State a **short expectation** per sub-area: what the child spec is to deliver (not how)
- The source document is related via `depends_on` — so that the reader always finds the basis
- If the basis changes, apply the shared revision test to the umbrella's expectations and dependencies; a reference avoids copied text, not premise checks.

**Self-contained umbrella — rules:**
- Include enough context that the child specs can be written without reading other documents
- Architectural principles and design decisions live here — the child specs refer back here

### Pattern: a steering view with `>>` spec slots

The umbrella spec is a **steering view**, not an implementation plan. All detailed implementation lives in the child specs.  
One checkbox per sub-area with `>>` as the spec-slot marker:

```markdown
### 1. Sub-area
**Dependencies:** (stated explicitly)
**Scope:** (a short description — move the details to the child spec when it is created)
- [ ] Write and carry out the child spec >>
```

**The `>>` lifecycle:**

| Line | Meaning |
|-----|-----------|
| `- [ ] Write and carry out X >>` | Child spec needed (slot empty) |
| `- [ ] Write and carry out X >> #D42` | Child spec created, work not started |
| `- [~] Write and carry out X >> #D42` | Work in progress |
| `- [x] Write and carry out X >> #D42` | Done |

> No separate "Status" line is needed — the checkbox multistate (`[ ]` → `[~]` → `[x]`) shows progress directly.
> `>>` without a doc ID = "a child spec is to be created here". A machine-readable signal.
> `>> #DXXX` is set by `specviber_create_child_spec` — never write the doc ID manually. The tool *replaces* `>>` with `>> #DXXX` (no duplication).

### Steps

1. **Analyze the scope** — identify the independent sub-areas (5–10 is normal)
2. **Map the dependencies** — draw the dependency graph, verify that there are no circular dependencies
3. **Write the umbrella spec:**
   - The goal and the architectural principle
   - Per sub-area: a heading, dependencies, a scope summary, 1 checkbox with `>>`
   - The dependency graph (ASCII or mermaid)
   - The phasing (the recommended order based on the dependencies)
   - A verification section (covering the whole umbrella)
4. **Register** it in SpeVi:
   ```json
   { "op": "register", "doc_type": "action_spec", "file_path": "...",
     "areas": ["..."], "task_id": T, "task_role": "result",
     "relations": [{ "target_doc_id": SOURCE_DOC_ID, "relation_type": "depends_on" }] }
   ```
   Omit `doc_status` when the configured type default is intended; send an explicit valid status for a required start state, such as `backlog` for an investigation plan. Registration does not authorize dependent implementation.
5. **Verify the inline relations** to its basis (investigation reports, ADRs). Choose their semantic types; `depends_on` above illustrates a reference-driven umbrella.
6. **Read the umbrella before creating child specs.** Run the execution read per
   `specviber-action-spec` §6 with a subagent without inherited conversation context,
   otherwise a separate author pass from disk. Resolve findings, rescan if headings
   or checkbox structure changed, verify the revision and log the outcome. Unresolved
   review findings block child creation and handover; declared future work remains
   future work. The umbrella's empty child slots are intentional.
7. **Child specs are created via `specviber_create_child_spec`** — for a new checkbox, `after_heading` follows the [checklist placement contract](batch-ops-detail.md#checklist-placement). In one tool call it creates/adopts the file, registers it, creates the relation, and sets the parent slot. Read [the four modes and split limitations](batch-ops-detail.md#child-spec-modes) first, then verify the returned stages and final child/parent state; partial completion is possible. The optional `content` supplies the new spec content. Use `child_doc_id` for explicit adoption of an existing registered child. Alternatively use the UI's "Create child spec".
8. **Assess each child's own zone.** Only child action specs in zones 2–3 require their
   own execution read after registration and before handover. Resolve, sync and log
   as in step 6; do not inherit the umbrella's zone automatically.
9. Commit and push the verified document delivery before any authoring-task handover,
   then close that task under the common rules. Do not mark the umbrella or its children
   implemented merely because their authoring is complete.

### Close flow: child spec → umbrella

Follow [Completion and parent sync](../../../../.specviber/shared-instructions.md#completion-and-parent-sync).
It owns final-status verification and checking the represented parent commitment.
After child work is complete, apply the same rule to the umbrella's own remaining
work and verification; completed sub-areas alone do not prove the umbrella is done.

### Conventions

- The umbrella spec does **not** own detailed implementation checkboxes — they live in the child specs
- The scope description per sub-area is a **summary** — when the child spec is created, the details move there
- The checkbox text must be descriptive ("Write and carry out the child spec") — `>>` is a machine marker
- Every sub-area must be independently testable (no big bang)
- The dependency graph must be explicit — no implicit assumptions
- For a sub-area with no dependencies: mark "Dependencies: None" explicitly
- The phasing is a **recommendation** — not a strict sequence (parallel sub-areas are OK)

### Zone adaptation

- **Zone 2:** 3–5 sub-areas, a simple dependency chain
- **Zone 3:** 5–10 sub-areas, complex dependency graphs, phasing mandatory

---

## Process: VERIFY_DOC_FRESHNESS

**Trigger:** Before you edit or reference a `guide`/`description`/`spec` as an authoritative source, or when the user says "fix X" / "rewrite X" and X carries a quality flag or `needed_action != none`.
Keywords: "verify X", "is this current", "before I touch Y".
task_type: none — a pre-flight procedure, not a task in itself.

**Input:** A doc ID or file path you are about to trust.
**Output:** A decision: proceed with the editing, or report drift. The persistence path is decided by the document router in `shared-instructions.md`, not by this recipe.

**Background:** `needed_action` is not filled in automatically — background processes (auto rules) match only the file path. Drift is detected incidentally. The pre-flight rule in `shared-instructions.md` ("Doc-freshness pre-flight") is the short version; this recipe is the named procedure for when you need concrete steps.

**Steps:**

1. **Fetch the state:** `specviber_doc_inspect { id: D }` → metadata + relations + the latest history.
2. **Flag check:** Review `needed_action`, `quality`, `relevance`, `meta_updated`.
   - If `needed_action != none` → `specviber_history { doc_id: D, notes_only: true }` to see what was flagged, and when.
   - If `meta_updated` is >30 days old + `needed_action != none` → treat it as potentially more drifted than the flag shows.
3. **Anchor check:** Consult the workspace's decided-state sources (per the `local-instructions.md` section *Decided-state sources*). For architecture/distribution docs: read the decided-state doc's "stable today" and "not current" lists if it has them.
4. **Sanity check** — pick 2–3 main claims in the doc and verify them against the code/sources:

   | Claim type | Verification tool |
   |---------------|--------------------|
   | File path / folder structure | `Glob`, `Read` |
   | Command / CLI syntax | Inspect the relevant tool contract or source; shared instructions choose the permitted route |
   | Technical choice / architecture decision | Compare against the decided-state doc |
   | URL / endpoint | Does it match the current topology in the deploy guide? |
   | Lookup value (status/type/area) | `specviber_lookups { action: "list", category: ... }` |

5. **Handle the finding under the selected [Document routing](../../../../.specviber/shared-instructions.md#document-routing) path.** Report the concrete evidence and suggested action. Read-only makes no writes; an audit uses its own review sequence. In normal handling, correct or flag only within the authorized write scope. Reuse an adequate activity event rather than adding duplicate history.

**Conventions:**
- VERIFY_DOC_FRESHNESS is pre-flight, not a full audit. A systematic batch/area/repo audit uses the `specviber-doc-audit` skill and the review layer.
- Reuse an earlier check only for the same relevant claims and metadata while their supporting sources remain unchanged. Fresh `specviber_doc_inspect` data or `needed_action: none` alone is not evidence that factual claims are current.
- If you discover drift that affects more than that one doc (e.g. an *anchor source* has drifted, or the decided-state doc is itself stale): escalate directly to the user instead of mutating documents outside scope — that is a system fault, not isolated drift.

**Zone adaptation:**
- Zone 1: Check the affected claim and its necessary dependencies. A small edit needs a proportionate factual check even when the flag is `none`.
- Zones 2–3: The full procedure. Still follow the document router; the zone must not change the persistence path.

---

*SpeVi skills reference file — workflow-recipes v1.6 (+VERIFY_DOC_FRESHNESS)*
