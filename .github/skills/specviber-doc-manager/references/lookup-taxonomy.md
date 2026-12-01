# Lookup taxonomy — fixed vs flexible (what may be changed, what may not)

> **Quick answer:** Before you, as an AI agent, propose new lookup values or delete existing ones — check in the table below which level the category belongs to. Never modify Level 2a values. Propose Level 2b extensions only with a clear project rationale. Level 3 is open (but always via @user confirmation).
>
> A companion to `metadata-values.md` — that file lists the *values*, this one lists the *rules*.

## Three levels of fixedness

| Level | Meaning | Example | Who changes it |
|---|---|---|---|
| **1 — DB-enforced ENUM** | Column type; the DB refuses to deviate | `org_plan_enum`, `billing_status_enum` | Only via a migration |
| **2a — Fully locked** | The entire vocabulary is used by code/skills; no extensions are meaningful | `doc_status`, `task_status`, `relation_type`, `quality`, `priority` | Never — change the code or the skip flow, not the taxonomy |
| **2b — Locked core + extensions** | A specific subset is locked; the project may add to it | `doc_type`, `task_type`, `needed_action` | AI may propose *extensions*, never change the core |
| **3 — Fully flexible** | The whole category is project-specific | `area_group`, `app_area`, `default_status`, all labels/colors | The project designs freely |

## Per-category catalog

| Category | Level | Locked core (if 2b) / Default set (if 3) | May it be extended? |
|---|---|---|---|
| `doc_status` | 2a | not_assessed, draft, active, completed, outdated, archived, backlog, todo, in_progress, waiting, done, cancelled | No |
| `task_status` | 2a | backlog, todo, in_progress, waiting, done, cancelled | No |
| `relation_type` | 2a | supersedes, depends_on, overlaps, part_of, references, conflicts, result | No |
| `doc_role` | 2a | source, result, affected | No |
| `quality` | 2a | A, B, C, D | No |
| `relevance` | 2a | critical, high, medium, low, none | No |
| `priority` (task/action spec) | 2a | critical, high, medium, low | No |
| `doc_type` | 2b | action_spec, spec, guide, description, plan, policy, report, log, contract, decision, test_doc | Yes, with a caveat |
| `task_type` | 2b | investigate, implement, review, update, bugfix, audit, rewrite, merge, archive, delete, split, create | Yes, with a caveat |
| `needed_action` | 2b | none, minor_update, update, rewrite, archive, delete, merge, split *(locked)*; review *(shipped default, not locked)* | Yes, with a caveat |
| `area_group` | 3 | development, product, operations, business, legal, internal, user_facing, project_admin, architecture *(starter set, skip or rename freely)* | Yes |
| `app_area` | 3 | *(no shipped default set — seeded per project, ask `specviber_lookups { category: "app_area" }`)* | Yes |
| Labels (`label_sv`, `description`, `icon`, `color`, `sort_order`) | 3 | — | Yes, on Level 2 rows too |
| `is_active` | 3 | — | Yes, on Level 2 rows too (deactivate instead of deleting) |
| `default_status` per `doc_type` | 3 | — | Yes, the project may adjust it |

**Use the vocabulary for the field being written.** Task/action-spec `priority` uses `critical/high/medium/low`. The review layer's `ai_priority` uses `p1/p2/p3/p4`; `specviber_review` calls that parameter `priority`. It is a separate field, not the workspace `priority` lookup.

**Needed-action compatibility:** `review` (an assessment still to perform) and `minor_update` (a small known change) are different intentions, and the product vocabulary ships both. `review` is the default for a new document, so it is shipped as a default row but outside the locked core: a project may deactivate it. The core table describes product taxonomy policy, not a guarantee that every workspace has every row active. Read `specviber_lookups { category: "needed_action" }` for the target workspace before writing or filtering, and use its active values. Never replace `review` with `minor_update`, or the reverse, merely to align spelling. Preserve the finding in review notes if no active value expresses it. `save` may keep any proposal, but `apply`/`apply_session` publish review `ai_action` only when it is an active value in the document's workspace; otherwise they return 422 `review_action_not_available` and apply nothing.

## AI behavior per level

### Level 2a — Fully locked

- ❌ Never propose new values, even if they "would be useful"
- ❌ Never propose deleting or renaming existing values
- ✅ Label (`label_sv`), description, icon, color, sort_order, is_active may be relabelled/adjusted if the user explicitly asks for it
- 🛑 If a doc does not fit any existing value in a 2a category → STOP and flag it; do not try to invent one

### Level 2b — Locked core + extensions

