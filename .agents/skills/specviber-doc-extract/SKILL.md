---
name: specviber-doc-extract
description: >-
  Knowledge extraction skill for SpeVi. Extracts structured documentation
  from AI chat logs and saved conversations. Identifies signal types
  (decisions, technical findings, implementations, troubleshooting patterns),
  applies a 4-phase extraction workflow (scan, classify, extract, produce),
  and converts ephemeral knowledge into persistent SpeVi-registered documents.
  Use when processing saved chat logs into reusable documentation.
user-invocable: false
---

# 🔬 Skill: Knowledge Extraction from Chat Logs (Doc Extract)

## Overview

This skill is used to **extract valuable knowledge from AI chat logs** and convert it into structured, SpeVi-registered documentation. Many technical decisions, bug fixes and architectural choices are documented *only* in ChatGPT/Claude/Copilot conversations — this skill rescues that knowledge.

> **Terminology:** See [the `specviber-terminology` skill](../specviber-terminology/SKILL.md) for shared terms.

Apply [Document routing](../../../.specviber/shared-instructions.md#document-routing) before extraction. The assignment determines which output documents and source metadata may be changed; an extraction proposal does not authorize unrelated cleanup.

**Complements:**
- [`specviber-doc-manager`](../specviber-doc-manager/SKILL.md) — API tooling (how to register extracted docs)
- [`specviber-doc-audit`](../specviber-doc-audit/SKILL.md) — assessment (how to classify what was extracted)
- [`specviber-doc-writer`](../specviber-doc-writer/SKILL.md) — authoring (templates for the output docs)
- [`specviber-doc-relations`](../specviber-doc-relations/SKILL.md) — links (how to relate extracted docs to existing ones)
- This skill — extraction (how to find and process valuable information in chat logs)

### When this skill is used

| Situation | Example |
|---|---|
| A new chat log has been saved | "I saved a chat — extract the knowledge" |
| Batch extraction | "Go through every chat log from last week" |
| Targeted extraction | "Find every auth-related decision in the chat logs" |
| Post-session | "Document what we just did in this session" |

---

## 🎯 Signal types — what are we looking for?

**Preserve the source's evidence level.** For every extracted claim, name the source session/file and message or tool result. A recommendation remains a proposal until an authorized decision-maker accepts it, or an agent with a mandate for that particular choice makes and records the decision. An instruction to change something is an assignment until a successful tool result or inspected artifact supports the claimed result. A successful historical change is not proof of the current state: record any present verification separately, including what was checked and when. Confidence in the speaker's wording does not supply missing evidence.

### 1. Decisions

**Identify:** Places where a choice was made between alternatives.

| Signal in the text | Indication |
|---|---|
| "We chose X over Y" | Recorded decision only if the speaker is authorized for that choice; otherwise a claim to verify |
| "Let's go with X" | Acceptance when stated by the decision owner, or a recorded agent decision within an existing mandate |
| "The best option is..." | Recommendation; keep it as a proposal until acceptance or an authorized decision is evidenced |
| "Should we use X or Y?" → "X" | Decision when the answer comes from the authorized decision-maker; cite the question and answer |
| "Tried X, it did not work, switching to Y" | Separate the reported trial, the proposed/authorized choice and any implementation result; evidence one does not prove the others |

**Output:** An accepted ADR only for an evidenced decision; preserve an unresolved recommendation as a proposal/open question. See [Pattern A: Decision → ADR](#pattern-a-decision--adr) below.

**Weight:** 🔴 High — decisions that go undocumented are reopened by future sessions.

### 2. Technical findings

**Identify:** New knowledge about the system, a library or a limitation.

| Signal in the text | Indication |
|---|---|
| "It turns out that..." | Claimed insight; retain its supporting observation or mark it unverified |
| "The problem was that..." | Claimed root cause; distinguish diagnosis from a tested cause |
| "X does not work with Y because..." | Claimed limitation; preserve the tested versions and conditions if available |
| "You can solve it by..." | Proposed workaround until a result shows it worked |
| "PHP's session_start() does..." | Technical claim to verify against the relevant source or observed behavior |

**Output:** A section in the relevant guide/spec, or a standalone finding

**Weight:** 🟡 Medium — cuts debugging time in the next session.

### 3. Implementations

**Identify:** Code that was written or changed, with context on why.

| Signal in the text | Indication |
|---|---|
| "Create the file `path/file.php`" | Assignment to create a file; completion requires a successful write result or artifact evidence |
| "Change line X in `file.php`" | Requested code change; inspect the write result/diff before recording it as performed |
| "Add this endpoint" | Requested API addition; route/file evidence supports implementation, while runtime behavior needs its own verification |
| "SQL: ALTER TABLE..." | Proposed or requested SQL; execution evidence establishes what ran, and schema inspection establishes the observed schema state |
| "Run `npm install X`" | Requested dependency change; require the command result and relevant manifest/lockfile evidence before claiming the dependency changed |
| A successful tool result plus the resulting file/diff | Evidence for the specific historical change shown; not proof that all behavior works or that the change still exists today |

**Output:** Fix summary, guide update, or spec update

**Weight:** 🟢 Medium-low (code changes show up in git, but the *context* does not).

### 4. Troubleshooting

**Identify:** Debugging sequences with a diagnosis and a solution.

| Signal in the text | Indication |
|---|---|
| "Error: 401 Unauthorized" | Reported symptom; cite the observed response when available |
| "Tried X, it did not work" | Reported trial; retain the actual outcome and conditions |
| "The solution was to..." | Claimed fix; successful change and verification results establish what was resolved |
| "session_start() was called twice" | Possible cause/pattern; the call sites alone do not establish why the symptom occurred |

**Output:** A troubleshooting section in a guide, or a standalone fix_summary

**Weight:** 🔴 High — troubleshooting knowledge saves the most time on recurring problems.

### Additional signal types

The four above are the main categories. Three weaker but real signals are easy to miss:

| Signal | Sign in the text | Weight |
|---|---|---|
| **Requirements and constraints** | "the requirement is...", "we cannot...", "it has to work with..." | 🟡 Medium — explains why a solution looks the way it does |
| **Test results** | "the test shows...", verification commands with actual output; expected output alone is a test plan | 🟢 Low-medium — preserve the actual result and scope, or explicitly label the proposed verification |
| **Configuration changes** | config values, SQL changes, new tables/columns with result/artifact evidence | 🟢 Low — extract missing rationale; a proposed configuration is not an applied change |

---

## 🔇 Noise — what to filter out

Identifying signals is half the job. The other half is not extracting everything else.
A session log consists for the most part of material that is necessary *during* the work
but worthless *after* it. `reflect_read { mode: "compact" }` strips some of it
automatically; the rest you have to recognize yourself.

| Kind of noise | What it looks like | Why it has to go |
|---|---|---|
| **Tool calls without relevant results** | Lines that merely record that a file was read or a search was run | Routine mechanics can be omitted; retain the result or artifact reference when it is evidence for an extracted claim |
| **Debugging loops** | The same test run over and over with variations | Only the end result has value — the intermediate steps are noise |
| **False starts** | "No wait, that is not right..." followed by a fresh attempt | Only the conclusion holds; the abandoned attempt is an error in documentation form |
| **Repetitions** | The same thing is summarized several times during the session | Keep the best formulation, discard the rest |
| **Large code blocks** | Whole file contents that were read into the context | Reference the file instead — it lives in the repo and is fresher |

> **The most dangerous kind of noise is the debugging loop.** On the page, an abandoned
> attempt looks exactly like a finding — the same confident tone, the same technical
> detail. The difference shows only if you read on to what actually worked. Never extract
> a claim without having read how the session ended in that particular thread.

### Triage before you read in depth

Do not read every session in depth. The cost sits in `reflect_read { mode: "full" }` —
use the cheaper steps first:

| Step | Call | Answers |
|---|---|---|
| 1. Which sessions are there? | `reflect_sessions { days: N }` (or `search`, `task_id`) | Which ones are candidates at all? |
| 2. What was it about? | `reflect_summary { scope: "session", session_id }` | Is there anything here worth digging into? |
| 3. Where were the decisions made? | `reflect_read { mode: "decisions" }` | Where in the session do the signals sit? |
| 4. Full context | `reflect_read { mode: "full", max_requests }` | Only once steps 2–3 have shown it pays off |

**The triage rule:** a session where step 2 cannot point to a topic worth documenting
is done. Move on — do not read it in full "just to be safe".

Sessions already tied to a SpeVi object are filtered directly:
`reflect_sessions { task_id }`, `reflect_read { task_id }` or `reflect_read { doc_id }`
return only the parts that concern that object.

---

## 📊 Prioritization matrix — what to address first

When a session contains several extractable signals, work from the top down:

| Priority | Criterion | Action |
|---|---|---|
| **1. Highest** | Decisions that affect the architecture | Create a new document, or add to an existing one |
| **2. High** | New files/endpoints with no documentation | Create a document or update the guide it affects |
| **2. High** | Troubleshooting patterns | Add to the troubleshooting section of the relevant guide |
| **3. Medium** | Technical findings about existing code | Update an existing document |
| **4. Low** | Configuration changes | Just verify that they are already documented |

**Avoid over-extraction.** Not everything in a session has to become a document. If the
information is already unambiguous in the code — a clear migration, a self-explanatory
configuration line — it is documented where it belongs. Extract what the code *cannot*
say: why the choice was made, what was rejected and what came as a surprise.
When time is short, stop after the Medium row in the table above.

---

## 🔄 Extraction workflow (4 phases)

### Phase 1: Scanning

**Goal:** Identify which chat logs contain extractable signals.

Search terms must follow the source material's language and relevant synonyms, not the instruction language. Keep actual file names, symbols and query values as source data.

```
# Find every chat log
specviber_search { q: "chat" }
# Or: grep_search for "chat-" in the docs folder

# Filter: which ones have not been extracted?
# Check doc_status and needed_action
# not_assessed / draft = probably not extracted
```

**Quick scan per file:**
1. `read_file` — skim it
2. Mark the sections that carry signal types (decision, finding, impl, troubleshoot), preserving proposals and assignments as such
3. No signals → mark as `completed` + `needed_action: none` + `relevance: none`
4. Signals present → continue to Phase 2

### Phase 2: Classification

**Goal:** Categorize the signals by type and priority.

For each identified signal, log its source and evidence level. For example, a recommendation without acceptance:
```json
{
  "type": "decision",
  "priority": "high",
  "topic": "PDF library choice",
  "source": "saved-chat.md, assistant message 4",
  "evidence_status": "proposal",
  "evidence": "The assistant recommends a library; no acceptance is present.",
  "current_verification": null,
  "related_files": [],
  "related_areas": [],
  "existing_doc": null
}
```

Use an evidence status such as `proposal`, `decision`, `assignment`, `historical_result` or `unverified_claim`, according to the source. Name actual present-state checks in `current_verification`, or use `null` when none were performed. Do not replace the historical evidence with a present-state conclusion.

**Prioritization rules:**
- 🔴 **High:** Architectural decisions, security fixes, patterns that apply across the codebase
- 🟡 **Medium:** Feature-specific decisions, workarounds
- 🟢 **Low:** Configuration changes, one-off debugging, temporary fixes, cosmetic changes

### Phase 3: Extraction

**Goal:** Extract and structure the knowledge per signal.

Per signal:

1. **Context:** Why was this discussed? (background information)
2. **Core and evidence:** What was proposed, decided, assigned, observed or performed? Name the source and the acceptance/mandate/result that supports that status.
3. **Consequence:** What does it mean for the rest of the system? (implications)
4. **Verification:** Does it still hold? Inspect the relevant files/code and run a targeted check when necessary. Record the checks actually performed; a search hit alone does not prove runtime behavior. If current verification is unavailable, retain the historical result with that limitation.

### Phase 4: Production

**Goal:** Create/update documents based on the extracted knowledge.

| Signal type | Output doc | Template (see `specviber-doc-writer`) |
|---|---|---|
| Evidenced decision | ADR or a section in a spec, with acceptance/mandate and rationale | `architecture` / `spec` |
| Proposal or assignment | Preserve as proposed/open work in the relevant document; do not mark it decided or performed | Use the document's existing structure |
| Finding | A section in a guide, or standalone | `guide` |
| Implementation | Fix summary or guide update | `fix_summary` / `guide` |
| Troubleshooting | Troubleshooting section in a guide | `guide` (troubleshooting table) |

**Rule: prefer updating an existing document to creating a new one.**
Before you create a new document → search for an existing doc that already covers the topic:
```
specviber_search { q: "session_management" }
```
If there is one → update it. If not → create a new one.

---

## 📋 Extraction patterns

The following are illustrative chat excerpts and extractions, not current claims about the named libraries or application behavior. The output must retain the evidence available in its input.

### Pattern A: Decision → ADR

**Input (from a chat):**
```
User: Should we use mPDF or Dompdf for PDF export?
AI: mPDF has better Unicode support and SVG rendering. Dompdf is simpler but
    limited. I recommend mPDF for your use case. Test the sample ÅÄÖ åäö,
    and additional Unicode such as é and 中文.
User: OK, go with mPDF.
```

**Output:**
```markdown
# ADR: PDF export — mPDF chosen over Dompdf

> **Type:** decision  
> **Status:** active  
> **Date:** 2026-02-08  
> **Area:** billing  

## Context
Needed to pick a PDF library for the application's export functionality.

## Decision
mPDF was chosen by the user in the source chat's final message, "OK, go with mPDF."
The assistant's recommendation supplied the rationale; it was not itself the acceptance.

## Alternatives
| Alternative | Pros | Cons |
|---|---|---|
| mPDF | The assistant claimed better Unicode and SVG support | Support still needs verification for the required samples |
| Dompdf | The assistant described simpler setup | The assistant claimed limitations; they were not tested in this excerpt |

## Verification still needed
Test ÅÄÖ åäö and additional Unicode such as é and 中文. No rendering result or installation
is shown in this source excerpt; the decision does not prove either one.
```

### Pattern B: Troubleshooting claim → Investigation note

**Input (from a chat):**
```
User: Users are getting random 401 errors
AI: That is because session_start() is called in two places — 
    _bootstrap.php and AuthService.php. PHP's session locking makes 
    the second caller wait, time out and lose the session.
    Fixing it by removing session_start() from AuthService and 
    using SessionManager::init() instead.
```

**Output:**
```markdown
# Investigation: intermittent 401 errors and duplicate session calls

> **Type:** report
> **Status:** draft
> **Date:** 2026-02-08  
> **Area:** auth  

## Issue
Random 401 errors on API calls after login.

## Reported diagnosis
Source: the user report and assistant reply in the quoted chat excerpt.
The assistant attributed the errors to duplicate `session_start()` calls in
`_bootstrap.php` and `AuthService.php`. The excerpt provides no file inspection
or test result establishing those calls or the causal explanation.

## Proposed change
The assistant intended to remove the direct call from `AuthService.php` and
use `SessionManager::init()`. No write result is shown, so this remains proposed work.

## Verification needed
Inspect the call sites and the project's session-management rule, then reproduce
the symptom and test the proposed fix. Current state has not been checked here.
```

### Pattern C: Finding → Guide section

**Input (from a chat):**
```
AI: It turns out the external API has a rate limit of 10 req/sec 
    per IP. We should cache in the proxy layer. I am adding a 24h cache 
    with file-based caching in the cache directory.
Tool result: Created api/cache.php successfully. Resulting file contains
             file-based caching with TTL 86400 in <cache-dir>.
```

**Output:** A new section in an existing guide:

```markdown
## Recorded caching change

Source: the quoted assistant message and successful file-write result.
The tool result records creation of `api/cache.php` with a 24-hour file cache.
This supports the historical file change; no request/response test is shown.
The claimed external API rate limit of 10 req/sec/IP remains an unverified
assistant claim. The current implementation has not been inspected here.

**Cache directory:** `<cache-dir>`  
**TTL:** 86400 seconds (24h)  
**Invalidation:** Not established by the excerpt.
```

### Pattern D: Multi-signal → Combined extraction

A chat log with 3+ signals → create **one** combined document:

```markdown
# Session Log: [Date] — [Main topic]

> **Type:** report  
> **Status:** completed  
> **Date:** YYYY-MM-DD  
> **Area:** [primary area]  

## Summary
[3 sentences on what the session was about]

## Decisions
1. **[Decision 1]** — [Short rationale + source of acceptance/mandate]
2. **[Decision 2]** — [Short rationale + source of acceptance/mandate]

## Historically implemented changes
- `file1.php` — [what changed + successful result/artifact source]
- `file2.js` — [what changed + successful result/artifact source]

## Current verification
[Checks actually performed and their scope, or "not checked".]

## Proposals and assigned work
- [Proposal/assignment + owner/source; do not present as decided or completed]

## Troubleshooting resolved
- **Problem:** [symptom]
- **Cause:** [root cause]  
- **Fix:** [solution + result proving the stated resolution]

## Findings
- [Technical insight 1]
- [Technical insight 2]

## Open questions
- [ ] [Remaining question]
```

---

## 🤖 Sub-agent prompt templates

### Template: Extract from one chat log

```
You are to EXTRACT KNOWLEDGE from a saved chat log.

## Chat log
- File: `[REPO]/docs/[CHATLOG].md` (Doc ID: X — the absolute path comes from `specviber_doc_inspect` → `full_path`)
- Log Date: [DATE]
- Topic: [IF KNOWN]

## Existing documentation in the same area
[LIST: doc_id, title, type, summary — from specviber_search]

## Instructions

1. Read the chat log with `read_file`
2. Identify signals:
   - 🔴 Decisions (a choice between alternatives)
   - 🟡 Technical findings (new insights)
   - 🔵 Implementations (code changes with context)
   - 🟠 Troubleshooting (debugging + solution)
3. For each signal, assess:
   - Priority (high/medium/low)
   - Source message/tool result and evidence status: proposal, decision, assignment, historical result or unverified claim
   - For a decision: who accepted it or what mandate allowed the agent to decide it?
   - For an implementation: which successful result or artifact proves the specific change?
   - Is there already a doc covering this? (search the list above)
   - If yes: should the existing doc be updated?
   - If no: is a new doc needed?
4. Verify with `grep_search`:
   - Do the files it mentions still exist?
   - Do the claims about the code still hold?
   - Inspect the relevant content; distinguish historical result evidence from checks of the current state, and never claim runtime verification from a search hit alone
5. Produce output docs with `create_file` IF new docs are needed
6. Make NO API calls

## Return:
{
  "chat_log_id": X,
  "signals_found": [
    {
      "type": "decision|finding|implementation|troubleshooting",
      "priority": "high|medium|low",
      "topic": "Short description",
      "summary": "What was proposed, decided, assigned, observed or performed",
      "source": "Chat file, message or tool-result locator",
      "evidence_status": "proposal",
      "evidence": "What supports this status; identify acceptance/mandate or result when present",
      "current_verification": null,
      "related_files": ["file1.php"],
      "related_areas": ["auth"],
      "action": "new_doc|update_existing|no_action",
      "target_doc_id": null | 42,
      "target_doc_type": "decision|guide|fix_summary|report|spec"
    }
  ],
  "new_files_created": [
    {
      "path": "full path",
      "doc_type": "decision",
      "title": "ADR: ...",
      "summary": "Short summary"
    }
  ],
  "updates_needed": [
    {
      "doc_id": 42,
      "what": "Add a troubleshooting section on session locking",
      "priority": "high"
    }
  ],
  "batch_ops": [
    {"op": "register", "repo": "...", "file_path": "docs/ADR_PDF_CHOICE.md", "title": "ADR: PDF export", "doc_type": "decision", "doc_status": "active", "summary": "...", "areas": ["billing"], "types": ["decision"]},
    {"op": "update", "id": X, "fields": {"doc_status": "completed", "needed_action": "none", "summary": "Chat log — knowledge extracted (2 decisions, 1 fix)"}},
    {"op": "log", "doc_id": X, "action": "note", "comment": "Extracted: ADR PDF export + troubleshooting section auth"}
  ],
  "summary": "Summary of the extraction"
}
```

### Template: Batch extraction (N chat logs)

```
You are to SCAN AND PRIORITIZE chat logs for extraction.

## Chat logs to scan
[LIST: doc_id, file path, date, summary where available]

## Instructions

1. Read EVERY chat log with `read_file` (quick scan — focus on the signals)
2. For each log, identify:
   - The number and type of signals
   - Their evidence status; count only supported decisions and implementations as such
   - Topic areas
   - Priority (does it carry high-priority signals?)
3. Sort the logs by extraction value
4. Make NO API calls

## Return:
{
  "scanned": N,
  "prioritized": [
    {
      "doc_id": X,
      "file": "path",
      "signals": {"decisions": 2, "findings": 1, "implementations": 3, "troubleshooting": 0},
      "areas": ["auth", "billing"],
      "extraction_value": "high|medium|low",
      "recommendation": "Full extraction|Quick extraction|No value"
    }
  ],
  "batch_ops": [
    // Mark no-value logs as completed
    {"op": "update", "id": X, "fields": {"doc_status": "completed", "needed_action": "none", "relevance": "none"}},
    {"op": "log", "doc_id": X, "action": "reviewed", "comment": "Scan: no extractable signals"}
  ],
  "summary": "Scanned N logs, X carry high extraction value"
}
```

---

## ⚡ Quick reference

### Signal type → Output → Operation

| Signal | Output doc | Operation |
|---|---|---|
| Decision | ADR (`decision`) | File tools + `register` with known relations inline; history per shared routing |
| Finding | Updated guide / standalone | File tools for prose; shared routing determines sync/history; `register` for a new doc |
| Implementation | Fix summary / guide update | File tools; `register` with known relations inline for a new doc |
| Troubleshooting | Guide section / fix_summary | File tools; shared routing determines sync/history; `register` for a new doc |
| No signal | — | `update` the chat log → `completed` + `log: "no signals"` |

### Chat log lifecycle

```
not_assessed → [scanned, no signals] → completed + relevance: none
not_assessed → [scanned, has signals] → active + needed_action: review
active       → [extracted] → completed + log: "extracted: [list]"
```

---

*Related skills:*
- *`specviber-doc-manager` — API tooling, endpoints, batch ops*
- *`specviber-doc-audit` — assessment rubrics, audit workflows*
- *`specviber-doc-writer` — templates per doc-type, quality requirements*
- *`specviber-doc-relations` — doc chains, consolidation*
