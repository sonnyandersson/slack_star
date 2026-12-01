---
name: specviber-action-spec
description: >-
  Authoring skill for action_spec documents (also called actionspec / vibespec)
  in SpeVi-managed projects. An action_spec is both a document and a kanban work
  item — an executable spec with a checkbox plan, resumable context, and named
  read-context. Use whenever creating, sizing, or restructuring an action_spec:
  the template, the process gate (PROPOSAL vs SPEC readiness, evidence rule,
  author's test at registration), the authoring contract (dual readership,
  elastic density, named read-context, verifiable design, token tradeoff,
  physical checkbox format), the child/umbrella `>>` pattern, and Quality A
  criteria. For other doc_types
  (guide, report, description, plan, etc.) use specviber-doc-writer instead.
---

# 🎯 Skill: Action Spec Authoring (actionspec / vibespec)

## Overview

An **action_spec** is SpeVi's most central authoring artifact: a document *and* a unit of work in one. It appears in the kanban with its own `doc_status` (`backlog`→`todo`→`in_progress`→`waiting`→`done`), and its checkboxes are the progress tracker. Do not create a mirror task for the same commitment. Use the [shared work-object rule](../../../.specviber/shared-instructions.md#choose-one-work-object) for a distinct deliverable or an actual handover.

This skill owns the action_spec format and its authoring contract. For all other doc_types (guide, report, description, plan, policy, contract, log) — use [`specviber-doc-writer`](../specviber-doc-writer/SKILL.md).