- ❌ Never propose deleting locked-core values
- ❌ Never propose renaming locked-core values
- ✅ May propose *new* values if the project has a clearly recurring need that the existing values do not express
- ⚠️ When you propose an extension: explain that new values do not trigger the built-in lifecycle/recipe flow (lifecycle_class auto-derivation, default_status mapping, recipe trigger). They exist, but are "passive" in the system
- ✅ Label/description/icon/color may be relabelled on all rows

### Level 3 — Fully flexible

- ✅ Propose new values freely, based on the project's content
- ✅ Propose deactivating (`is_active=false`) starter-set values that do not suit the project (rather than deleting them)
- ✅ Propose renaming or regrouping area_group → app_area mappings
- ⚠️ Always via @user confirmation before `specviber_lookups action=add`
- ⚠️ FK order: create the new `area_group` *before* the new `app_area` that references it

## Permitted `specviber_lookups` actions per level

The table states both the actual backend enforcement and the stricter AI policy. "AI must refrain" means the endpoint can technically accept the call, but the agent must not make it without a separate product decision. The Level 3 column applies to workspace-owned rows; the product-owned `spevi_system` group and area are exceptions and must never be modified by the agent.

| Action | Level 2a | Level 2b | Level 3 |
|---|---|---|---|
| `add` | ❌ AI must refrain; the backend has no category lock | ✅ Only a justified extension, with @user | ✅ Permitted with @user |
| `replace` (replace the usage of one value) | ❌ The backend rejects a locked source row | ❌ The backend rejects locked core; ✅ an extension with @user | ✅ `app_area` with @user; not supported for `area_group` |
| `update` (`label_sv`, `description`, `color`, `icon`, `sort_order`, `is_default`, `default_status`, `lifecycle_class`, `lifecycle_filter`, `area_group`) | ✅ Permitted with @user | ✅ Permitted with @user | ✅ Permitted with @user |
| `toggle_active` | ✅ Permitted with @user (deactivate rather than delete) | ✅ Permitted with @user | ✅ Permitted with @user |
| `reorder` | ✅ Permitted with @user | ✅ Permitted with @user | ✅ Permitted with @user |
| `bulk_set` | ⚠️ The backend does not gate locked rows; follow the `add`/`update` policy above | ⚠️ The backend does not gate locked rows; follow the `add`/`update` policy above | ✅ Permitted with @user |
| `delete` | ❌ The backend rejects a locked row | ❌ The backend rejects locked core; ✅ an unused extension with @user | ✅ An unused, unlocked row with @user (but prefer `is_active=false`) |

> **Backend status:** `is_system_locked` is a row lock. `api/docs/lookups.php` checks it for `replace` and `delete`. `update` can never change `value` or `category`: they are not in the field whitelist, whether or not the row is locked. On locked rows, `update` can change `label_sv`, `description`, `color`, `icon`, `sort_order`, `is_default`, `default_status`, `lifecycle_class`, `lifecycle_filter` and `area_group`; `is_active` is changed via `toggle_active` or `bulk_set`. Changes to `lifecycle_class`/`lifecycle_filter` affect which status flows the doc types allow. `add` and `bulk_set` have no row-lock check, so the level rules for them are enforced as AI discipline. Ordinary workspace-owned Level 3 rows are unlocked, but the product-owned `spevi_system` group and area are locked special cases; scan enforces their system-owned fields, and `lookups.php` additionally has special color rules for the group.

## Icon choice

Always fetch the current product-generic vocabulary with `specviber_lookups { action: "vocabulary" }` before you propose or write lookup icons. Choose by meaning, avoid the same icon on siblings when a suitable free icon is available, and use the group icon when no area icon of its own fits. The response contains Swedish/English labels, themes, keywords and the fixed area-group palette.

`icon` stores the emoji key, not the Lucide name. A safe emoji outside the vocabulary is accepted and is shown as an emoji fallback, but the value must be exactly one Unicode grapheme (at most 10 code points), with no control characters or HTML metacharacters. `color` belongs to `area_group`; `app_area` inherits the group's color.

## Mid-run extension flow

When the AI, during classification, hits a doc that does not fit any seeded area:

1. **No silent fallback** to `general` or another wrong-but-close value
2. **No silent add** of a new lookup
3. **Defer:** save the review with the field left empty + explanatory notes
4. **Continue the queue** — the don't-fits accumulate
5. **At a breakpoint** (~30 deferred, or the end of Phase C): **cluster them**, propose *one combined* taxonomy extension to the user, wait for confirmation
6. **After confirmation:** seed via `specviber_lookups action=add`, reclassify the deferred subset (Phase C.2)

Document every extension in the Phase E report, so that an audit trail exists.
