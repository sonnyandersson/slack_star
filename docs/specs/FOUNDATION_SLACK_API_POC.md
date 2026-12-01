# Foundation and Slack API proof of concept — Action spec

<!-- spevi:meta
doc_id: 239
doc_status: in_progress
doc_type: action_spec
lifecycle_class: task
areas: [implementation_delivery, client_requirements, slack_api_sync]
relations:
  - part_of: D238
  - depends_on: D231
  - depends_on: D232
  - depends_on: D235
  - references_by: D240
  - result: D240
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->

## Summary

Create a production-shaped but UI-free SlackClient foundation outside the Apache document root, implement secure OAuth PKCE and Windows-protected credential handling, and build a redacted diagnostic harness that can prove or disprove the Slack API assumptions with two users. All code and simulated checks are agent-owned; administrator approval, two real test users, and the organizational retention requirement are explicit human prerequisites for the live run. This is a Zone 2 child spec.

## Context and sources

- D238 — `docs/specs/BUILD_SLACKCLIENT_PRODUCT.md`: parent dependency graph, product-wide gates, and evidence requirements.
- D232 — `BUILD_PLAN.md`: P0/P1 sequence and the no-UI-before-live-gate rule.
- D235 — `SYSTEMSPEC.md`: security, data, architecture, and acceptance requirements.
- D231 — `API_RESEARCH.md`: methods, scopes, polling assumptions, and live questions.
- `https://docs.slack.dev/authentication/using-pkce/`: current PKCE and localhost desktop-client contract.
- `https://docs.slack.dev/apis/web-api/rate-limits/`: current Slack Web API rate-limit behavior.
- `https://nodejs.org/en/blog/release/v26.14.0`: pinned LTS release evidence at authoring.
- `C:\Projects\SlackClient`: planned application repository; it does not exist at authoring.

## Investigation status

**Investigated at authoring:** the four project documents, current Slack PKCE/rate-limit documentation, Node.js LTS availability, installed Node/npm versions, repository cleanliness, and the required external code location.

**To be investigated during execution:** exact SDK request/response shapes are verified against the installed package before implementation; live Slack fields, read cursors, closed DM behavior, Slack Connect behavior, scope approvals, latency, revocation, and isolation are measured by the live pilot. The live pilot is blocked only by the two human prerequisites below.

## Decisions

| Decision | Choice | Why |
|---|---|---|
| Application repository | New Git repository at `C:\Projects\SlackClient`, linked to workspace 27 before committed work | Keeps code outside XAMPP and makes SpeVi/Git operations traceable. |
| Runtime | Node.js 26.14.0 LTS; npm lockfile; ESM JavaScript; built-in `node:test` | Current LTS, minimal tooling, reproducible installs. |
| POC interface | Command-line diagnostics plus a short-lived loopback OAuth callback; no product UI | Exercises the risky contracts without violating the UI gate. |
| Credential boundary | DPAPI CurrentUser through a fixed PowerShell helper receiving secrets on stdin; ciphertext only under `%LOCALAPPDATA%\SlackClient` | Avoids embedded secrets, command-line exposure, SQLite token storage, and a native Node add-on. |
| Diagnostic privacy | Counts, timings, field-presence maps, status/error classes, and per-run pseudonyms only | Provides decision evidence without retaining private message text or stable Slack identifiers. |
| Write safety | Write/read-cursor diagnostics require an explicit command, approved scopes, a named test conversation, and a unique visible marker | Prevents accidental writes and makes every live mutation auditable in Slack. |

## Target state

- The external repository is reproducible with Node.js 26.14.0 and contains no credential or runtime-data material.
- PKCE state/verifier values are single-use, time-bounded, never logged, and exchanged without a client secret.
- Profiles A and B use Windows user-scoped protected storage; plaintext tokens exist only in process memory.
- Read-only and explicitly gated write diagnostics emit a schema-validated redacted report with call counts, latency, retry behavior, field presence, and pass/fail evidence.
- Automated fixtures prove pagination, rate-limit retry, redaction, ambiguous-send handling, user isolation, and callback rejection paths without Slack access.
- The live report records the two-user decision gate or states exactly which external prerequisite remains.

## Scope

**In scope:** external repository creation/linking, toolchain pin, configuration validation, OAuth callback, credential abstraction, Slack diagnostic adapter, polling/rate instrumentation, redacted reports, Slack app manifest templates, pilot runbook, deterministic tests, and reconciliation of POC findings into the governing documents.

**Out of scope:** browser product UI, SQLite product cache, background production synchronization, product packaging, broad colleague distribution, custom notifications, and any live action outside the approved test workspace/conversation.

## Planned files and code anchors

- `package.json`, `package-lock.json`, `.node-version`, `.npmrc`, `.gitignore` — pinned reproducible toolchain and safe defaults.
- `src/config.js` — allowlisted environment/config parsing with no token values.
- `src/security/pkce.js`, `src/oauth/callback-server.js` — verifier/state lifecycle, exact redirect, and fail-closed callback.
- `src/security/windows-credential-store.js` — stdin-only DPAPI bridge and atomic ciphertext storage.
- `src/slack/client.js`, `src/slack/diagnostics.js`, `src/slack/polling.js` — official SDK boundary and measured POC operations.
- `src/diagnostics/redaction.js`, `src/diagnostics/report.js` — pseudonyms, allowlisted output schema, and atomic report writes.
- `src/cli.js` — explicit commands and destructive/write confirmations without accepting raw tokens.
- `config/slack-app-read.yaml` and `config/slack-app-write.yaml` — application repository manifests. The [pilot runbook](../reports/SLACKCLIENT_PILOT_RUNBOOK.md) in the documentation repository records administrator review and the live sequence.
- `test/` — deterministic fixtures and Node test-runner coverage.

