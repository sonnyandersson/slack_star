# Initial project classification for slack_star

<!-- spevi:meta
doc_id: 236
doc_status: waiting
doc_type: action_spec
lifecycle_class: task
areas: [documentation_onboarding]
relations:
  - references: D231
  - references: D232
  - references: D234
  - references: D235
  - result_by: D237
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->

> **What this is:** An initial classification spec for a new SpecViber workspace. It orchestrates the `INITIAL_CLASSIFY` recipe (the classification workflow) and the taxonomy rules, both in `.github/skills/specviber-doc-manager/references/` (`workflow-recipes.md` and `lookup-taxonomy.md`, respectively).
>
> **How to work through this spec:** Inspect it with `specviber_doc_inspect`, read the file at `full_path`, and set its `doc_status` to `in_progress` with `specviber_batch op=update`. Check off each checkbox when its step is complete.
>
> **Keep the user in the chat.** This spec is your working record. Do not introduce it, explain the method or link it when you start. Say in one plain sentence that you will now organize the project's documents with SpecViber's classification checklist and ask a few short questions here. That sentence announces your working path; do not name the recipe, zone or this spec's ID. Then work without narrating: between questions, write nothing to the user except one plain line when a phase finishes. When you resume, do not report where you are; ask the pending question or continue. Until the closing confirmation, every message to the user omits document and checklist IDs, tool and field names (`area_group`, `app_area`, `@user`) and scan or checklist counters. This overrides the usual ID convention during setup; name a project document by its file name if you must name it.
>
> `@user` rows are the user's decisions. At each one, write the proposal under the row first, then ask one direct question in chat. Say what is being decided, list the changes in plain words, explain what happens after OK and that the choice can be changed later. Describe values by what they mean (for example, "document groups" and "topics"), not by field name. One word must be enough to answer (for example, "Reply OK to approve, or tell me what to change"). When the user answers in chat, the AI checks the row itself with `specviber_checkbox` and continues. The user may instead check the row in the SpecViber UI; the AI then continues once the row's status has changed. Never check an `@user` row before the user has answered. This spec is **resumable** — if the session ends, inspect the same D-ID again and continue at the next unchecked row.
>
> **Write what the user decides on into this spec — never only into the chat.** Before you ask, put it in an indented block directly under the `@user` row: a blank line first, every line indented two spaces, the row's own title line left unchanged. A resumed session has only this file; a proposal that exists only in chat is gone when the session ends. Put the decision to make first, then only the changes (additions, renames, removals) with a one-line reason each, then the basis in one or two sentences (how many documents, which were read). State retained defaults in one sentence. Omit scan counters, metadata-block and checklist-sync terms. If the user asks for changes, update the block until it shows what was approved, then check the row. If you resume at an unchecked `@user` row with no proposal under it, write the proposal again before you ask.
>
> Link this spec at a decision only when the proposal does not fit in a chat message (roughly more than ten changes); name the row's heading so the user knows where to look. At the final approval, summarize the result in a few lines and offer the report link as optional reading. After closing, confirm briefly and mention this spec in one sentence, with its ID and link, as the full record.
>
> **Lock rules (must be respected):**
> - **Fully locked** (Level 2a): `doc_status`, `task_status`, `relation_type`, `doc_role`, `quality`, `relevance`, `priority` — use ONLY existing values; never add new ones.
> - **Locked core + extensions** (Level 2b): `doc_type`, `task_type`, `needed_action` — use the locked core as defined; new project-specific values may be added through an @user gate.
> - **Fully flexible** (Level 3): `area_group`, `app_area`, `default_status`, labels — freely configurable, always with @user confirmation.
>
> Locked core by category (from the bundled lookup-taxonomy reference):
> - `doc_type` core: action_spec, spec, guide, description, plan, policy, report, log, contract, decision, test_doc
> - `task_type` core: investigate, implement, review, update, bugfix, audit, rewrite, merge, archive, delete, split, create
> - `needed_action` core: none, minor_update, update, rewrite, archive, delete, merge, split

> **Agent choice for this pilot:** Choose a capable coding model that follows instructions well, such as Claude or similar. In GitHub Copilot, Auto works; choosing a capable model explicitly may improve the project documentation analysis.
>
> **Resume after an interruption:** open a new chat, inspect this spec and read its `full_path`. Continue at the next unchecked row; completed work and the user's decisions stay in the spec.

## Phase 1 — Initial taxonomy setup (following the lookup-taxonomy rules)

The AI agent picking up this spec must establish the starting inventory, write a taxonomy proposal into this spec, and wait for user confirmation before changing the seeded taxonomy. Zero existing project documents is a valid starting point. Existing project documents exclude SpeVi system payload and this onboarding's own newly created spec/report; count those deliverables separately. Never create documents to meet a sample size.

