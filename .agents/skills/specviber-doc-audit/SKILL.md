---
name: specviber-doc-audit
description: >-
  Batch document audit skill for SpeVi. Three-phase approach: (0) cluster triage via
  metadata triage to prioritize verification; (1) content and code review using
  A-D rubrics, relevance scoring, and staleness detection; (2) evidence-backed
  recommendations in specviber_review.
  All batch-audit assessments are saved via specviber_review, their quality and relevance
  are published directly to official metadata, and they are paired with a short history
  note. Document content and other metadata remain unchanged. Use only for systematic
  multi-document audits, not single-document checks or normal document handling.
---

# 🔍 Skill: Document Audit & Classification (Doc Audit)

## Overview

This skill is used to **batch-review and assess documents** in a SpeVi-managed project. It complements the doc-manager skill with assessment logic — how to think, how to judge, and how to phrase proposed actions — but it does not own the decision about where the result is saved.

**Prerequisite:** Apply [Document routing](../../../.specviber/shared-instructions.md#document-routing) first. It owns the persistence boundary; use native SpecViber tools for the permitted writes.

> **Terminology:** See [the `specviber-terminology` skill](../specviber-terminology/SKILL.md) for shared terms.

### When this skill is used

| Situation | Phase | Example |
|---|---|---|
| Cluster triage — prioritize verification | **Phase 0** | "Sort a batch of documents by metadata and verification need" |
| Find archiving candidates | **Phase 0** | "Assess 150 old docs and propose archiving in the review layer" |
| Deep-review an audit batch | **Phase 1** | "Assess quality and relevance for the documents in the selection" |
| Area audit | **Phase 1** | "Review all documentation in the `auth` area" |
| Repo audit | **Phase 1** | "Review the repo's documents, supported by the Phase 0 triage" |
| Staleness audit | **Phase 1** | "Which documentation in the area has gone out of date because of code changes?" |

### Activation gate

Use this skill only for a systematic document batch, area or repo audit selected by
[Document routing](../../../.specviber/shared-instructions.md#document-routing).
A single-document check stays read-only; acting on a finding is normal document
handling. A rubric can support that work without creating an audit entry. The
word "audit" alone does not choose the path.

> **🆕 Onboarding mode (fresh workspace):** This skill is audit-oriented — it assumes a mature workspace with existing open tasks, modification dates as a signal, and so on. For **fresh-just-scanned workspaces** (where every doc looks identical in the DB) use `INITIAL_CLASSIFY` in `workflow-recipes.md` instead. That recipe runs a sampling → taxonomy-confirmation → queue-driven-classify flow that suits new material. Run that recipe BEFORE this skill's Phase 0/1, not in place of it. When it is done you have a mature workspace to audit. Shipped to the user as a spec template in the client distribution.

---

## 🗂️ Phase 0 — Cluster triage (metadata first)

The triage uses metadata to prioritize the reading. The signals are not proof that work is undone or that a document has no value. How large a share needs a deep review or should be archived is decided by the material; no 80/20 split is a goal or an expected outcome.

### Cluster signals

| Signal | Possible interpretation | Check before concluding |
|---|---|---|
| Active status, open tasks or a recently modified file | Work in progress (A) | Read the content and the relevant code per Phase 1. |
| Completed status, `checkbox_done = 0` and `checkbox_total > 0` | Possible status/checklist discrepancy (B) | Read the checklist and the history; check for dropped items and any desync. |
| Old completed doc with no open tasks or incoming relations | Possible history (C) | Check the remaining reference value and whether the content has actually been superseded. |

### Completed status with an unchecked checklist — a signal to verify

`doc_status IN ('done','completed','archived') AND checkbox_done = 0 AND checkbox_total > 0` only says that the metadata needs interpreting. `checkbox_total` includes dropped rows; if all of them are dropped, no open work may remain. Older checklists may also be out of sync or contain examples. None of this proves that the work was never done.

Inspect the document with `specviber_doc_inspect`, read the relevant parts of the file and the history, and compare against the implementation where needed. Recommend a checklist/status correction when that is the verified fault. Recommend archiving only when the currency and the use of the content justify it. An already archived status is not in itself a new archiving action. If the evidence is missing: describe what is uncertain and needs verifying, without claiming that the work is undone.

### Phase 0 — run flow

1. Fetch a manageable batch with `specviber_review { action: "queue", workspace_id: 1, limit: 20 }`.
2. Keep the batch's doc IDs and the preliminary groups A/B/C in your working context. Do not save a preliminary triage with `save`: it replaces the assessment snapshot and sets `queue_status: analyzed`, so the document drops out of the next pending queue before the review has been done.
3. Verify every candidate against the relevant content and history. Run Phase 1 wherever a deep review is needed. Metadata alone is not enough for quality/relevance or for an archiving recommendation.
4. Persist each finished assessment using [Review Layer](#review-layer). Document correction remains a later normal activity.
5. Fetch the next pending batch only once the current one has been handled. If the work is interrupted, the remaining doc IDs and the open uncertainties must travel with the handover. Summarize the actual outcome with `specviber_review { action: "stats", workspace_id: 1 }`.

**Examples of finished assessments after verification** — the values are illustrative and must follow the document you read:

```
// A status/checklist discrepancy has been confirmed, but the document is still current.
specviber_review { action: "save", doc_id: X, quality: "B", relevance: "high",
               ai_action: "update", priority: "p3",
               notes: "The content and the implementation match; the checklist does not reflect the verified outcome.",
               requires_action: true,
               description: "Correct the checklist during normal document handling, based on the verified outcome." }

// The content has been verified as superseded and has no remaining use.
specviber_review { action: "save", doc_id: X, quality: "B", relevance: "none",
               ai_action: "archive", priority: "p4",
               notes: "The content is superseded by the current guide; the compared sections and the source are named here.",
               requires_action: true,
               description: "Archive the superseded document during normal document handling." }
```

---

## 📏 Assessment rubric

### Quality (A–D)

Quality measures how **well written, complete and structured** the document is — regardless of whether the content is current.

| Grade | Criteria | Typical signs |
|---|---|---|
| **A** — Excellent | ✅ Clear structure with headings ✅ Complete — covers the subject without gaps ✅ Correct — matches the code ✅ Code examples that work ✅ Up-to-date date stamp/version | Professional guide, well-documented spec |
| **B** — Good | ✅ Good structure ✅ Mostly complete — minor gaps are fine ✅ Broadly matches the code ⚠️ May be missing an example or a section | A working guide that needs minor improvement |
| **C** — Acceptable | ⚠️ Unclear or inconsistent structure ⚠️ Substantial gaps — mentions things without explaining them ⚠️ Partly out-of-date information ⚠️ No code examples, or broken ones | Legacy doc that still has value but needs updating |
| **D** — Poor | ❌ No structure or logical order ❌ Very incomplete ❌ Mostly out-of-date information ❌ False claims about the code ❌ Not usable on its own | Notes, abandoned drafts, obsolete specs |

**Rule of thumb:** Can a new developer follow the document without outside help? A = yes, D = no.

### Relevance

Relevance measures how **important the documentation is to the project today**.

| Grade | Criteria |
|---|---|
| **critical** | Core functionality — without this doc you risk getting it wrong. Examples: session handling, auth flow, API patterns |
| **high** | Important for day-to-day work. Examples: deploy guide, configuration doc, feature spec being implemented |
| **medium** | Useful but not critical. Examples: architecture analysis, older feature spec that is already implemented |
| **low** | Rarely referenced. Examples: one-off fixes, meeting notes, closed analyses |
| **none** | No remaining value. Examples: obsolete debug guide, fully superseded doc |

**Rule of thumb:** Ask yourself: "If this file disappeared, how quickly would anyone notice?"

### Staleness (freshness)

Staleness is not a metadata field but an **assessment you make**, by comparing:

| Signal | Check | Interpretation |
|---|---|---|
| Doc `file_modified` vs code `file_modified` | If the doc describes `auth.php` and the file changed 2 months after the doc → stale | The doc may be out of date |
| File names/classes mentioned in the doc | `grep_search` for the named files — do they exist? | Does the doc reference things that have been removed? |
| API endpoints in the doc | `grep_search` for routes/file names | Do they still exist? Has the signature changed? |
| Configuration values | Compare with `config.php`, `config.ini` | Are the default values correct? |
| Version number / date in the doc | Read the embedded version/date | > 6 months without an update = potentially stale |

**Outcome of a staleness assessment:** the actions below are recommendations recorded in the review's `notes` and supported `ai_action` field. They are not instructions to set the document's `needed_action` during the audit; use the workspace's current lookups if a later normal activity needs that field.

| Status | Action |
|---|---|
| Fresh — the doc matches the code | `needed_action: none` |
| Partly stale — minor deviations | `needed_action: update` |
| Stale — substantial deviations | `needed_action: rewrite` |
| Obsolete — the code it described no longer exists | `needed_action: archive` or `delete` |

### Needed Action — decision tree

Use this tree to formulate the review recommendation. It does not extend the audit's write scope beyond the review result, official quality/relevance and one short audit note.

```
Document exists
├── Does the content match the code?
│   ├── YES → Is it well written (quality A/B)?
│   │   ├── YES → needed_action: none ✅
│   │   └── NO → needed_action: rewrite (good facts, poor form)
│   └── NO → How far does it deviate?
│       ├── Minor details → needed_action: update
│       ├── Substantially out of date → needed_action: rewrite  
│       └── Fully obsolete → needed_action: archive/delete
├── Does it overlap another document?
│   ├── Partly → needed_action: merge (if they can be combined)
│   │   └── Describe the proposed `overlaps` relation in the review notes
│   └── Fully → needed_action: delete (keep the better one)
│       └── Describe the proposed `supersedes` relation in the review notes
├── Is it too large / does it mix subjects?
│   └── YES → needed_action: split
└── Has it never been assessed (not_assessed)?
    └── → needed_action: review
```

---

<a id="review-layer"></a>
## 🔎 Review Layer — save findings, publish quality/relevance

For each reviewed document and session, perform this sequence:

1. Save the complete evidence-backed assessment with `specviber_review { action: "save" }`.
   Include `quality`, `relevance`, `ai_action`, `priority`, `notes`, `session` and explicit
   `requires_action`/`description`.
2. Compare official `quality` and `relevance` with the saved assessment. Publish each
   differing value using `specviber_batch { op: "update" }`, whether raised or lowered.
   Skip a no-op update when both agree.
3. Write one short `specviber_batch { op: "log", action: "reviewed" }` note naming the
   audit session and assessed values, and stating that findings live in the review
   layer. Do not copy their details into history.

The surrounding task/spec follows the shared lifecycle; its closing comes after this sequence.

This section owns the audit's sequence and boundary. The complete `specviber_review` tool
contract — replacement semantics, apply validation, `set_action_state`, list/stats/queue
filters and response payloads — is in the
[review layer contract](../specviber-doc-manager/references/operations-reference.md#review-layer).

`save` replaces the assessment part of the current snapshot and archives the previous row. So send every assessment field that is meant to carry the new conclusion; omitted assessment fields do not live on. Never pre-flag an area/repo/batch selection: the selection is not a finding and must not raise red flags. Each finished audit result sets `requires_action` explicitly instead: in `save`, `true` opens a red finding and `false` leaves the document without an open one. An archived document needs no action and cannot carry a finding: save it with `requires_action: false` (the server refuses `true` with 409 `document_archived`). The older actions `flag_for_audit` and `cancel_audit_request` are compatibility aliases only.

Do not use `specviber_review apply`: that operation can also apply `needed_action` and archiving. The audit's only official metadata change is `quality` + `relevance`. The recommended action, the priority and the details stay in the review layer; document correction, other metadata, relations and tasks are normal document handling later on. Every saved audit states `requires_action` explicitly and, when it is true, a short `description`. Once the finding has actually been actioned, run `set_action_state` with `state: "resolved"` and a `resolution` saying what was done; when the action was archiving the document, the archive has already cleared the flag and no call is needed. The flag turns blue and waits for the user, who verifies (`clear`) or reopens (`open`) it. Do not verify your own resolution unless the user explicitly asks.

### Save a deep review (Phase 1)

```
specviber_review {
  action: "save",
  doc_id: 123,
  quality: "C",              // A/B/C/D
  relevance: "medium",       // critical/high/medium/low/none
  ai_action: "update",       // an active needed_action: none/review/minor_update/update/rewrite/archive/delete/merge/split
  priority: "p2",            // p1 (critical) / p2 (high) / p3 (medium) / p4 (low)
  should_archive: false,
  notes: "§3 describes the old session handling. Does not match config/session.php.",
  session: "2026-Q2-audit",
  requires_action: true,
  description: "Update §3 to the current session handling."
}
```

### Three independent state dimensions

| Dimension | Valid values | What it measures | Reset |
|-----------|---------------|--------------|-------|
| `queue_status` | pending/analyzed/skipped | Reviewed in the current run? | `reset_queue` |
| `notes_actioned` | no/yes/partial/na | Legacy dimension for older review flows; never drives the operational flag | `reset_notes` |
| `metadata_applied` | true/false | Has the whole review result been applied with `review apply`? | (via `reset_all`) |

The dimensions are **assessment/compatibility dimensions** and independent of the operational signal. Only the flag's `action_state` drives it: `open` (red) requires action, `resolved` (blue) awaits verification, `clear` has no finding. `notes_actioned` remains for older clients and historical filtering, but must not be used as a synonym for an open finding.

### Read operations during an audit

```
// Next batch to review (queue_status=pending, incl. old notes as context)
specviber_review { action: "queue", workspace_id: 1, limit: 20 }

// List assessments not fully applied; this is not a pending-approval queue
specviber_review { action: "list", workspace_id: 1, metadata_applied: false }

// List open operational findings, highest priority
specviber_review { action: "list", workspace_id: 1, action_state: "open", priority: "p1" }

// Findings resolved and awaiting the user's verification
specviber_review { action: "list", workspace_id: 1, action_state: "resolved" }

// Statistics (the assessment dimensions + action_state counts)
specviber_review { action: "stats", workspace_id: 1 }
```

### Later normal handling — only within an assignment to act on findings

An audit does not authorize its recommendations. Once the user has assigned their application, use normal document/task handling within that scope; earlier authorization remains valid. Reuse an existing task or spec that owns the work, and create a new one only for a distinct follow-up that needs it. Do not create one task per finding automatically.

`apply` and `apply_session` can publish more than quality/relevance, including needed action and archiving. Inspect the saved recommendations and intended effects before using them; a session-wide apply requires the assignment to cover every affected document. These calls are not audit steps. `INITIAL_CLASSIFY` is a separate normal flow with its own `apply_session` contract; this audit boundary does not change it.

```
// Mark the finding as acted upon (doc rewritten, links fixed, etc.); the flag turns blue.
// Archiving needs no call: it clears the flag itself.
specviber_review { action: "set_action_state", doc_id: 123, state: "resolved",
                   resolution: "Rewrote §3 to match config/session.php." }

// Open a finding directly. The text carries no hidden flag semantics.
specviber_review { action: "set_action_state", doc_id: 123, state: "open",
                   description: "Verify whether §3 still holds" }

// Only when the user asks: verify (clear) or reject (open) a resolved finding
specviber_review { action: "set_action_state", doc_id: 123, state: "clear" }

// Apply: move the AI assessment into official metadata in docs_registry
// + logs to docs_version_log (action='ai_review_applied')
specviber_review { action: "apply", doc_id: 123 }
specviber_review { action: "apply_session", workspace_id: 1, session: "2026-Q2-audit" }
```

### Administrative resets — within an assignment to reset the review state

```
// Reset variants
specviber_review { action: "reset_queue", workspace_id: 1 }  // bulk/admin: snapshot, restart the queue, notes untouched
specviber_review { action: "reset_notes", workspace_id: 1 }  // reset only the legacy field notes_actioned
specviber_review { action: "reset_all",   workspace_id: 1 }  // reset the assessment; keep the audit flag and its texts
```

Server-derived audit state is shown in the property panels of the web UI and the VS Code extension, and as a red or blue flag in document lists and on action spec cards. Only `action_state` drives the flag; the clients do not interpret the review fields themselves.

### What is NOT done via specviber_review

| Need | Right tool |
|-------|----------|
| Publish the audit's quality/relevance | `specviber_batch { op: "update", fields: { quality, relevance } }` — after the review save, when at least one value differs |
| Short note that an audit was performed | `specviber_batch { op: "log", action: "reviewed" }` — last, once per doc |
| Create a task for the action | A separate, normal task/document activity after the audit |
| Set an overlaps/conflicts relation | A separate, normal document activity after the audit |
| Apply the review to official metadata | A separate, normal document activity via `specviber_review { action: "apply" }` |

---

## 🔄 Audit workflows

### Level 1: Scoped batch audit (several documents)

**Input:** An explicit selection of documents to be examined systematically
**Output:** Review assessment + official quality/relevance published directly + a short audit note per document

**Steps:**

1. **Fetch the metadata** — `specviber_doc_meta { ids: [...] }`
2. **Read the files** — read every document in the selection
3. **Identify the dependencies** — which files/classes/endpoints do the documents mention?
4. **Verify against the code:**
   - `grep_search` for the file names mentioned → do they exist?
   - `read_file` on the referenced files → does the description hold?
5. **Assess per document:** quality, relevance, staleness → recommended action
6. **Persist per document** using the [Review Layer sequence](#review-layer).

### Level 2: Area Audit (N documents within one area)

**Input:** area name (e.g. `auth`, `billing`, `search`) — one of the workspace's actual areas  
**Output:** Per-doc assessment + cross-doc findings + batch-ops JSON  
**Time required:** ~2 min sub-agent

**Steps:**

1. **Fetch all docs in the area** — `specviber_search { area: X, content: true }`
2. **Read every doc** — note what each doc covers
3. **Map the overlap:**
   - Which subjects/files/classes are described in more than one doc?
   - Are there contradictory claims between docs?
4. **Assess every doc:** quality, relevance, staleness
5. **Identify cross-doc problems:**
   - Overlapping docs → recommend `overlaps` + merge in the review notes
   - Contradictory docs → recommend `conflicts` + review in the review notes
   - Gaps — is there code with no documentation?
6. **Persist per document** using the [Review Layer sequence](#review-layer).

### Level 3: Repo Audit (all docs in one repo)

**Input:** repo name (one of the workspace's repos — `specviber_folders` lists them)  
**Output:** Statistics + a prioritized action list  
**Scope:** Adapt the batch size and the review depth to the content, the uncertainty and the verification need.

**Steps:**

1. **Run Phase 0 — cluster triage:** fetch a manageable pending batch and keep the doc IDs together with the preliminary group A/B/C. Do not save a preliminary assessment that moves the documents out of the queue.
2. **Verify the batch:** read the relevant content and history for B/C; deep-review A and anything else that requires it with Phase 1. Archiving must be justified by the content and its remaining use.
3. **Persist each finished assessment** using the [Review Layer sequence](#review-layer), then fetch the next pending batch.
4. **Summarize** the actual statistics via `specviber_review { action: "stats" }` and the most important findings. Quality/relevance are already visible; document actions happen as a separate, normal document activity.

---

## 🔬 Code-vs-doc verification

### Common findings — recommendations saved in the review

The audit records the finding, evidence and proposed follow-up in the review layer. The final column describes a later normal activity within an assignment to apply the finding; it is never an extra audit step.

| Finding | Check before concluding | Save in the review | Later normal handling |
|---|---|---|---|
| Referenced file missing | Whether it moved, was removed or is unavailable in this checkout | Name the reference and evidence; recommend correction or further investigation | Correct the verified reference or investigate the missing source |
| Referenced function has a new signature | The documented call against the current signature | Recommend an update with the changed parameters/result | Update the affected API description and examples |
| Doc describes a file that has been renamed | The old and new paths and their roles | Recommend updating the named references | Correct those references |
| Doc mentions a deprecated pattern | Whether the described behavior was replaced | Recommend rewriting the affected sections, with evidence | Rewrite the agreed sections |
| Nothing in the doc matches the current code | Whether it still has decision or historical value | Recommend outdated/archive status only when that remaining value permits it | Apply the agreed status/action to the document |
| Two docs describe the same class | Whether they overlap or serve different purposes | Describe a proposed `overlaps` relation and any consolidation need | Reuse the owning work item; relate or consolidate within its scope |
| Doc A says X, Doc B says Y | That the claims concern the same context and conflict | Describe a proposed `conflicts` relation and the question to resolve | Reuse the owning work item; investigate and relate within its scope |

---

## 📋 Sub-agent prompt templates

### Template 1: Per-doc assessment within an audit batch

```
You are to ASSESS ONE DOCUMENT AS PART OF AN EXPLICIT MULTI-DOCUMENT AUDIT in SpeVi.
If the document is not part of such a batch, this template must not be used.

## Document to review
- File: `[REPO]/[PATH]` (Doc ID: X — the absolute path comes from `specviber_doc_inspect` → `full_path`)
- Current metadata: status=[STATUS], quality=[QUALITY], relevance=[RELEVANCE]
- Areas: [AREAS]
- Types: [TYPES]
- Summary: [EXISTING SUMMARY]
- Last modified: [DATE]

## Existing relations (from SpeVi)
[LIST: relation_type, related_doc title+path, note — or "No relations"]

## Linked tasks
[LIST: task title, type, status, priority, role — or "No tasks"]

## Recent history (last 5 log entries)
[LIST: date, action, comment — or "No history"]

⚠️ The audit run may only save the review result, publish the assessed quality/relevance and write a short audit note. Do not create or change any relations, tasks, documents or other official metadata fields.

## Instructions

1. Read the document with `read_file`
2. Identify every file, class, function and endpoint that is mentioned
3. Verify with `grep_search` and `read_file`:
   - Do the referenced files exist?
   - Do the described APIs/functions match reality?
   - Are the configuration values correct?
4. Assess:
   - **quality** (A/B/C/D): How well written and complete is it?
   - **relevance** (critical/high/medium/low/none): How important is it to the project?
   - **staleness**: Does the content match the code?
   - **doc_status**: Correct status? (active/outdated/draft/etc.)
   - **needed_action**: What needs to be done? (none/review/update/rewrite/merge/archive/delete)
   - **areas**: Correct areas? Propose additions/removals
   - **types**: Correct types? Propose additions/removals
5. Write a short **summary** in the project language (1–3 sentences)
6. Review the existing relations and tasks:
   - Do they still hold? Propose removal if they are out of date.
   - Are relations missing that ought to exist? Describe the proposal in the review notes.
   - Are there open tasks that have already been actioned? Note it.
7. Make NO API calls — return ONLY JSON

## Return valid JSON using this shape:
Replace schematic IDs, lists and enum alternatives with actual values; never return the placeholders literally.
{
  "doc_id": X,
  "assessment": {
    "quality": "A|B|C|D",
    "quality_motivation": "Why this grade",
    "relevance": "critical|high|medium|low|none",
    "relevance_motivation": "Why this grade",
    "doc_status": "active|outdated|draft|completed|archived",
    "ai_action": "none|review|minor_update|update|rewrite|archive|delete|merge|split",
    "ai_priority": "p1|p2|p3|p4",
    "should_archive": false,
    "action_details": "What specifically needs to be done",
    "areas": ["area1", "area2"],
    "summary": "Short summary in the project language"
  },
  "verification": {
    "files_checked": ["file1.php", "file2.js"],
    "files_missing": ["missing_file.php"],
    "stale_references": ["description of the out-of-date references"],
    "code_matches": true|false
  },
  "recommendations": ["Recommendation 1", "Recommendation 2"],
  "review_save": {
    "doc_id": X,
    "quality": "B",
    "relevance": "high",
    "ai_action": "none",
    "priority": "p3",
    "should_archive": false,
    "notes": "[free text with the rationale, the staleness findings, what should be done]",
    "requires_action": false,
    "description": ""
  },
  "batch_ops": [
    {"op": "update", "id": X, "fields": {"quality": "B", "relevance": "high"}},
    {"op": "log", "doc_id": X, "action": "reviewed", "comment": "Document audit carried out in session [SESSION]; quality B and relevance high published, findings saved in the review layer."}
  ]
}

// The main agent then runs:
// specviber_review { action: "save", ...review_save }   ← saves the parallel assessment
// specviber_batch { operations: batch_ops }              ← publishes quality/relevance and logs last
```

### Template 2: Area Audit (N documents)

```
You are to REVIEW ALL DOCUMENTS in the area "[AREA]" in SpeVi.

## Documents to review
[LIST OF DOCS — id, file path, current metadata incl. summary]

## Existing relations between these docs
[LIST: source → target, relation_type, note — or "No existing relations"]

## Linked tasks
[LIST: task title, type, status, priority, linked doc_ids+roles — or "No tasks"]

⚠️ The audit run may only save review results, publish quality/relevance and write short audit notes. All other changes are recommendations for a later normal flow.

## Instructions

1. Read ALL documents with `read_file`
2. For every document:
   a. Assess quality, relevance, staleness (see the criteria below)
   b. Note which subjects/files/concepts the document covers
3. Cross-doc analysis:
   a. Which subjects are covered by more than one document? → potential merge/overlaps
   b. Are there contradictory claims? → recommend a conflicts relation
   c. Are there gaps — code/features with no documentation?
   d. Do the existing relations hold? Are new ones missing? Should old ones be removed?
   e. Are there open tasks that have already been actioned?
4. Verify against the code with `grep_search`, at least for the most important references
5. Make NO API calls — return ONLY JSON

## Assessment criteria
- Quality: A (excellent) → D (poor). Can a new developer follow the doc without help?
- Relevance: critical → none. If the file disappeared, how quickly would it show?
- Staleness: Compare the doc content with the current code

## Return valid JSON using this shape:
Replace schematic IDs, lists and enum alternatives with actual values; never return the placeholders literally.
{
  "area": "[AREA]",
  "docs_audited": N,
  "per_doc": [
    {
      "doc_id": X,
      "file_path": "path",
      "assessment": { /* same format as Template 1 */ },
      "covers_topics": ["topic1", "topic2"],
      "review_save": { /* all save fields, including explicit requires_action + description */ },
      "metadata_update": {"op": "update", "id": X, "fields": {"quality": "B", "relevance": "high"}},
      "audit_log": {"op": "log", "doc_id": X, "action": "reviewed", "comment": "Document audit carried out in session [SESSION]; quality B and relevance high published, findings saved in the review layer."}
    }
  ],
  "cross_doc_findings": [
    {
      "type": "overlap|conflict|gap|superseded",
      "description": "What was found",
      "doc_ids": [X, Y],
      "recommended_action": "merge|review|split|create_new"
    }
  ],
  "coverage_gaps": ["No doc for X", "No guide for Y"],
  "summary": "Overall summary in the project language"
}
```

### Template 3: After the audit — a separate triage for normal task handling

This template is **not** run as part of the audit run. Use it only when the user has explicitly asked for audit findings to be turned into tasks; at that point it is a normal task activity. An existing assignment remains valid. Reuse existing owners and avoid duplicate tasks.

```
You are to ANALYZE THE AUDIT RESULT and create well-phrased tasks in SpeVi.

## Audit result
[PASTE THE JSON FROM THE AUDIT]

## Instructions

1. Review the findings included in the assignment, their evidence and existing owning tasks/specs
2. Reuse existing owners; group genuinely separate follow-ups into tasks:
   - Docs to be merged → ONE merge task
   - Docs within the same area that need an update → ONE update task
   - Individual rewrites → a task only when no existing work item owns that follow-up
3. Phrase clear task titles in the project language
4. Write detailed task descriptions that explain:
   - WHAT is to be done (concretely)
   - WHY (what the audit found)
   - WHICH files are affected
5. Prioritize: critical/high-relevance docs → high priority tasks

## Return:
{
  "tasks": [
    {
      "title": "Task title in the project language",
      "task_type": "update|review|implement|investigate|bugfix",
      "priority": "high|medium|low",
      "description": "Detailed description...",
      "doc_ids": [X, Y],
      "doc_roles": ["source", "source"],
      "batch_op": {"op": "task", "title": "...", "task_type": "...", "priority": "...", "description": "...", "doc_ids": [...], "doc_roles": [...]}
    }
  ],
  "summary": "Summary of the tasks that were created"
}
```

---

## 🧩 Orchestration

1. **Check the native tools.** `specviber_review`, `specviber_search`/`specviber_doc_meta` and `specviber_batch` must be available. If they are missing: stop as the repo instruction says; do not use terminal HTTP as a fallback.
2. **Fetch the batch.** Read the metadata, the document content and the relevant code sources.
3. **Analyze.** Use the rubric and the relevant audit template. Delegation may only be used when the rules of the active client allow it; the same persistence gate applies to every worker.
4. **Validate.** Check doc IDs, enum values and evidence. The result must not contain apply, relate, task or file operations. Allow only an `update` of exactly `quality` and `relevance`.
5. **Persist per document** using the [Review Layer sequence](#review-layer). Validate proposed worker operations first: no file, relation, task or full-review apply operations belong to the audit result. Include only necessary quality/relevance updates and the short audit note.

6. **Report.** Summarize the number of docs, the main findings, and the fact that quality/relevance were published while the document content was left untouched.

The audit run's only document-related writes are `specviber_review save`, a `specviber_batch update` of exactly `quality` + `relevance`, and then exactly one short audit note per document and session. The finding details exist only in the review layer; any surrounding task/spec follows its normal status lifecycle.

---

## 📊 Classification reference

**No hard-coded value list here.** Areas are project-specific (Level 3) and doc_type has a locked core that the project may extend (Level 2b) — both differ between workspaces.

| What you need | Where you get it |
|---|---|
| The actual values in *this* workspace | `specviber_lookups { category: "app_area" }` / `{ category: "doc_type" }` |
| What is locked and what may be extended | [`lookup-taxonomy.md`](../specviber-doc-manager/references/lookup-taxonomy.md) |
| Other metadata fields and their values | [`metadata-values.md`](../specviber-doc-manager/references/metadata-values.md) |

**When classifying:** match the doc's content against the areas that actually exist in the workspace. If none fits — never fall back silently on `general` and never invent a new value; follow the mid-run extension flow in `lookup-taxonomy.md`.

---

## ⚡ Quick reference: audit persistence

Use the [Review Layer sequence](#review-layer). For an existing finding that is later
actioned, use [Later normal handling](#later-normal-handling--only-within-an-assignment-to-act-on-findings),
within the assigned scope. Do not run a second assessment just to log the correction.

---

*Related skills:*
- *`specviber-doc-manager` — API tooling, endpoints, batch ops*
- *`specviber-doc-writer` — templates per doc type, quality requirements*
- *`specviber-doc-relations` — doc chains, consolidation*
- *`specviber-doc-extract` — knowledge extraction from chat logs*