## Plan

- [!] **Establish the external repository and pinned toolchain**

  Create `C:\Projects\SlackClient`, initialize Git, link it to workspace 27, install the repository instructions, pin Node.js 26.14.0 and npm, and commit only source/configuration files. Obtain the official portable runtime for local verification if the machine's active Node version remains older.

- [ ] @user **Complete the one-time SpecViber sign-in for repository linking**

  Complete email-code sign-in directly in SpecViber and say when workspace 27 has loaded. This enables the agent to add `C:\Projects\SlackClient` to the workspace.

- [ ] **Define fail-closed configuration and report contracts**

  Accept only client ID, exact redirect URI, approved user scopes, profile name, and named test targets. Reject tokens/client secrets in configuration and command arguments. Define a versioned report schema whose only identifiers are per-run pseudonyms and whose free text is allowlisted rather than copied from Slack.

- [ ] **Implement PKCE callback and Windows-protected credentials**

  Generate verifier, S256 challenge, state, expiry, and one-time consumption in memory; bind the callback to loopback and validate method, path, host, state, and replay. Exchange without `client_secret`. Send plaintext token material to a fixed DPAPI CurrentUser helper only on stdin, atomically store ciphertext under `%LOCALAPPDATA%\SlackClient`, and never place it in SQLite, environment files, arguments, or logs.

- [ ] **Implement read-only Slack discovery diagnostics**

  Use the installed official Slack Web API SDK contract to run `auth.test`, paginate member conversations, inspect per-type info/history/replies field presence, measure call counts and latency, and record only counts, types, booleans, age buckets, and pseudonyms.

- [ ] **Implement explicitly gated write, read-cursor, and thread diagnostics**

  Require the write manifest, an approved test conversation, and a unique marker. Test `chat.postMessage`, replies, permalink, optional `conversations.mark`, and ambiguous-result reconciliation by checking server history before any retry. Never auto-resend an unknown result.

- [ ] **Implement polling, retry, measurement, and redaction boundaries**

  Add cursor pagination, bounded concurrency, jitter, `Retry-After` handling, reconnect simulation, p50/p95 aggregation, method call budgets, and a single allowlisted redaction pipeline shared by normal, error, and crash reporting.

- [ ] **Build deterministic fixtures and automated coverage**

  Cover pagination, missing read fields, closed/unknown conversation shapes, 429/retry, network loss, token refresh serialization, replayed OAuth callbacks, hostile Host/Origin values, report schema rejection, sentinel-secret redaction, ambiguous sends, and profile isolation.

- [~] **Prepare admin manifests and the two-user pilot runbook**

  Provide separate read-only and approved-write Slack app manifest templates plus an ordered runbook for users A/B, scope expansion, retention-policy capture, revocation, access loss, two-client load, and evidence cleanup. Manifests contain no workspace IDs, client IDs, tokens, or secrets.

- [ ] @user **Obtain administrator approval and identify two Slack test users**

  Approve the internal PKCE app, exact localhost redirect, read-only scopes first, later write/read-cursor scopes, and a dedicated test DM/channel. Record the approved scope set and users A/B in a comment without posting credentials.

- [ ] @user **Provide the organizational local-retention requirement**

  Ask the workspace security/data owner how long local message cache and drafts may remain and what disconnect/uninstall must erase. Record the decision and owner in a comment; never post message content or credentials.

- [ ] **Run the approved two-user live pilot**

  After both user-owned prerequisites are complete, execute the runbook for A and B: OAuth/refresh/relogin, discovery, read-field comparison, two-way messages, threads, edit/delete observation, read cursor where approved, reconnect, pagination, simulated 429, revocation, access loss, and two-client measurements. Record redacted evidence only.

- [ ] **Publish the POC report and reconcile the gate**

  Create a registered report in the documentation repository with actual scopes, field presence, errors, p50/p95, call budgets, isolation, revocation, retention decision, limitations, and a pass/revise/stop decision. Update D231, D232, D235, and D234 only where the evidence changes their claims or status.

## Verification

- [ ] **Verify the reproducible build and dependency baseline**

  From a clean checkout with Node.js 26.14.0, run lockfile install, all automated tests and mocked CLI journeys, syntax/lint checks, and dependency audit; inspect generated reports and prove that failure paths emit only the allowlisted schema. Expect deterministic success or a recorded, risk-assessed exception; record versions and command results in the POC report.

- [ ] **Verify repository, credential, and diagnostic leak boundaries**

  Scan tracked files and relevant history in both repositories, command definitions, generated reports, stdout/stderr, and crash paths with sentinel values. Expect no token, OAuth code, verifier, client secret, private message text, runtime database, ciphertext file, or stable Slack ID in Git or diagnostics.