- [x] AI: confirm that `specviber_scan` ran during the setup prompt and record the number and IDs of existing project documents, separately from SpeVi system payload and this onboarding's own deliverables. A count of zero is valid; the scan need not register an existing project document

  Starting inventory: four project documents, D231 `API_RESEARCH.md`, D232 `BUILD_PLAN.md`, D234 `README.md`, and D235 `SYSTEMSPEC.md`. The setup scan completed successfully. It also registered 46 managed system documents. The onboarding spec D236 was registered separately after the scan. The report is still to come.

- [x] AI: read all existing project documents if there are one to ten; otherwise select 5–10 representative existing project documents (largest, newest, README-like, heavily referenced) and use `read_file` on each. If there are zero, record that no document sample exists and drop only this sampling row with that reason. Do not claim document findings or ask the user to create sample documents
- [x] AI: propose an `area_group` set based on the samples and available project context — keep, prune, rename, or extend the nine defaults (development, product, operations, business, legal, internal, user_facing, project_admin, architecture). With zero existing documents, propose keeping or minimally adapting the already seeded base; if domain context is insufficient, keep the base and say why. Under the review row below, list only proposed changes with a one-line reason each; state retained defaults in one sentence.
- [x] AI: propose the smallest useful set of `app_area` values (no required number of additions), each under an area_group from the previous step. Add only proposed changes with a one-line reason each to the same block; state retained defaults in one sentence.
- [x] AI: propose any extensions to `doc_type` / `task_type` / `needed_action` — ONLY if the project has clear recurring needs that the locked core cannot express. Explain that new values do not trigger built-in lifecycle or recipe flows. Add them to the block, or write "No extensions proposed".
- [x] AI: propose any `default_status` adjustments per `doc_type` if the project wants a different inbox status (for example, `draft` instead of `backlog` for action_spec). Add them to the block, or write "No changes proposed".
- [x] @user **Review the AI's taxonomy proposal** — the AI asks in chat and records the proposal directly below this row. Reply OK to approve, or say what to change.

  **Decision:** Approve four new topics under the existing document groups. Once approved, the project documents will be classified by these topics. The topics can be changed later.

  - **Client requirements** under Product Features (`client_requirements`), for the product overview and the Windows client's requirements.
  - **Slack API and sync** under Development & Technology (`slack_api_sync`), for API research and sync assumptions to validate.
  - **Implementation and delivery** under Operations & Delivery (`implementation_delivery`), for the proof of concept, build stages, and distribution.
  - **Documentation and onboarding** under Project Administration (`documentation_onboarding`), for the onboarding checklist and classification report.

  **Basis:** All four starting project documents were read: `README.md`, `SYSTEMSPEC.md`, `API_RESEARCH.md`, and `BUILD_PLAN.md`. They cover a Windows Slack client still at the research and planning stage.

  **Defaults retained:** All existing groups, types, suggested actions, and starting statuses stay as seeded.

  **Approval:** The user approved all four topics as proposed in chat.

- [x] AI: after approval, apply exactly the approved changes to the seeded taxonomy; keep existing matching values without adding duplicates. Add new values with `specviber_lookups action=add` in foreign-key order (area_group first, then app_area, then any extensions, then default_status overrides). If no changes were approved, record that the base was retained

## Phase 2 — Pre-flight check

- [x] AI: run `specviber_lookups action=list` for `area_group` and `app_area` — verify that the seeded set matches the approved proposal in Phase 1
- [-] AI: if there is a mismatch, stop and escalate to the user

## Phase 3 — Per-document classification (following INITIAL_CLASSIFY Phases C/C.2)

The starting inventory does not exempt this onboarding's own deliverables from classification. Classify the working spec and other registered deliverables against the approved taxonomy even when there were zero existing project documents. Skip only sampling and document batches that have no input, recording the reason; keep the user decisions and final verification. Do not invent document findings, relationships or an assessment session with no reviewed documents.

The AI must classify all project documents through `specviber_review { action: "queue", needs_classification: true }`/`save`. `save` stores the assessment (`quality`, `relevance`, recommended action), not classification. Therefore, publish `doc_type`, `areas`, `doc_status`, and `summary` explicitly with `specviber_batch op=update` for each batch. The filter excludes SpeVi-owned system payload. Use a consistent session label (for example, `onboarding-<date>`).

**Batch checkboxes:** classify approximately 20 documents per batch, with one checkbox per batch so work can resume. The AI creates batch rows under the `Classification batches` heading below using this exact call — the heading string must be exactly `Classification batches`, not the Phase heading or an abbreviation:

```
specviber_batch { operations: [{ op: "add_md_item", doc_id: <this spec id>, text: "Classify batch 1 (docs 1–20)", after_heading: "Classification batches" }] }
```

- [x] AI: count unclassified docs with `specviber_dashboard ids_only=1 needs_classification=1` and create one batch checkbox per approximately 20 documents under `Classification batches` using the call above

### Classification batches

<!-- BATCHES: AI generates one checkbox per ~20 docs here. Check off one at a time as each batch completes. -->

- [x] Classify batch 1 (docs 1–5)

