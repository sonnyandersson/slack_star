# Build SlackClient — Umbrella action spec

<!-- spevi:meta
doc_id: 238
doc_status: in_progress
doc_type: action_spec
lifecycle_class: task
areas: [implementation_delivery, client_requirements, slack_api_sync]
relations:
  - depends_on: D232
  - depends_on: D235
  - depends_on: D231
  - references: D234
  - part_of_by: D239
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->

## Summary

Build SlackClient as a secure local Windows application in phased, independently verifiable slices. This is a reference-driven Zone 3 umbrella: detailed implementation belongs in child action specs, while this document controls dependencies and the product-wide gates. The implementation may complete the local proof-of-concept tooling autonomously, but UI work remains blocked until an administrator-approved Slack app passes the two-user live API gate required by the project.

## Context and sources

- D235 — `SYSTEMSPEC.md`: authoritative product scope, architecture, data model, security constraints, and acceptance criteria.
- D232 — `BUILD_PLAN.md`: required P0–P3 order and the live proof-of-concept gate before UI work.
- D231 — `API_RESEARCH.md`: Slack API assumptions and candidate scopes that the proof of concept must validate.
- D234 — `README.md`: current project entry point and operating constraints.
- Official Slack PKCE and Web API rate-limit documentation: current external contracts for a localhost public client and internal customer-built app limits.
- Official Node.js release information: Node.js 26 is the current LTS line at authoring time.
- `docs/reports/SLACKCLIENT_ACCEPTANCE_EVIDENCE.md`: durable product-wide evidence matrix to be created during integration verification and finalized during packaging/pilot.

## Investigation status

**Investigated at authoring:** all four project documents were inspected; their SpeVi state and relations were checked; the current Slack PKCE/localhost and rate-limit contracts were verified against official Slack documentation; the current Node.js LTS line and the installed local Node.js version were checked.

**To be investigated during execution:** real workspace scopes and response fields, two-user read-state behavior, measured polling latency, organizational retention requirements, and Windows packaging/signing constraints. The foundation child owns the first four investigations and records them in its proof-of-concept report; the user obtains the organizational retention answer from the workspace administrator/security owner. Retention-dependent schema and cleanup work in phase 2 remains blocked until that answer is recorded or the child deliberately defines, documents, and tests a policy-configurable design. The packaging child owns the final investigation.

## Decisions

| Decision | Choice | Why |
|---|---|---|
| Product code location | `C:\Projects\SlackClient`, in a separate repository outside the Apache document root | Required by the security rules; prevents source, tokens, and runtime data from being served by XAMPP. |
| Runtime and package tooling | Pin Node.js 26 LTS and npm with a committed lockfile | Uses the current supported LTS line and produces reproducible dependency resolution. |
| Slack authentication | User-scoped OAuth with PKCE S256 and an exact localhost callback; no embedded client secret or bot scopes | Matches Slack's public desktop-client contract and the system security model. |
| Delivery order | Build and test the diagnostic proof of concept first; do not begin UI implementation until the two-user live gate passes | Required by D232 and the repository rules; avoids investing in behavior the Slack API may not support. |
| Application shape | Loopback-only Express service, SQLite cache, official Slack Web API SDK, vanilla browser UI, SSE for local updates | Preserves the architecture selected in D235 while keeping Slack synchronization behind an adapter. |
| Failure semantics | Unknown read/send state remains explicit; no automatic resend after an ambiguous result | Prevents false read indicators and duplicate messages. |

## Target state

- A two-user Slack proof of concept records actual scopes, fields, rate behavior, latency, read-cursor behavior, revocation, and isolation results without storing message content or credentials in diagnostics.
- The local application provides one stable activity list for member channels, DMs, and group DMs; conversation reading, sending, threads, drafts, navigation, favorites, and follow-up work against a secure local cache.
- Tokens remain backend-only in Windows-protected storage; the server is loopback-only and enforces host/origin, session, CSRF, CSP, URL, and output-encoding controls.
- Automated fixtures cover synchronization, ordering, pagination, rate limits, offline behavior, ambiguous sends, and user isolation before live verification.
- A per-user Windows package runs without a separately installed Node.js runtime and has verified install, upgrade, rollback, disconnect, revocation, and uninstall behavior.

## Scope

**In scope:** the MVP in D235; proof-of-concept tooling; local service, cache, Slack adapter, browser UI, automated tests, Windows packaging, pilot documentation, and updates to the project documents as evidence changes.

**Out of scope:** custom notifications, Huddles, Slack administration, cloud hosting, central message storage, full Slack parity, production distribution without organizational approval, and any workaround that embeds shared credentials.

## Dependency graph

```text
Foundation and API proof of concept
              |
              v
Secure local service and data core
          /                 \
         v                   v
Activity and reading UI   Messaging and workflow UI
          \                 /
           v               v
        Security, resilience, and integration verification
                         |
                         v
             Windows packaging and pilot
```

There are no circular dependencies. UI children may be authored after the live gate, but their implementation must not start before the foundation child records a passing two-user decision.

## Phases

### 1. Foundation and API proof of concept

**Dependencies:** D231, D232, and D235; administrator approval and two test users are external prerequisites only for the live run.

