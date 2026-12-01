# Metadata values and Lookups API — Detailed reference

## doc_status
| Value | Meaning |
|---|---|
| not_assessed | Not assessed (default) |
| draft | In progress (living) |
| active | Current and correct (living) |
| completed | Finished, does not need updating |
| outdated | Out of date, needs updating |
| archived | Archived, kept |
| backlog | Task-lifecycle work awaiting prioritization |
| todo | Task-lifecycle work ready to start |
| in_progress | Task-lifecycle work started |
| waiting | Task-lifecycle work waiting on a person or dependency |
| done | Task-lifecycle work finished |
| cancelled | Task-lifecycle work cancelled |

These are the combined document-status vocabulary, not states valid for every document.
Action specs use the task lifecycle. Living documents use `not_assessed`, `draft`, `active`,
`completed`, `outdated` and `archived`; one-time documents cannot use `active`/`outdated`, and
decisions cannot use `completed`. Read the target workspace's type/lifecycle configuration
before a write; [lookup taxonomy](lookup-taxonomy.md) defines permitted changes to that configuration.

## quality
`A` (excellent) | `B` (good) | `C` (acceptable) | `D` (poor) | null (not assessed)

## relevance
`critical` | `high` | `medium` | `low` | `none` | null (not assessed)

## needed_action

Use the active values returned by `specviber_lookups { category: "needed_action" }`
for the target workspace. The product vocabulary contains `none`, `review`, `minor_update`,
`update`, `rewrite`, `merge`, `split`, `archive`, `delete`; `review` is the default for a
new document. `review` requests an assessment; `minor_update` requests a small known
change. Do not convert one into the other. A workspace may have deactivated or added
values, so the lookup response is the authority. See [taxonomy compatibility](lookup-taxonomy.md)
before applying review `ai_action` to this field.

## priority and review priority

| Entity / field | Values | Write parameter |
|---|---|---|
| Task `priority` | `critical`, `high`, `medium`, `low` | batch `task`/`task_update`: `priority` |
| Action-spec `priority` | `critical`, `high`, `medium`, `low` | batch document `update`: `priority` |
| Review `ai_priority` | `p1`, `p2`, `p3`, `p4` | `specviber_review`: `priority` |

Ordinary documents do not have business priority. The review field does not share
the task/action-spec lookup, despite the tool parameter having the same name.

## task-document role

`source` | `result` | `affected` — use these in `doc_roles[]`, `doc_role` or a linked
document's `role`. Document relation types such as `references` belong to another field.

## doc_type (types — can have several)

Locked core: see the catalog in [`lookup-taxonomy.md`](lookup-taxonomy.md) (Level 2b — the project may extend, never change the core).

## app_area (areas — can have several)

**No fixed list.** `app_area` is Level 3 — entirely project-specific and seeded per workspace. Always ask the runtime instead of guessing:

```
specviber_lookups { category: "app_area" }
```

## area_group (grouping of areas — 2-level structure)

Starter set and rules for what may be changed: [`lookup-taxonomy.md`](lookup-taxonomy.md). The actual grouping in a given workspace is fetched with `specviber_lookups { category: "area_group" }` — the area_group → app_area mapping is designed by the project.

**Filtering with area_group:**
```
GET doc-context.php?area_group=product&content=1&format=md
GET dashboard.php?ids_only=1&area_group=architecture
GET dashboard.php?ids_only=1&area_group=business&status=active
```

## Lookups API — full reference

Endpoint: `api/docs/lookups.php` — all calls are workspace-scoped.

**Categories:** `doc_type`, `app_area`, `area_group`, `doc_status`, `needed_action`, `quality`, `relevance`, `task_type`

| Action | Method | Description |
|--------|-------|-------------|
| *(list)* | GET | All lookup values with `doc_count`. Filters: `?category=X`, `?include_inactive=1` |
| `add` | POST | New value. Requires `category`, `value`. Optional: `label_sv`, `icon`, `description`, `default_status`, `lifecycle_class`, `area_group` |
| `update` | POST | Update fields: `{id, fields: {label_sv, description, icon, ...}}` |
| `rename` | POST | Change only the label: `{id, label_sv}` |
| `delete` | POST | Delete (only if `doc_count=0`): `{id}` |
| `replace` | POST | Migrate all docs: `{category, old_value, new_value}` — handles the M:N tables |
| `toggle_active` | POST | Turn off/on: `{id}` |
| `reorder` | POST | Change the order: `{items: [{id, sort_order}, ...]}` |
| `bulk_set` | POST | AI configuration: add/update many at once |
| `orphans` | POST | Find docs with values that are missing from the active lookups |

**`bulk_set` — configure workspace lookups in bulk (AI-optimized):**
```json
{"action": "bulk_set", "values": [
  {"category": "app_area", "value": "coaching", "label_sv": "Coaching", "icon": "🎯", "description": "Coaching features", "area_group": "product"},
  {"category": "doc_type", "value": "tutorial", "label_sv": "Tutorial", "icon": "📖", "lifecycle_class": "living", "default_status": "draft"}
]}
```

**`orphans` — find documents with invalid classification values:**
```json
{"action": "orphans"}
// → {"total_orphans": 2, "summary": [{"category": "doc_type", "value": "other", "count": 2, "doc_ids": [282,283]}]}
```
Use it after deactivating/removing lookup values — it finds docs that need to be reclassified.
