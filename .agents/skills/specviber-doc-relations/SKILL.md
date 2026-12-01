---
name: specviber-doc-relations
description: >-
  Document relationship analysis and consolidation skill for SpeVi.
  Identifies document chains (analysis → spec → report → fix → guide),
  detects overlaps and conflicts between documents, provides strategies
  for merging, absorbing, and splitting documents, coverage gap analysis,
  and sub-agent prompt templates for relationship mapping and consolidation.
  Use when analyzing how documents relate to each other or consolidating
  redundant documentation.
user-invocable: false
---

# 🔗 Skill: Document Relations & Consolidation (Doc Relations)

## Overview

This skill is used by sub-agents that are to **find links between documents, identify overlaps and consolidate doc chains** into coherent living documents. It addresses the largest structural problem there is: hundreds of documents with no clear relations.

> **Terminology:** See [the `specviber-terminology` skill](../specviber-terminology/SKILL.md) for shared terms.

Apply [Document routing](../../../.specviber/shared-instructions.md#document-routing) first. Analysis may return proposed relations without writing them; consolidation and follow-up writes require the corresponding normal document assignment.

**Complements:**
- [`specviber-doc-manager`](../specviber-doc-manager/SKILL.md) — API tooling (relations, tasks, batch)
- [`specviber-doc-audit`](../specviber-doc-audit/SKILL.md) — assessment (quality, staleness per doc)
- [`specviber-doc-writer`](../specviber-doc-writer/SKILL.md) — authoring (templated output)
- This skill — links (how docs hang together and how they should be consolidated)

### When this skill is used

| Situation | Example |
|---|---|
| Area review with overlap | "8 docs about auth — which ones belong together?" |
| Doc chain identification | "analysis → spec → report → fix → fix — consolidate" |
| Merge task | "Merge these overlapping docs" |
| Gap analysis | "Which code has no documentation?" |
| Cross-repo links | "A doc in repo A references an API in repo B — is that still true?" |

---

## 🧬 Document lifecycles

### The typical doc chain

A feature often generates a chain of documents over time:

```
1. analysis    — "Should we build this?"
2. spec        — "This is how it should work"
3. plan/todo   — "Tasks to be done"
4. report      — "It is built now"
5. fix_summary — "The bug we found"
6. fix_summary — "Yet another bug"
7. guide       — "This is how you use it"
```

**The problem:** All 7 docs live in parallel with no link between them. Information is duplicated and contradicts itself.

**The solution:** Identify the chain → consolidate into 1–2 living docs → archive the rest.

### Consolidation rule

| Doc in the chain | What happens on consolidation |
|---|---|
| **analysis** | Valuable insights → extract into "Background" in the guide/spec. Archive the original. |
| **spec** | If implemented → move the requirements list into a spec marked `completed`. Keep it as a reference OR merge it with the guide. |
| **plan/todo** | If all tasks are done → archive. If ongoing → update. |
| **report** | One-off document → archive, extract any lessons learned into the guide. |
| **fix_summary** | Rarely relevant after >3 months → archive. If it is a recurring-pattern bug → add it to the troubleshooting section of the guide. |
| **guide** | **The primary living document** — everything should lead here. |

**Rule of thumb:** A feature should have **at most 2 living docs**: a *guide* (how-to) and a *spec/architecture* (why/how it works).

---

## 🔍 Finding links

### Strategy 1: Search on feature terms

Every feature has key terms that appear in the related docs. **Search in the source material's language, using relevant synonyms, regardless of the instruction language.**

For example, this generic licensing search uses four concepts. Pick the terms found in the material, and search both languages when the sources are mixed:

| Concept | English source terms | Swedish source terms |
|---|---|---|
| License | license, licensing | licens, licensiering |
| Cost | cost, price | kostnad, pris |
| Subscription | subscription | abonnemang |
| Billing | billing, invoicing | fakturering |

```
Feature: "Licensing system"
Terms in English sources: license, licensing, cost, price, subscription,
                         billing, invoicing
Terms in Swedish sources: licens, licensiering, kostnad, pris, abonnemang,
                          fakturering
```

**Procedure:**
1. Identify 5–10 key terms for the topic in the source material's language
2. Search in SpeVi: `specviber_search { q: "license" }` for English material; use `{ q: "licens" }` for Swedish material
3. Search with alternatives for the same concepts: `{ q: "subscription" }`, `{ q: "cost" }`, `{ q: "billing" }` in English material; `{ q: "abonnemang" }`, `{ q: "kostnad" }`, `{ q: "fakturering" }` in Swedish material
4. Collect all the doc IDs that match
5. Fetch the full context: `specviber_search { ids: "X,Y,Z", content: true }`

File names, symbols, dates and document IDs in the strategies below are source data: search their actual spelling, without translating them.

### Strategy 2: Search on file names

Docs that describe the same code files are probably related:

```
# Which docs mention SessionManager?
grep_search: "SessionManager" (in all .md files)

# Which docs mention auth.php?
grep_search: "auth.php" (in all .md files)
```

**If 3 docs all reference `AuthService.php` → probably overlaps/part_of.**

### Strategy 3: Time sequence

Docs about the same topic are often created in sequence:

```
2026-01-15: LICENSE_ANALYSIS.md          (analysis)
2026-01-20: LICENSE_SPEC.md              (spec based on the analysis)
2026-01-25: LICENSE_IMPLEMENTATION.md    (report on the implementation)
2026-01-28: LICENSE_FIX_SESSION.md       (bug fix)
2026-02-01: LICENSE_COST_ANALYSIS.md     (extended analysis)
```

**If docs about the same topic fall within 2 weeks of each other → probably a chain.**

---

## ⚖️ Relation classification — decision tree

Once you have found two related docs, determine the relation type:

```
Doc A and Doc B are about the same topic
│
├── Is Doc A a newer version of Doc B?
│   └── YES → A supersedes B
│       (A replaces B, B can be archived)
│
├── Does Doc A have to exist for Doc B to make sense?
│   └── YES → B depends_on A
│       (B depends on A, both stay alive)
│
├── Do they describe the same thing from different angles?
│   └── YES → overlaps
│       → Should they be merged?
│           ├── YES → use the existing merge owner; create a task only for separate follow-up
│           └── NO → an overlaps relation, document why both are needed
│
├── Is Doc A part of a larger Doc B?
│   └── YES → A part_of B
│       (e.g. PART1/PART2, or a sub-guide + the main guide)
│
├── Does Doc A merely mention Doc B in passing?
│   └── YES → A references B
│       (weak link, no action needed)
│
└── Does Doc A say something that CONTRADICTS Doc B?
    └── YES → conflicts
        → Investigate which is right within the existing work; use a task if separate follow-up is needed
```

See **Relation Types** in [specviber-terminology](../specviber-terminology/SKILL.md).

---

## 🔀 Consolidation strategies

### Strategy A: Merge (2–3 docs → 1)

**When:** Docs with an `overlaps` relation that cover the same topic.

**Steps:**
1. Identify the **primary doc** (best quality, most complete)
2. Read all the docs — mark the unique sections in each one
3. Create a new merged doc with the template from [`specviber-doc-writer`](../specviber-doc-writer/SKILL.md)
4. Take the best from each doc:
   - The best-structured explanations
   - The most current code examples
   - The most accurate file references
5. Register the new doc with inline `supersedes` relations to the old docs
6. Mark the old docs for archiving using a status valid for each document's lifecycle (`outdated` is not valid for one-time reports/logs)

**Output batch ops:**
```json
[
  {"op": "register", "repo": "...", "file_path": "docs/MERGED_DOC.md", "title": "...", "doc_status": "active", "summary": "...", "areas": [...], "types": [...], "relations": [{"target_doc_id": OLD_1, "relation_type": "supersedes"}, {"target_doc_id": OLD_2, "relation_type": "supersedes"}]},
  {"op": "update", "id": OLD_1, "fields": {"doc_status": "outdated", "needed_action": "archive"}},
  {"op": "update", "id": OLD_2, "fields": {"doc_status": "outdated", "needed_action": "archive"}},
  {"op": "log", "doc_id": OLD_1, "action": "reviewed", "comment": "Replaced by MERGED_DOC.md"},
  {"op": "log", "doc_id": OLD_2, "action": "reviewed", "comment": "Replaced by MERGED_DOC.md"}
]
```
The example assumes living source documents; select lifecycle-valid statuses for other types. The register call creates its known relations inline. Use separate `relate` operations only for relations discovered later.

### Strategy B: Absorb (1 primary + 1–N supporting docs)

**When:** A guide exists, but fix_summaries/reports hold relevant information that has not been incorporated.

**Steps:**
1. Update the primary doc with the information from the supporting docs
2. Add the missing sections (troubleshooting, edge cases)
3. Archive the supporting docs
4. Create `supersedes` relations

### Strategy C: Split (1 large → 2–3 focused)

**When:** A doc of >500 lines mixes topics (e.g. analysis + spec + plan in the same file).

**Steps:**
1. Identify the natural break points (topic shifts)
2. Create new docs per topic with the right doc_type template
3. Add cross-references in every new doc
4. Mark the original as `outdated`
5. Create `part_of` relations: the new ones → (an index doc, if there is one)

---

## 🤖 Sub-agent prompt templates

### Template: Relation analysis for an area

```
You are to MAP THE RELATIONS between documents within "[AREA]" in SpeVi.

## Documents to analyze
[LIST OF DOCS — id, file path, doc_type, summary]

## Instructions

1. Read ALL the documents with `read_file`
2. For every pair of documents, assess:
   - Are they about the same topic/feature? → a potential relation
   - Does the content overlap? → `overlaps`
   - Does one replace the other? → `supersedes`
   - Is one part of the other? → `part_of`
   - Do they contradict each other? → `conflicts`
3. Identify doc chains (analysis → spec → report → fix sequences)
4. Identify consolidation opportunities:
   - Which docs can be merged?
   - Which one should be the "primary living doc" per topic?
   - Which ones can be archived?
5. List the important code files for the area and use `grep_search` to check whether
   any doc covers each one. Report the files with no dedicated documentation (gaps)
6. Make NO API calls

## Return:
{
  "area": "[AREA]",
  "doc_chains": [
    {
      "feature": "feature-name",
      "chain": [
        {"doc_id": X, "role": "analysis", "file": "...", "created": "date"},
        {"doc_id": Y, "role": "spec", "file": "...", "created": "date"},
        {"doc_id": Z, "role": "fix", "file": "...", "created": "date"}
      ],
      "primary_doc": X,
      "consolidation": "merge|absorb|keep_separate",
      "reason": "Why this strategy"
    }
  ],
  "relations": [
    {
      "source_doc_id": X,
      "target_doc_id": Y,
      "relation_type": "overlaps|supersedes|depends_on|part_of|references|conflicts",
      "note": "Justification"
    }
  ],
  "consolidation_tasks": [
    {
      "title": "Merge the [topic] docs",
      "task_type": "update",
      "tags": ["merge"],
      "priority": "medium",
      "description": "Detailed description...",
      "doc_ids": [X, Y, Z],
      "doc_roles": ["source", "source", "source"],
      "primary_doc_id": X
    }
  ],
  "coverage_gaps": [
    {
      "code_file": "path/file.php",
      "importance": "high|medium|low",
      "recommendation": "What should be documented"
    }
  ],
  "batch_ops": [
    {"op": "relate", "source_doc_id": X, "target_doc_id": Y, "relation_type": "overlaps", "note": "..."},
    {"op": "task", "title": "...", "task_type": "update", "doc_ids": [...], "doc_roles": [...], "tags": ["merge"], "description": "..."}
  ],
  "summary": "Summary"
}
```

### Template: Consolidation (merge task)

```
You are to CONSOLIDATE a doc chain into ONE living document.

## Source documents (in chronological order)
1. `[PATH]` (ID: X) — [type]: [short description]
2. `[PATH]` (ID: Y) — [type]: [short description]
3. `[PATH]` (ID: Z) — [type]: [short description]

## Primary document (best starting point): ID X

## Target doc_type: [guide / spec / architecture]

## Instructions

1. Read all the source documents with `read_file`
2. Identify:
   - The unique, valuable sections in each doc
   - Duplicated information (keep the best version)
   - Out-of-date information (verify with `grep_search`)
   - Contradictory statements (resolve the conflict — pick the one that matches the code)
3. Create a new document with the template for [TYPE] from `specviber-doc-writer`
4. Include everything that is unique and valuable — skip:
   - Debugging logs, temporary workarounds
   - Out-of-date file references
   - Duplicated text
5. Write the file with `create_file`
6. Make NO API calls

## Return:
Choose statuses valid for each source document's lifecycle; `outdated` in this example assumes living sources. Proposed batch operations are for the main agent to validate within the assignment before execution.
{
  "result_file": "full path to the new file",
  "sources_used": [
    {"doc_id": X, "sections_kept": ["Background", "Requirements"], "sections_dropped": ["Debug log"]},
    {"doc_id": Y, "sections_kept": ["Fix details"], "sections_dropped": ["Entire doc — all of it included in the troubleshooting section"]}
  ],
  "conflicts_resolved": [
    {"topic": "Config key X", "doc_X_says": "value A", "doc_Y_says": "value B", "code_says": "value B", "chose": "B"}
  ],
  "batch_ops": [
    {"op": "register", "repo": "...", "file_path": "docs/CONSOLIDATED.md", "title": "...", "doc_status": "active", "summary": "...", "areas": [...], "types": [...], "relations": [{"target_doc_id": X, "relation_type": "supersedes"}, {"target_doc_id": Y, "relation_type": "supersedes"}, {"target_doc_id": Z, "relation_type": "supersedes"}]},
    {"op": "update", "id": X, "fields": {"doc_status": "outdated", "needed_action": "archive"}},
    {"op": "update", "id": Y, "fields": {"doc_status": "outdated", "needed_action": "archive"}},
    {"op": "update", "id": Z, "fields": {"doc_status": "outdated", "needed_action": "archive"}},
    {"op": "log", "doc_id": X, "action": "reviewed", "comment": "Consolidated into CONSOLIDATED.md"},
    {"op": "log", "doc_id": Y, "action": "reviewed", "comment": "Consolidated into CONSOLIDATED.md"},
    {"op": "log", "doc_id": Z, "action": "reviewed", "comment": "Consolidated into CONSOLIDATED.md"}
  ]
}
```

---

*Related skills:*
- *`specviber-doc-manager` — API tooling, endpoints, batch ops*
- *`specviber-doc-audit` — assessment rubrics, audit workflows*
- *`specviber-doc-writer` — templates per doc type, quality requirements*
- *`specviber-doc-extract` — knowledge extraction from chat logs*