**Scope:** reconcile the project entry point, create the external code repository, pin the toolchain, implement secure PKCE callback and Windows credential storage boundaries, build redacted Slack diagnostics and simulated API tests, obtain and record the organizational retention requirement, then run and document the two-user decision gate when the approved app is available. The proof-of-concept report is the durable record for the live fields, latency, scopes, read-state behavior, isolation, revocation, and retention decision.

- [~] **Write and carry out the foundation and API proof-of-concept child spec** >> #D239

### 2. Secure local service and data core

**Dependencies:** phase 1 live gate passed; its findings reconciled into D235; the organizational retention requirement recorded or an explicitly policy-configurable retention design approved in the phase 1 report.

**Scope:** implement the loopback service, migrations, cache/repository layer, Slack adapter boundary, polling budget/backoff, secure local APIs, and SSE using deterministic fixtures before UI work consumes them. Phase 2 owns and verifies the shared local API and UI-state contract for conversation selection, navigation, drafts, scroll anchors, threads, favorites, and follow-up; both UI children must consume that contract rather than inventing parallel state mechanisms.

- [ ] **Write and carry out the secure local service and data core child spec** >>

### 3. Activity and reading UI

**Dependencies:** phase 2 APIs and fixtures.

**Scope:** implement the unified activity list, stable ordering, filters, read/unknown/stale state, conversation history, safe Slack rendering, navigation state, and Slack deep links.

- [ ] **Write and carry out the activity and reading UI child spec** >>

### 4. Messaging and workflow UI

**Dependencies:** phase 2 APIs, fixtures, and verified shared UI-state contract. Phase 4 uses that contract directly; it does not depend on an undocumented phase 3 convention.

**Scope:** implement composition, explicit send states, drafts, threads, new DM, favorites, follow-up, and ambiguous-send reconciliation without automatic duplicate delivery.

- [ ] **Write and carry out the messaging and workflow UI child spec** >>

### 5. Security, resilience, and integration verification

**Dependencies:** phases 2–4 implemented.

**Scope:** verify the complete threat boundary, user/workspace isolation, offline and revocation behavior, cache retention/access-loss cleanup, rate limiting, regression coverage, the shared UI-state contract across both UI surfaces, and the product acceptance criteria in D235. Create `docs/reports/SLACKCLIENT_ACCEPTANCE_EVIDENCE.md` with one row per independently observable result and columns for environment, action/check, expected result, evidence reference, actual result, and explicit limitation/failure state.

- [ ] **Write and carry out the security, resilience, and integration child spec** >>

### 6. Windows packaging and pilot

**Dependencies:** phase 5 verified; organizational signing and pilot policy available.

**Scope:** select and implement the packaging path, bundle the pinned runtime, create per-user install/upgrade/rollback/uninstall flows, verify a clean Windows machine, conduct a small redacted-metrics pilot, reconcile the README and governing project documents with the delivered product, verify their links, and finalize the acceptance-evidence report before any broad-distribution decision.

- [ ] **Write and carry out the Windows packaging and pilot child spec** >>

## Product-wide verification

- [ ] **Reconcile every D235 acceptance criterion with recorded evidence**

  In `docs/reports/SLACKCLIENT_ACCEPTANCE_EVIDENCE.md`, map criteria A–H to automated test results, live two-user proof-of-concept evidence, security checks, and clean-machine packaging results. Each row records the check, expected result, evidence reference, actual result, and explicit limitation/failure state; missing evidence is not success.

- [ ] **Verify repository, history, and storage-location boundaries**

  Record separate results for both repositories, their current tracked content, relevant Git history, the Apache document-root boundary, runtime data directories, and Windows credential storage. Expect application code and runtime data outside the Apache document root and no token, OAuth code, client secret, private message text, runtime database, or credential-like assignment in tracked content or relevant history.

- [ ] **Verify runtime diagnostic redaction and capture boundaries**

  Exercise OAuth failures, Slack API failures, retries, rate limits, ambiguous sends, and unhandled-error paths with sentinel secrets and message text. Record captured stdout/stderr, structured diagnostics, crash output, and proof-of-concept reports separately in the acceptance-evidence report; expect no sentinel content outside the explicitly ephemeral test input.

- [ ] **Verify the functional journey on two independent Windows users**

  Use a two-user matrix in the acceptance-evidence report with environment identity, action, expected result, actual result, and evidence per transition. Connect, synchronize, read, send both ways, reply in a thread, preserve draft/navigation state across both UI surfaces, disconnect, and revoke. Expect no cross-user data and explicit unknown/stale state where Slack cannot prove read state.

- [ ] **Verify the Windows package lifecycle independently**

  On a clean Windows environment, record install, first start, upgrade, rollback, disconnect/data removal, uninstall, and reinstall as separate rows in the acceptance-evidence report. Expect the bundled runtime to work without a separately installed Node.js dependency and user data/credentials to follow the selected removal policy.

- [ ] @user **Approve or stop the pilot after reviewing the recorded limitations and organizational policy checks**

  Review the final proof, known Slack API limitations, requested scopes, retention behavior, signing status, and pilot measurements; record the distribution decision in a comment.
