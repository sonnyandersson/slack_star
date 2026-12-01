# Task tags — group, filter and verify a batch of tasks

> Reference file for `.github/skills/specviber-doc-manager/SKILL.md`

A **tag** is a free-text label on a task. Tags are the only mechanism in SpeVi
for holding *several* tasks together as one shared work session — a review round,
a sprint, a cleanup effort across an area. The tag gives three things that are otherwise missing:

| What the tag gives | Why it matters |
|---|---|
| **Grouping** | A batch of tasks can be created in one call and found again as a unit |
| **Filtering** | `specviber_task { tag }` fetches the whole group, with linked docs |
| **Verification** | The group counts as finished only once no task in it is still open |

A tag is therefore not metadata about the *content* — that is what areas and doc_type do.
The tag says which **work session** the task belongs to.

> Tags sit on **tasks**, never on documents. A document is attached to the work session
> indirectly, by being linked to a tagged task (`doc_ids` + `doc_roles`).

---

## 1. Create a tagged group

Two patterns, with different granularity. Choose according to how the work is to be reported.

### Pattern A — one task per document (fine-grained)

Gives a row of its own in kanban per document. Use it when every document must be
possible to close, comment on and verify separately.

```json
{ "operations": [
  { "op": "task", "title": "Review the session spec", "task_type": "review", "priority": "medium",
    "doc_ids": [5],  "doc_roles": ["affected"], "tags": ["review-auth-2026-02"] },
  { "op": "task", "title": "Review the login flow", "task_type": "review", "priority": "medium",
    "doc_ids": [12], "doc_roles": ["affected"], "tags": ["review-auth-2026-02"] },
  { "op": "task", "title": "Review the token document", "task_type": "review", "priority": "medium",
    "doc_ids": [33], "doc_roles": ["affected"], "tags": ["review-auth-2026-02"] }
]}
```

### Pattern B — one collective task with all the documents (coarse-grained)

Gives **one** kanban row for the whole session. Use it when the work is one coherent
walkthrough and nobody wants to see ten cards for the same thing.

```json
{ "op": "task", "title": "Review all auth documents", "task_type": "review",
  "doc_ids": [5, 12, 33], "doc_roles": ["affected", "affected", "affected"],
  "tags": ["review-auth-2026-02"] }
```

> **The tag is valuable even on a single task.** It becomes the anchor that lets
> follow-up tasks be attached to the same session later.

---

## 2. Change tags on an existing task

Via `specviber_batch` with `op: "task_update"`:

| Field | Effect |
|---|---|
| `"add_tag": "sprint-3"` | Adds one tag. A duplicate is silently ignored. |
| `"add_tags": ["sprint-3", "auth"]` | Adds several. |
| `"remove_tag": "sprint-2"` | Removes one tag. |
| `"set_tags": ["sprint-3", "auth"]` | **Replaces the entire tag set** — everything else is removed. |

```json
{ "operations": [
  { "op": "task_update", "id": 42, "add_tags": ["sprint-3", "auth"] },
  { "op": "task_update", "id": 43, "remove_tag": "sprint-2" }
]}
```

> `set_tags` is destructive. If you only want to add to the set — use `add_tag`/`add_tags`.

---

## 3. Read the group

```
specviber_task   { tag: "review-auth-2026-02" }                 # tasks + linked docs
specviber_task   { tag: "review-auth-2026-02", content: true }  # + file content for the linked docs
specviber_search { task_tag: "review-auth-2026-02" }            # only the documents, as document cards
```

**Choose the right one of the two:** `specviber_task` when you are working with the *tasks*
(status, comments, closing). `specviber_search` when you are working with the *documents*
and the task was only the way in.

`content: true` fetches the file content in the same response — it saves one round trip per
document when you are going to read everything in the group anyway. Omit it for large groups.

### ⚠️ The tag filter does not hide closed tasks

`specviber_task { tag: X }` returns **all** statuses, including `done` and
`cancelled`. That is deliberate — you want to see the whole session, not just what is left
of it. But it means the length of the response says nothing about how much remains:
**read `task_status` per row.** The MCP tool exposes no status filter together
with `tag`, so you do the filtering yourself in the response.

---

## 4. Verify that the group is finished

A work session is finished when **no** task in the group is open. Run:

```
specviber_task { tag: "review-auth-2026-02" }
```

and go through `task_status` per task:

| Status in the group | Means |
|---|---|
| `done` / `cancelled` | Closed — does not count as remaining |
| `waiting` | **Not finished.** Waiting on a human — report who, and on what |
| `todo` / `in_progress` / `backlog` | Remaining work |

Never report a tagged session as closed without having listed the tasks that are
still open. "I ran through the tag" is not a verification — the list is.

---

## 5. Tag conventions

- **Format:** `{purpose}-{area}-{date}`, e.g. `review-auth-2026-02`, `cleanup-billing-2026-05`
- **Short, lowercase, hyphens** as the separator — no spaces, no capitals
- **Include the date** when the tag represents a bounded batch or sprint.
  Without a date, `review-auth` gets reused over time and stops grouping anything.
- **Reuse an existing tag** rather than inventing a near-identical one. Tasks that
  belong to the same session but got different tags cannot be verified as one group.

---

## 6. Entry point in the web UI

In the statistics tab, you can use filters to select a set of documents and then create tagged
tasks directly from the results:

| Button | Does | Corresponds to |
|---|---|---|
| 🏷️ **Create task with tag** | One task with all the filtered documents linked | Pattern B above |
| 📋 **One task per doc** | One task per document, all with the same tag | Pattern A above |

Both set the same tag on everything they create, so a group created in the UI can be
read and verified with `specviber_task { tag }` exactly like one created via batch.
