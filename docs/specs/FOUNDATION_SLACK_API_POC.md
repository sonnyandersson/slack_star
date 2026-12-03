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
  - depends_on: D243
content_updated: 2026-12-02
meta_updated: 2026-12-02
-->

## Summary

The SlackClient foundation and browser reader run outside the Apache document root with OAuth PKCE and Windows-protected credentials. The read grant has been verified with one account, including message history, threads, profile names and image previews. The owner confirmed a self-DM send and opted in to sending across conversations on the existing installation. The two-user pilot remains open. This is a Zone 2 child spec.

## Context and sources

- D238 — `docs/specs/BUILD_SLACKCLIENT_PRODUCT.md`: parent dependency graph, product-wide gates, and evidence requirements.
- D232 — `BUILD_PLAN.md`: original P0/P1 sequence. D238 records the owner-approved read-only exception.
- D235 — `SYSTEMSPEC.md`: security, data, architecture, and acceptance requirements.
- D231 — `API_RESEARCH.md`: methods, scopes, polling assumptions, and live questions.
- `https://docs.slack.dev/authentication/using-pkce/`: current PKCE and localhost desktop-client contract.
- `https://docs.slack.dev/apis/web-api/rate-limits/`: current Slack Web API rate-limit behavior.
- `https://nodejs.org/en/blog/release/v26.14.0`: pinned LTS release evidence at authoring.
- `C:\Projects\SlackClient`: local application repository and Windows launcher.

## Investigation status

**Investigated at authoring:** the four project documents, current Slack PKCE/rate-limit documentation, Node.js LTS availability, installed Node/npm versions, repository cleanliness, and the required external code location.

**To be investigated during execution:** exact SDK request/response shapes are verified against the installed package before implementation; live Slack fields, read cursors, closed DM behavior, Slack Connect behavior, scope approvals, latency, revocation, and isolation are measured by the live pilot. The live pilot is blocked only by the two human prerequisites below.

## Decisions

| Decision | Choice | Why |
|---|---|---|
| Application source | Local Git repository at `C:\Projects\SlackClient`. Workspace 27 tracks the build through this action spec. | Keeps the application outside XAMPP and keeps SpecViber out of the installation path. |
| Runtime | Node.js 26.14.0 LTS; npm lockfile; ESM JavaScript; built-in `node:test` | Current LTS, minimal tooling, reproducible installs. |
| POC interface | Command-line diagnostics and a local read-only reader backed by the verified OAuth grant | Gives the owner a usable view during the remaining two-user checks. |
| Credential boundary | DPAPI CurrentUser through a fixed PowerShell helper receiving secrets on stdin; ciphertext only under `%LOCALAPPDATA%\SlackClient` | Avoids embedded secrets, command-line exposure, SQLite token storage, and a native Node add-on. |
| Diagnostic privacy | Allowlisted counts, timings, field-presence maps, and status or error classes | Provides decision evidence without retaining private message text or stable Slack identifiers. |
| Write safety | Write/read-cursor diagnostics require an explicit command, approved scopes, a named test conversation, and a unique visible marker | Prevents accidental writes and makes every live mutation auditable in Slack. |

## Target state

- The external repository is reproducible with Node.js 26.14.0 and contains no credential or runtime-data material.
- PKCE state/verifier values are single-use, time-bounded, never logged, and exchanged without a client secret.
- Profiles A and B use Windows user-scoped protected storage; plaintext tokens exist only in process memory.
- Read-only and explicitly gated write diagnostics emit versioned, allowlisted JSON with call counts, latency, retry behavior, field presence, and results.
- Automated fixtures prove pagination, rate-limit retry, redaction, ambiguous-send handling, user isolation, and callback rejection paths without Slack access.
- The live report records the two-user decision gate or states exactly which external prerequisite remains.

## Scope

The foundation includes local tooling, OAuth and credentials, redacted diagnostics and the loopback browser reader. It lists and filters conversations, sorts loaded thread activity, renders formatted history and attachments, and keeps message content in memory. The composer uses in-memory drafts and explicit sends. The owner's installation uses the previously granted `chat:write` scope and a local opt-in for accessible conversations. The diagnostic send commands still target the configured fixture.

The product-wide cache, background synchronization, read-cursor writes from the browser and Windows packaging remain later work. Live diagnostic sends are limited to approved test fixtures.

## Planned files and code anchors

- `package.json`, `package-lock.json`, `.node-version`, `.npmrc`, `.gitignore` — pinned reproducible toolchain and safe defaults.
- `src/config.js` — allowlisted local configuration and fixed callback.
- `src/oauth.js` — verifier and state lifecycle, loopback callback, and token exchange.
- `src/credentials.js` — stdin-only DPAPI bridge, rotation lock, and atomic ciphertext storage.
- `src/pilot.js` — official SDK boundary, test operations, rate limits, and measurement.
- `src/cli.js` — explicit write confirmations and allowlisted, versioned diagnostic output.
- `config/slack-app-read.yaml` and `config/slack-app-write.yaml` — application repository manifests. The [pilot runbook](../reports/SLACKCLIENT_PILOT_RUNBOOK.md) in the documentation repository records administrator review and the live sequence.
- `test/` — deterministic fixtures and Node test-runner coverage.

