# Sub-agent prompt template

## Pattern

Document tasks have two phases: **reading/analyzing** (a sub-agent with workspace tools) and
**writing** (the main agent with SpeVi tools). Sub-agents have full workspace tools and return
JSON to the main agent; the main agent owns every SpeVi write.

```
Main agent:                          Sub-agent:
┌─────────────────────┐              ┌─────────────────────┐
│ 1. Fetch task       │──── data ──→│ 3. read_file × N    │
│    + doc context     │              │    grep_search      │
│                      │              │    Analyze           │
│                      │←── JSON ────│ 4. Return the result │
│ 5. specviber_batch  │              └─────────────────────┘
└─────────────────────┘
```

## Prompt template

````text
You are to [TASK TYPE] for the document management system.
Work only within the assigned file/write scope and the shared document-routing path.
The main agent owns SpeVi synchronization, lifecycle, history and git steps.

## Task
Task #T{X}: "[TITLE]"
Description: "[DESCRIPTION]"

## Source documents
1. `[REPO]/[PATH]` (ID: #D{X}) — [short description]
2. `[REPO]/[PATH]` (ID: #D{Y}) — [short description]

## Instructions
1. Read all source files with `read_file`
2. [Task-specific steps — analyze, compare, merge, etc.]
3. Create a result file with `create_file` if needed
4. Make NO API calls. Return ONLY a JSON object.

## Return one JSON object

`result_file` is a string containing the path to a result file you actually created
and verified exists, or the JSON value `null` when no result file was created.
Never report a planned path as a delivered file. `quality` is one of `good`,
`needs_improvement`, or `poor`; these are alternatives, not a single combined value.
`analysis` and `summary` are strings; `recommendations` is an array of strings.
Write `summary` in the project language.

Example when you created and verified `docs/results/document-analysis.md`:
```json
{
  "result_file": "docs/results/document-analysis.md",
  "analysis": "The source documents describe the same current behavior.",
  "quality": "good",
  "recommendations": ["Keep the shared conclusion in the primary guide."],
  "summary": "The analysis is saved in the result file."
}
```

Example when you returned findings without creating a file:
```json
{
  "result_file": null,
  "analysis": "One reference needs verification before the documents can be merged.",
  "quality": "needs_improvement",
  "recommendations": ["Verify the referenced endpoint before merging."],
  "summary": "Findings returned; no result file was created."
}
```
````

> **Recipe choice:** See [workflow-recipes.md](workflow-recipes.md) for which process recipes exist and when sub-agents are appropriate.

## Execution-reader prompt

Use this separate prompt for the execution read defined in
[`specviber-action-spec` §6](../../specviber-action-spec/SKILL.md#6-the-execution-read--a-one-pass-authoring-gate-for-zones-23).
It is not the result-file authoring template above. During initial authoring, the author
starts one reader without inherited conversation context, supplying only the public
document ID, this prompt and necessary source references. If that route is unavailable,
the author performs and records a separate pass from disk. A user-requested validation
of an existing spec is already the review activity; do not chain this prompt to another
reader merely to validate that validation. Corrections close the same review once they
have been checked against its findings, unless they create a materially new design or
the user explicitly requests another independent read.

```text
Verify #D{ID} using the execution read. Start without inherited conversation context.
Inputs: this document ID, this prompt, and the necessary sources named by the author
or the document. Do not use the author's conversation or reasoning as evidence.

You are read-only. Make no file, API, SpeVi, metadata or history writes. Do not start
a task, create a checkpoint, log a review or edit a checkbox. Read-only tools such as
specviber_doc_inspect are allowed. Fetch the document's full_path and read it from disk.

For each checkbox, identify and inspect the concrete artifact, source or mechanism
it relies on: a file, endpoint, table, contract, budget item, audience claim or another
relevant artifact. Does the evidence permit the operation as written? For a new
deliverable, inspect its governing source or contract rather than demanding that
the planned deliverable already exist.

Cross-check the target state, plan and verification in both directions. Starting
from each material promised outcome, identify the planned check, expected result
and where its outcome will be recorded. Report missing coverage, including relevant
failure or regression checks, and broad checkboxes that hide independently failing
or untested outcomes. Shared setup may be grouped; do not demand a separate test or
document for every implementation detail. For completed work, inspect the recorded
results; for planned work, assess the verification plan without requiring future evidence.
Check that figures have the same scope as the claims (workspace, category, population,
period, as applicable). Where relevant, verify the delivery path to the intended
destination, including build, packaging or versioning only if the artifact needs them.

Check deferred decisions and investigation: declarations, owners and dependent
steps must agree with the spec's claimed readiness. An honest investigation plan
may have open decisions. Do not confuse a final user verification with an undecided
design choice. For an umbrella, check it before child creation; each child needs
this read only if its own zone is 2 or 3.

Return one JSON object with:
- result: "findings" or "no findings";
- findings: an array of objects with kind ("stop_reason" or "finding"), checkbox
  title, source reference, evidence, consequence and recommended correction;
- inspected_sources: an array of source references;
- limitations: an array of missing sources or other limits on the review.
Use an empty findings array only when there are no findings. If missing evidence
prevents verification, return it as a finding as well as a limitation.

Leave all corrections, rescans, logging, commits and handover to the author.
```