### After the classification batches

- [x] AI: after all batches, check whether any documents fit none of the current categories (`area_group`/`app_area` or `doc_type`). If all of them fit, check this row and mark the next two rows dropped (`- [-]`, reason: "all documents fit"). If some do not fit, group them by theme (INITIAL_CLASSIFY mid-run extension flow) and write one proposal under the decision row below: the new categories to add and which documents each one would cover.
- [-] @user **Decide on the proposed new categories** — the AI asks in chat about documents that fit none of the current categories and records its proposal directly below this row. Reply with which to add: all, some or none.

  <!-- PROPOSAL: the AI replaces this comment with the proposed categories and the documents each one would cover before asking. -->

- [-] AI: add the approved categories and reclassify the documents they cover

  add the approved categories with `specviber_lookups action=add` and reclassify the documents they cover (INITIAL_CLASSIFY Phase C.2). Record any declined additions and the affected documents and missing fields in this spec and the report. Drop only work actually removed by that decision; keep real AI follow-up open. If only a user decision can resolve the gaps, add a separate `@user` decision row with the affected documents, missing fields, concrete options and what it blocks, then set the spec to `waiting`. A chat answer is enough; record it before checking that row. Classification remains incomplete until the gaps are resolved.

## Phase 4 — Apply + relations (following INITIAL_CLASSIFY Phase D)

- [x] AI: verify that Phase 3's `doc_type`/`areas`/regular `doc_status`/`summary` have already been published through batch updates; then run `specviber_review action=apply_session` — this copies only assessment fields (`quality`, `relevance`, `needed_action`, and possible archive action)
- [x] AI: build a `specviber_batch op=relate` batch for cross-document references collected during Phase 3. **`relation_type` MUST come from the locked set:** `supersedes`, `depends_on`, `overlaps`, `part_of`, `references`, `conflicts`, `result`. Submit the batch.

## Phase 5 — Report + final check (following INITIAL_CLASSIFY Phase E)

- [x] AI: run `specviber_review action=stats` with the Phase 3 session label; use `unreviewed_project_docs` for onboarding and report `unreviewed_system_docs` separately
- [x] AI: write `docs/reports/INITIAL_CLASSIFICATION_<date>.md` with:
  - Counts by area and doc_type
  - Taxonomy extensions added during the run (which ones, why, and which document cluster triggered them)
  - Remaining documents that do not fit (if the user chose not to extend the taxonomy for them)
  - Clusters of overlapping documents that may warrant a merge task
- [x] AI: register the complete report in one call — `specviber_batch op=register` with `doc_type: "report"`, `doc_status: "completed"`, `areas`, `quality`, `relevance`, `needed_action: "none"`, `summary`, and `relations: [{ target_doc_id: <this spec id>, relation_type: "result" }]`. The report must be classified when registered; otherwise it becomes the next gap itself.
- [x] AI: run `specviber_dashboard ids_only=1 needs_classification=1` and record the final classification state

  run `specviber_dashboard ids_only=1 needs_classification=1` once after report registration. If documents remain, list their IDs and missing fields, perform available AI follow-up and keep that work open. If only a user decision remains, use the separate `@user` decision row described above and set `waiting`; do not repeat the same check without changed input. `not_assessed` does not make the queue empty. Only an empty queue with completed work permits final approval. Write the report's D-ID and link and the actual result under the approval row below.
- [x] @user **Approve the final result** — the AI summarizes the result in chat, offers the report as optional reading and records the result directly below this row. Reply OK to approve, or say what to fix.

  **Decision:** Approve the completed classification and document links so the onboarding can close. The topics and document classifications can be adjusted later.

  **Result:** The four starting documents and both onboarding deliverables fit the approved topics. The references and dependencies are in place. The final check after registering the report returned zero project documents needing classification. The README's broken reading links are recorded for a minor update.

  Optional reading: D237 — [Initial document classification for slack_star](https://app.specviber.com/specviber.html?workspace_id=27&doc_id=237&reading_mode=1).

  **Approval:** The user approved the completed classification and document links in chat.

**Closing:** complete and check the real work and verification rows, then obtain the final user approval. Inspect the current checklist before changing status. Commit and push file changes as the project instructions require. Only when every required row is resolved and classification is complete, set `doc_status: "done"` with `specviber_batch op=update`, add a short outcome note and verify the final status with `specviber_doc_inspect`. Remaining AI work requires `in_progress`; only user-owned work remaining requires `waiting`. Status closure is not a checkbox and never needs a premature check.

For a small project, the report can be short; retain the decisions, remaining gaps and verification without inventing categories or extra documents to meet a quota.

---

*Spec template shipped with the SpecViber client. Definitions live in the INITIAL_CLASSIFY recipe and lookup-taxonomy reference. The installation prompt selects the template by workspace mode: INITIAL for new projects (greenfield), RETROFIT_ONBOARDING_TEMPLATE for existing projects (brownfield).*