## Plan

- [x] **Establish the external repository and pinned toolchain**

  Use the existing local repository at `C:\Projects\SlackClient`, pin Node.js 26.14.0 and npm, and ignore local configuration, secrets, and generated artifacts. Use the checksum-verified portable runtime for development. Colleagues will receive a Windows package after the pilot.

- [-] @user **Complete the one-time SpecViber sign-in for repository linking**

  This setup step was superseded by the decision to keep the application repository local and use the existing workspace for build tracking.

- [x] **Define fail-closed configuration and report contracts**

  Accept only the public client ID, expected workspace and user IDs, approved write scopes, and test conversation. Keep the redirect fixed. Reject unknown keys such as raw tokens and client secrets. Build versioned output from approved fields and error classes.

- [x] **Implement PKCE callback and Windows-protected credentials**

  Generate verifier, S256 challenge, state, expiry, and one-time consumption in memory; bind the callback to loopback and validate method, path, host, state, and replay. Exchange without `client_secret`. Send plaintext token material to a fixed DPAPI CurrentUser helper only on stdin, atomically store ciphertext under `%LOCALAPPDATA%\SlackClient`, and never place it in SQLite, environment files, arguments, or logs.

- [x] **Implement read-only Slack discovery diagnostics**

  Use the installed official Slack Web API SDK contract to run `auth.test`, paginate member conversations, inspect per-type info/history/replies field presence, measure call counts and latency, and record only counts, types, booleans, age buckets, and pseudonyms.

- [x] **Implement explicitly gated write, read-cursor, and thread diagnostics**

  Require the write manifest, an approved test conversation, and a unique marker. Test `chat.postMessage`, replies, permalink, optional `conversations.mark`, and ambiguous-result reconciliation by checking server history before any retry. Never auto-resend an unknown result.

- [x] **Implement polling, retry, measurement, and redaction boundaries**

  Add cursor pagination, bounded concurrency, jitter, `Retry-After` handling, reconnect simulation, p50/p95 aggregation, method call budgets, and a single allowlisted redaction pipeline shared by normal, error, and crash reporting.

- [x] **Build deterministic fixtures and automated coverage**

  Cover pagination, missing read fields, closed/unknown conversation shapes, 429/retry, network loss, token refresh serialization, replayed OAuth callbacks, hostile Host/Origin values, report schema rejection, sentinel-secret redaction, ambiguous sends, and profile isolation.

- [x] **Prepare admin manifests and the two-user pilot runbook**

  Provide separate read-only and approved-write Slack app manifest templates plus an ordered runbook for users A/B, scope expansion, retention-policy capture, revocation, access loss, two-client load, and evidence cleanup. Manifests contain no workspace IDs, client IDs, tokens, or secrets.

- [ ] @user **Obtain administrator approval and identify two Slack test users**

  Since 2026-12-03 Inducera AB publishes SlackClient, and D243 decides how the Slack app is registered (Decide 0). A workspace owner approves the app once only if the workspace requires app approval. Identify users A/B and a dedicated test DM/channel, and record them and any approval in a comment without posting credentials.

- [ ] @user **Provide the organizational local-retention requirement**

  Ask the workspace security/data owner how long local message cache and drafts may remain and what disconnect/uninstall must erase. Record the decision and owner in a comment; never post message content or credentials.

- [!] **Run the approved two-user live pilot**

  After both user-owned prerequisites are complete and D243 lets A and B sign in without per-user configuration, execute the runbook for A and B: OAuth/refresh/relogin, discovery, read-field comparison, two-way messages, threads, edit/delete observation, read cursor where approved, reconnect, pagination, simulated 429, revocation, access loss, and two-client measurements. Record redacted evidence only.

- [ ] **Publish the POC report and reconcile the gate**

  Create a registered report in the documentation repository with actual scopes, field presence, errors, p50/p95, call budgets, isolation, revocation, retention decision, limitations, and a pass/revise/stop decision. Update D231, D232, D235, and D234 only where the evidence changes their claims or status.

- [x] **Deliver a local read-only Slack reader**

## Verification

- [x] **Verify the reproducible build and dependency baseline**

  From a clean checkout with Node.js 26.14.0, run lockfile install, all automated tests and mocked CLI journeys, syntax/lint checks, and dependency audit; inspect generated reports and prove that failure paths emit only the allowlisted schema. Expect deterministic success or a recorded, risk-assessed exception; record versions and command results in the POC report.

- [ ] **Verify repository, credential, and diagnostic leak boundaries**

  Scan tracked files and relevant history in both repositories, command definitions, generated reports, stdout/stderr, and crash paths with sentinel values. Expect no token, OAuth code, verifier, client secret, private message text, runtime database, ciphertext file, or stable Slack ID in Git or diagnostics.