> **Terminology:** See [`specviber-terminology`](../specviber-terminology/SKILL.md).
> **Tools & API:** See [`specviber-doc-manager`](../specviber-doc-manager/SKILL.md).
> **Should a spec even be written?** Use the [shared work-object rule](../../../.specviber/shared-instructions.md#choose-one-work-object), with the zone system and CREATE recipes in [`workflow-recipes.md`](../specviber-doc-manager/references/workflow-recipes.md#the-operational-zone-system) for detail. This skill governs *how* an action_spec is written, not *whether*.

### When this skill is used

| Situation | Example |
|---|---|
| Create an executable action_spec | "Create an actionspec/vibespec for the onboarding fix" |
| Size a spec | "How dense should this spec be?" |
| Break down large work | "This one needs an umbrella spec with child specs" |
| Restructure an existing action_spec | "This spec has code but weak checkbox linkage" |

---

## 📐 The two readers (the core of everything below)

An action_spec is written for **two readers at once**:

1. **The human who verifies *before* execution.** Must be able to say yes/no to the design *without reading the code* — the decisions and their *why* must be visible in prose.
2. **The AI that executes.** Must be able to execute every step *without guessing* a signature, a schema or a response contract — the artifacts must be exact enough.

Every format rule below serves these two tests. A spec is **a verifiable design at the human's level of abstraction** — not a code transcription. It settles the more important design choices and may, *when it strengthens the foundation*, contain pseudocode or passages of real code — exactly enough for the implementation to stand stable, no more.

---

## 🚦 The process gate — before authoring begins (PROPOSAL vs SPEC)

The two reader tests check that the *readers* can do their job. Neither of them checks that **the author has finished the investigation required for the claimed readiness**. That is a known failure mode: a well-formed spec — meta block, relations, tidy checkboxes — gives a **false finish line**. The polish masks the shallowness, and the investigation that should have filled the spec stops too early. A spec presented as ready for implementation while its decisive choices are open misrepresents its readiness. A clearly labelled work or investigation plan may record that unfinished thinking.

The [shared process gate](../../../.specviber/shared-instructions.md#the-process-gate) owns the six tests. This section explains their application to authoring, in addition to the two reader tests. Apply each test only when its stated conditions are met. These tests are **predicates, not procedure** — the applicable tests cost seconds on a zone 1 spec and force the investigation-first sequence exactly on the specs that need it. It is the same design principle that makes the reader tests zone-elastic.

### 1. PROPOSAL vs SPEC — classify FIRST

On "create an actionspec": **what readiness does the deliverable claim, and are the choices needed for its implementation resolved?** Registration and readiness to implement are separate.

| Mode | Deliverable |
|------|-----------|
| User-owned choices affecting the goal, main solution or principal scope are resolved | Write a decision-ready implementation spec, recording each material decision and its why |
| Such a choice is still open and a decision-ready spec was requested | Present the concrete choice, options, recommendation and why. Keep the dependent implementation blocked until it is answered; authorized investigation and independent work may continue |
| The deliverable is a clearly labelled work or investigation plan | It may be registered in `backlog` with open decisions. Give each one an owner, each user-owned decision its own `@user` checkbox, and identify the steps it blocks |

**Earlier authorization and decisions remain valid.** Ask only about a necessary, concrete user-owned choice that still lacks an answer. Resolve authorized implementation details within that mandate; do not reopen the overall direction or ask for another approval because a plan is being registered. Later detail choices may remain open if they do not undermine the main plan and their dependent work is identified.

**The type axis — where does the thinking live?** The question above is in fact a type classification. The axis is *temporal* (when the thinking happens), not density:

| Type | The thinking happens | Open questions are... |
|-----|----------------|--------------------|
| **Work plan / run sheet** | *during* execution, step by step | ...legitimate investigate steps: "- [ ] **Investigate X, then decide**" |
| **Decision-ready spec** | before dependent implementation | ...material user-owned choices must be resolved before that implementation is ready |
| *(Umbrella spec)* | deferred to child specs | ...`>>` slots, by design |
| *(Investigation spec)* | the plan *is* the thinking | ...the whole point |

Misstating readiness costs correctness: the user may be carried past a choice they own. Infer the requested work form from the assignment, existing decisions and prior authorization, and label it honestly. Verification language alone is not evidence of an open decision. If an unresolved choice changes the goal, main solution or principal scope, raise that specific choice with its consequence and block only dependent work. Uncertainty about a document label is not a reason for a general approval round.

### 2. The evidence rule

**Never write a plan step that decides an artifact's fate without having inspected the artifact.** A file, a document, an API contract, a budget item, an audience claim — if a checkbox determines its future, you have opened it. A Read costs seconds; a false premise costs a renegotiation of the spec (the classic: planning "archive X or turn it into a redirect stub" when X *already is* a redirect stub). This is the sibling rule to the doc-freshness pre-flight: same shape, same cost, aimed at spec authoring instead of doc trust.

**The rule applies to steps that *decide*, not to steps that *investigate*.** An explicit investigate step ("- [ ] **Investigate whether X should be archived**") is legitimately deferred thinking — it decides nothing yet, it openly declares that the investigation is the work. The difference from a buried fork is **visibility**: the buried fork pretends to be a settled step; the investigate step tells the truth about where the thinking stands. The evidence rule must never be read as a ban on work-plan specs.

For mutating tools, apply the shared process gate's evidence rule: inspect the contract
or pilot one object and verify its outcome before scaling. The metadata channel and
response semantics belong to the doc-manager contract; uncertainty does not authorize
a raw-SQL or restore-block shortcut.

### 3. The author's test — binds at registration

> **At registration, every material fork is either decided (with its why) or visibly open with an owner and named dependent steps. A user-owned open decision has its own `@user` checkbox. A fork buried in checkbox prose is a malformed spec — the same defect class as missing verification.**

The anti-pattern: `- [ ] **Handle X** … Decision to be taken together: (a) … or (b) …` — the fork is invisible in the kanban, hard for the user to answer, and looks "handled" when it is undecided. Decided forks belong in the **Decision block** (or in the prose if there are few); open forks belong in **`## Open decisions`**, with a separate checkbox and an explicit owner. Use `- [ ] @user` for user-owned decisions, answered with a comment; agent-owned investigation or detail choices stay within the agent's mandate.

**A decision IS trackable work — give it its own checkbox (separate from the execution).** The user's input in a spec is two things: **comments** (on text or on a checkbox) and **checking checkboxes**. A user-owned decision has a *state* (pending/made) and an *owner* (the user) — exactly what checkbox multistate exists for. So it must have a `- [ ] @user` checkbox, not be hidden in a table. Two things still make it easy to miss:

- **Conflation (the original mistake):** NEVER put decision *and* execution on the **same** line (`- [ ] @user: decide X and carry it out`). One box then cannot say which of two states is finished. The fix is **two lines**, not removing the decision's box:
  ```markdown
  - [ ] @user **Decide X** — answer in a comment      ← your task; checked once you have decided
  - [ ] **Carry out X per the decision**              ← my task; I check it when done (blocked until the line above is [x])
  ```
- **Hiding (the second mistake):** a **checkbox does not work in a table cell** and must not be buried in a decision table. The description of the fork may well be a table (fork · options · recommendation · why) — but **the checkbox line sits outside the table**, before or after the description. Repeat the pattern per decision:
  ```markdown
  - [ ] @user **Decide 1: one or two internal areas** — answer in a comment

    | Option | Recommendation | Why |
    |---|---|---|
    | (a) one · (b) two | (a) | … |

  - [ ] @user **Decide 2: reuse an existing area or add a new one** — answer in a comment

    | … | … | … |
  ```
- **Content vs status:** the comment carries the decision's *content* (your choice + why); the checkbox carries its *status* (pending/made) and makes it visible in the kanban. They are not alternatives — they are description vs state, exactly like every other task.
- **Checkboxes live where the task lives — not only in `## Plan`.** The scanner syncs every `- [ ]` line regardless of section. User-owned questions in an `## Open decisions` block MUST therefore have `@user` decision checkboxes. The criterion for "checkbox or prose?" is **does this have a state someone is supposed to drive forward?** — not "is it in the plan section" and not "is it my work". A pure statement of fact with no state → prose. Decision, approval, verification, execution → checkbox, with `@user` if the owner is the user.

Registration makes the plan visible in the kanban; it is reversible and does not answer an open decision or authorize dependent implementation. Register a work or investigation plan with open decisions explicitly in `backlog`, then use the normal work lifecycle as authorized work starts. The author's test ensures honest readiness and visible blockers. Implementation readiness is checked again before each dependent step; a material user-owned choice must be resolved before that step starts.

### 4. The investigation declaration — the spec must say where the thinking lives

Much of the danger disappears if the spec **clearly declares the level of investigation it is written at** — what is verified at authoring and what is deliberately left to execution. The reader (human or AI) must never have to guess which premises are inspected facts and which are assumptions.

```markdown
## Investigation status

**Investigated at authoring:** [inspected artifacts, verified premises — with source/file]
**To be investigated during execution:** [deliberately open questions — each mirrored as an investigate checkbox in the plan]
```

- **Elastic like everything else:** a fully decision-ready zone 1 spec carries the declaration in **one sentence in the summary** ("All affected files inspected; no open forks"). A work-plan spec with deferred investigation needs the block.
- **A binding link to the plan:** every point under "To be investigated during execution" must correspond to an explicit investigate checkbox. A question that is neither investigated, declared nor raised to the user is by definition **buried** (test 3).

### 5. The revision test — when a decision or premise changes

Apply the [shared process gate](../../../.specviber/shared-instructions.md#the-process-gate)
when a decision changes or is dropped, including when execution overturns a premise
that a later step depends on. Reread the whole spec before saving. Remove or rescale
steps and structures justified only by the old premise; correcting their wording is
not enough if the work no longer needs the same unit. The test applies during both
authoring and execution.

- **Preserve state when splitting a handoff.** When one overloaded or blocked
  item mixes completed work, pending human input and later agent work, split
  it into one checkbox per actual state: retain each still-relevant verified
  commitment as `[x]`; put each human action in its own open `@user` item; and
  put the later agent action in a separate unmarked item (AI-owned). Keep the
  original title line and its comments as one of these items; the scanner
  matches items by title, so a rewritten title can create a new item and drop
  the old one's links. If the agent action is blocked, use `[!]` and state its
  blocking item, next action and observable acceptance condition in the
  description. Do not invent completed work or repeat it as pending work.

### 6. The execution read — a one-pass authoring gate for zones 2–3

**The author owns this check once after registration and before the first report or
handover of a newly authored or materially redesigned spec.** It applies to `action_spec`
in zones 2–3, not to ordinary `spec` documents or zone 1 action specs, and it does not
run after every update. Read an umbrella before creating its child specs; each child gets
its own execution read only if its own zone is 2 or 3.

**Validation is not recursive.** When the user asks to validate an existing spec, that
validation is itself the requested review activity. Do not launch another independent
reader to validate that validation. If the validator or author applies findings, verify
the corrections against the original findings and their sources, then stop. Start a new
execution read only when those corrections replace the goal, main solution or principal
scope so materially that the result is effectively a new design, or when the user
explicitly requests another independent read.

Use these routes in order:

1. **A subagent without inherited conversation context.** Explicitly disable conversation
   inheritance when the runtime supports it. Supply only the document ID, the reader
   prompt and necessary sources. Do not pass the author's narrative as evidence.
2. **A separate pass by the author from disk** when no such subagent is available.
   Reopen the spec and its sources; do not review from memory. Record this fallback
   honestly: a separate pass is not an independent fresh-context review.

The author may not defer the initial pre-handover gate to an unspecified future user
review. This does not make a later user-requested validation recursive: it remains the
requested review and ends when its findings and any authorized corrections are verified.
A suitable prompt when the user explicitly wants this kind of review is
`Verify #D### using the execution read`.

A review by another model is a separate, optional activity beside this read.
It is recommended when the spec's design forks matter, when it touches production
operations, or when its complexity is high or growing. It runs through
`specviber_verify`, goes in rounds, and does not replace or reopen the execution read;
see the [second review contract](../specviber-doc-manager/references/operations-reference.md#second-review).

The reader is **read-only**: no file, API, SpeVi, metadata or history writes, no pickup
that starts work, and no checkpoint. Read-only inspection calls are allowed.
Use the reusable [execution-reader prompt](../specviber-doc-manager/references/sub-agent-prompts.md#execution-reader-prompt).
The reader checks:

- **Each checkbox's basis:** identify and inspect the concrete artifact, source or
  mechanism. It may be a file, endpoint, table, contract, budget item, audience claim
  or another relevant artifact. Does it support the operation as written? For a new
  artifact, inspect the governing contract or source; its planned nonexistence is not
  itself a finding.
- **Outcome coverage and consistency:** apply the execution-reader prompt's reverse
  check from every material target outcome to its planned verification and result
  location, including independently incomplete checks hidden by a broad checkbox.
- **Numbers:** evidence must have the same scope as the claim, such as workspace,
  category, population or period. Report missing evidence as a finding, not a guess.
- **Delivery where relevant:** verify how a new file or other deliverable reaches its
  intended destination, including build, packaging or versioning only when applicable.
- **Deferred decisions and investigation:** each genuinely open question must be
  declared with an owner and dependent steps. User-owned decisions need their own
  `@user` checkbox. Preserve the distinction between an explicit investigation plan
  and a decision-ready spec. A final user verification remains verification, with
  its user owner and pending/completed state; it does not imply an open decision.

Return a structured list of stop reasons/findings, or `no findings`, with inspected
sources and any limitation. The author resolves the findings using the revision test.
If headings or checkbox structure changed, run
`specviber_md_items { doc_id: D, rescan: true }`; a prose-only correction needs no rescan.
Verify the revised result, then log the outcome with `specviber_batch log`, for example
`Execution read: N findings; all resolved.` Include the route used and any justified
dismissal. Unresolved findings block handover; explicitly declared future decisions in
an honest work plan do not count as unresolved review findings merely because they
remain future work. Verifying the corrections closes the same execution read; it does not
automatically start another one. Commit the verified delivery before handing it over.

---

## 📋 Template

> **Not a rigid template.** Adapt the headings, **the level of detail and its placement** to the assignment. An action_spec ranges from a thin run sheet (when the sources carry the details) to a self-contained implementation contract (when the spec itself is the design decision). Pick the point on the scale that gives the executor the most reliable outcome and the human the best reviewability.

```markdown
# [Work] — Action spec

## Summary

[2–4 sentences: what is to be done, why, and the desired end state.]

## Context and sources

[Name the documents and context files a reader needs — the file being changed,
source reports, dependent specs, relevant code — each one with a link (#Dxxx /
file path) and ONE line on why it is there. Write so that the document can
be resumed without the chat history.]

## Investigation status *(mandatory when investigation is deferred; otherwise one sentence in the summary)*

**Investigated at authoring:** [inspected artifacts, verified premises — with source]
**To be investigated during execution:** [deliberately open questions — each mirrored as an investigate checkbox in the plan]

## Decisions *(recommended when the forks are already settled)*

| Decision | Choice | Why |
|--------|-----|--------|
| [fork] | [chosen option] | [short rationale] |

## Open decisions *(when the forks are the user's and still open — one checkbox per decision, outside the table)*

> How to answer: write a **comment** with your choice and why. The checkbox is checked once the decision is made. Each decision names the implementation steps that must wait for it.

- [ ] @user **Decide 1: [short question]** — answer in a comment; blocks [dependent step]

  | Option | Recommendation | Why |
  |---|---|---|
  | (a) … · (b) … | (a) | [rationale] |

- [ ] @user **Decide 2: [short question]** — answer in a comment; blocks [dependent step]

  [description; table optional — the checkbox always sits outside it]

## Affected files / code anchors *(optional)*

- `path/to/file.php` — a short why (preferably a symbol: `function()` / endpoint / class)

## Target state

- [What must be true when the work is done? 3–5 concrete points.]

## Scope

**In scope:** [...]
**Out of scope:** [...]

## Plan

- [ ] **Short title as anchor**

  Rich explanatory text in an indented paragraph under the checkbox, after a blank
  line — preconditions, motive, the exact artifact (signature/SQL/contract) close to
  the step that uses it. Text up to the next checkbox/heading belongs to this step.

- [ ] **Write and carry out a child spec for a larger sub-area** >>
- [ ] **Next concrete result**

## Verification

- [ ] **Run the relevant test/build/API check**

  Precondition → perform → expect. Verification steps may be rich.

- [ ] **Reconcile the target outcomes with the recorded verification results**

  Link the checks and their actual results. Keep this summary only when it helps
  reconcile several results; omit it when the concrete checks already show completion.

- [ ] @user **[Concrete action] in [view] → confirm [observable outcome]**
```

---

## 📏 Authoring contract

**The one inviolable rule:** every development and verification step is a **checkbox line that can be checked off**. Everything around the line — the explanatory sub-paragraph, the preconditions, the exact artifact — is **elastic** and must be rich when the step requires it, short when it does not.

- **Summary first:** the problem, the goal and the way forward in short form.
- **Named read-context (required).** `Context and sources` must point out the documents and files the reader needs, each one with a link + one line on *why*. A spec without a named read-context is incomplete, however well written the plan is. Formal dependencies are additionally mirrored as doc relations (`depends_on`/`part_of`/`references`) — the prose for the reader, the relation as a machine-readable mirror.
- **Decision block.** When decisive forks are already settled — often together with the user — lift them into a short "Decisions" block (table/bullet list). Trivial specs carry the decisions in the prose; add the decision surface when the forks are numerous enough to be hard to reconstruct from the plan.
- **Proximity.** Put exact code/SQL/formulas in a sub-paragraph *close to* the step that uses them — as a **fenced block** when the form is exact (safe, see the checkbox format below). Break out a separate `## Implementation details` section only when the artifact is shared across several steps, or when inline would drown the plan.
- **Plan and verification follow the same pattern.** Both are checkbox-driven; verification steps often need rich preconditions per step (set up X → perform Y → expect Z) — that is expected, not an exception. **A `@user` step must have a real `perform Y`.** Running each AI step tests whether its instructions work, so incorrect assumptions about how it works are exposed during implementation; the `@user` step is the only one nobody tries until last. Name the action — which button, which file changes — never just the property to be proven. Otherwise an invented mechanism survives the whole spec and falls out as a false negative only at acceptance.
- **Outcome coverage.** At authoring, check every material target outcome against the
  planned verification: what demonstrates it, what counts as success and where the
  result will be recorded. Name existing tests when they suffice; execution evidence
  is produced during execution, not demanded before implementation. Follow shared's
  Completion and parent sync and the recipe's Verification scope and placement.
- **A two-sided duplication rule.** Do not duplicate whole reports, but feel free to duplicate the exact text that *is* the deliverable or has no other home — a signature, a migration, a response contract, a formula. Rule of thumb: *if the executor would otherwise have to guess the form, the artifact belongs in the spec.*
- **Content before format.** Spend the authoring effort on *what* the step says. An action_spec can consist of just four parts — goal, context, plan, verification — if the content carries.
- **Registration:** explicitly use `doc_type: action_spec`. Omit `doc_status` only when the configured type default is the intended start state; otherwise send the required valid status (for example `backlog` for an investigation plan). Never use `spec` or `plan` for executable kanban work.
- **Presenting the spec to the user.** The first time in a conversation that you hand over an action spec you created for the user, add one plain sentence on what it is for them: a checklist in SpecViber that you tick off as you work, which they can follow and comment on, and from which the work can be resumed. Skip it when the user already works with this spec, and never during a setup flow whose prompt keeps the user in the chat.

> **Applies to every spec type.** The contract is domain-agnostic — an action_spec can just as well be a marketing plan, a project plan or a product strategy as a system-feature spec. Where the examples above say "signature / SQL / response contract", read in the exact artifact *your* domain must not guess: a budget item, a deadline, an audience claim, a formula. The base rule is the same whatever the domain — **write exactly densely enough that neither of the two readers has to guess, no denser, no thinner.**

---

## 🔧 Physical checkbox format (follows from the scanner)

The scanner syncs **only the text on the `- [ ]` line itself** to the database (`item_text`, which `specviber_checkbox { match }` matches against). It is line-based: it sees only the checkbox line and does not care what is written below it. Descriptive text lives only in the `.md` file.

**Requirement — description text as an indented paragraph after a blank line:**

- Write a **short, bold title** on the `- [ ]` line. A short + stable title = a robust `match` and a readable kanban.
- Put descriptive text in an **indented paragraph** under the checkbox, **after a blank line**. The indent must reach the checkbox's *content margin*, and that margin is **relative: exactly two spaces more than the checkbox line's own indent** — two leading spaces for a top-level item, four for an item that itself has two leading spaces. Everything up to the next `- [ ]` or heading belongs to the step.
- **Never count from how the line looks.** `- ` is two characters, so the list's content margin is 2, not 6. Four spaces beyond the margin is, by CommonMark's definition, an *indented code block*: the whole description renders as code, and a code fence there turns into visible backticks inside that block. Fences tolerate up to three extra spaces (a corridor of 2–5 for a top-level item), so if you happen to land on 3 it is not wrong.
- **Write rich descriptions on top-level items.** Then the margin is always 2 and the nesting corridor is never something you have to keep in your head.
- **A code block in the description is safe — use it when the form is exact.** The parser masks code blocks, so a fence in the sub-paragraph produces **no phantom items** and steals no `match` — *even when the block itself contains `- [ ]` lines*. So put a signature, SQL, a response contract, a CLI line, a JSON payload or a markdown example in a fence instead of rewriting the form in prose: it is both more exact for the executor and cheaper in tokens. Conversely, be sparing — a fence where one sentence would do is decoration, not function.
- **Why this form:** it renders correctly in standard MD (GitHub, VS Code preview, any CommonMark renderer) — the goal is that specs can be shared outside SpeVi. The indent binds the paragraph syntactically to the list item, which both renders the text indented under the title and signals belonging to the reader (human and AI). The form tolerates lists and several paragraphs per step.

````markdown
- [ ] **Add a `resolve` flag to the comment endpoint**

  New field on the request body; the response shape is unchanged. Exact contract:

  ```json
  { "doc_id": 123, "item_id": 42, "action": "resolve" }
  ```

  The fence sits at the description's indent (column 2) and is masked by the parser —
  no phantom items, and `match` against the title is unaffected.

- [ ] **Build the panel view following the existing panel pattern** >>

  Broken out into its own child spec.
````

- **The blank line is decisive.** Without a blank line CommonMark swallows the next line into the title (lazy continuation) → everything collapses onto one line. It is the absence of the blank line — not the indent — that was the fault in the old form.
- **Anti-pattern (breaks the format):** cramming the whole description onto the `- [ ]` line → a 400-character wall in `item_text`, an unreadable kanban, brittle `match` strings.
- **The `>>` marker sits last on the title line** (never in the description text) — the scanner matches it there.

**Practical note:** finish the file before registering it. For a rewrite or correction, follow [Document changes](../../../.specviber/shared-instructions.md#document-changes): targeted rescan after a structural change, no sync for prose-only edits.

---

## 📄 Child specs & umbrella spec (`>>`)

A plan step that needs to become its own child action_spec is marked with `>>` last on the checkbox's **title line** — never in the sub-paragraph or in a separate "Child specs" section.

| Line | Meaning |
|-----|-----------|
| `- [ ] Write and carry out X >>` | Child spec needed (slot empty) |
| `- [ ] Write and carry out X >> #D42` | Child spec created |
| `- [~] ... >> #D42` | Work in progress |
| `- [x] ... >> #D42` | Done |

- **Create a child:** `specviber_create_child_spec` (4 modes: existing/new checkbox × create/adopt file). Never write `>> #DXXX` manually.
- **Large work → umbrella spec:** one checkbox per sub-area with `>>` as the spec slot; the umbrella does not own detailed implementation checkboxes — they live in the child specs.
- **Closing a child:** follow [Completion and parent sync](../../../.specviber/shared-instructions.md#completion-and-parent-sync). Only verified final `done` permits checking the parent implementation line; `waiting` and `in_progress` leave it open.

Full flows: the recipes **CREATE_IMPL_SPEC**, **CREATE_UMBRELLA_SPEC** and **WORK_ON_SPEC** in [`workflow-recipes.md`](../specviber-doc-manager/references/workflow-recipes.md).

---

## ✅ Quality A criteria

Context/sources are enough to resume ✅ The read-context is named with a link + why ✅ The target state is concrete ✅ The plan has checkable short checkbox titles with rich description text in an indented paragraph (after a blank line) wherever the step requires it ✅ Artifacts sit close to their step (or separately, with a reason) ✅ Any need for a child spec is marked with `>>` ✅ Every material target outcome has planned verification with an expected result and a place to record its outcome; no material outcome is hidden behind a generic final check, and every `@user` step names an action someone can actually perform ✅ **A reviewer can approve/stop the spec without reading the code** ✅ **The executor can execute every ready step without guessing the form of the artifacts** ✅ **No open forks buried in plan prose or table cells — every open decision has an owner and named blocked steps; user-owned decisions have their own `- [ ] @user` checkbox outside the table, answered with a comment** ✅ **Decision and execution are separate lines — never merged into one** ✅ **Every artifact whose fate the plan decides has been inspected** (the evidence rule) ✅ **The spec declares where the thinking lives** — investigated at authoring vs investigated during execution (an Investigation status block, or one sentence in the summary for small decision-ready specs); final user verification alone is not deferred investigation
