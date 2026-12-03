# SlackClient two-user pilot runbook

<!-- spevi:meta
doc_id: 240
doc_status: draft
doc_type: guide
lifecycle_class: living
areas: [slack_api_sync, implementation_delivery]
relations:
  - references: D239
  - depends_on: D232
  - references: D231
  - result_by: D239
  - references_by: D243
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->

> **Type** Guide
>
> **Status** Draft
>
> **Version** 0.3
>
> **Date** 2026-12-02
>
> **Area** Slack API and synchronization

## Overview

Use this runbook to test authentication, conversation access and two-way messaging on two Windows profiles. The browser reader already works with one account. Launch it with `C:\Projects\SlackClient\Start-SlackClient.cmd`. The two-user sequence below is the acceptance test for wider use.

## Administrator review

1. Select an approved test workspace, two consenting Slack users (A and B), and dedicated test conversations containing synthetic messages. Include a shared DM, a group DM and a member channel where available. Arrange one private fixture visible only to A for the isolation check. Use a Slack Connect fixture only if its participants and administrators have approved the test.
2. Approve an internal Slack app with PKCE and token rotation. Slack treats a PKCE-enabled `localhost` redirect as a desktop redirect and accepts user scopes only. PKCE changes the app to a public client. Confirm that the app's registered callback exactly matches the diagnostic client's URL, including its port and path. [Slack PKCE documentation](https://docs.slack.dev/authentication/using-pkce/)
3. Review the read-only manifest below. The diagnostic client uses the callback shown. Each tester authorizes through Slack on their own Windows account. Enter credentials only in the service that requests them.
4. Ask the workspace security or data owner to confirm local message and draft retention, and what disconnect and uninstall must remove. Record the approved policy and owner in the pilot report. Begin write testing only after the administrator has approved the added scopes and specified the writable test destinations.

## Read-only manifest

The base scopes cover conversation discovery, history and threads. The running browser reader additionally preserves approved `users:read` for names and `files:read` for uploaded image previews. [Slack manifest reference](https://docs.slack.dev/reference/app-manifest/) · [Member conversation API](https://docs.slack.dev/reference/methods/users.conversations/)

```json
{
  "display_information": {
    "name": "SlackClient API Pilot"
  },
  "oauth_config": {
    "redirect_urls": ["http://localhost:8765/oauth/callback"],
    "pkce_enabled": true,
    "scopes": {
      "user": [
        "channels:read",
        "groups:read",
        "im:read",
        "mpim:read",
        "channels:history",
        "groups:history",
        "im:history",
        "mpim:history"
      ]
    }
  },
  "settings": {
    "org_deploy_enabled": false,
    "socket_mode_enabled": false,
    "token_rotation_enabled": true
  }
}
```

For the browser writing pilot, approve `chat:write` in the user scopes and configure only the approved test destination in `testChannel` and `chat:write` in `writeScopes`. Restart the reader, open that conversation, select **Enable sending in this conversation** and authorize in Slack. The reader preserves existing name and file scopes. Use **Send message** or **Send reply** with an agreed synthetic text and verify delivery in Slack. If the reader says delivery is unconfirmed, check Slack before composing another send.

For read-cursor diagnostics, request only any separately approved write scopes for the conversation types under test. Reauthorize A and B and verify their actual grants before the two-user test. [Slack app lifecycle](https://docs.slack.dev/app-management/distribution/) · [Read cursor method](https://docs.slack.dev/reference/methods/conversations.mark/)

## Two-user test sequence

From the local `C:\Projects\SlackClient` directory, use Node.js 26.14.0 and npm 11.21.3. Run `npm ci` and `npm test`. Copy `slackclient.example.json` to `slackclient.local.json` for the tester and set the approved app client ID, workspace ID and expected user ID. Add `testChannel` for the approved fixture and `writeScopes` only after review. Git ignores the local config. Slack user credentials are stored with Windows DPAPI outside the repository.

| Action | Command after `npm run pilot --` |
|---|---|
| Authorize read-only | `connect` |
| Authorize with approved write scopes | `connect --write` |
| Collect membership counts and fixture observations | `inspect` |
| Measure detection of a known fixture message | `watch <message-timestamp>` |
| Send one synthetic marker | `send --confirm` |
| Reply to a fixture thread | `send --confirm <parent-timestamp>` |
| Mark an observed fixture message | `mark --confirm <observed-timestamp>` |
| Remove this local credential | `disconnect` |

Use Slack timestamps in seconds with six fractional digits, as returned by the test tooling or derived from the synthetic message permalink. The `watch` report measures age at detection and elapsed time since the command started. Start samples promptly after the send and record any operator delay. The process exits with code 2 for an unobserved watch target, ambiguous send, or unconfirmed cursor.

1. **Connect and rotate.** Start one client per tester on separate Windows accounts. Complete OAuth and verify that `auth.test` matches the intended identity and workspace. Test refresh with concurrent reads and restart the client. Record rotation, restart, and reauthorization outcomes individually.
2. **Discover and compare.** Page through member conversations for A and B. Compare list and info responses for each available conversation type. Record which responses contain `last_read` and `unread_count`, whether closed DMs appear, and what happens for approved Slack Connect fixtures. Check latest message ordering with both incoming and outgoing synthetic messages. Open one fixture in original Slack and compare subsequent diagnostic observations. Record missing fields as unknown.
3. **Send and read.** After scope approval, A sends a unique synthetic marker to the designated fixture. Verify authorship in original Slack and receipt in B's diagnostics. Repeat from B and send a thread reply. Compare thread activity before and after the reply. Edit and delete synthetic messages in original Slack, then observe whether a subsequent history check reflects the change. For each approved cursor test, mark an observed message and compare the resulting state in both clients. Reconcile ambiguous sends against history before any manual retry.
4. **Measure synchronization.** Run both clients simultaneously across the approved fixtures within their configured per-method budgets. Record distinct samples for active and other conversations, including the time from the test send to first detection. Record sample counts, p50, p95, failed samples and call counts by method. Start with the project's proposed 30-second active and three-minute other-conversation targets. Use observed counts and the chosen per-client rate to estimate use with five and ten clients. Simulate 429 responses and network outages locally. On a real 429, honor `Retry-After` and stop increasing test load. [Slack rate limits](https://docs.slack.dev/apis/web-api/rate-limits/)
5. **Verify isolation and access loss.** Check that B cannot use the pilot client to read A's private fixture. Remove test access to a dedicated fixture and confirm that the next sync detects the loss. Test local disconnect and Slack-side revocation separately. With rotation enabled, revoking one token differs from uninstalling the app and revoking the installation. Agree with the administrator on which action the scenario needs and verify reconnect or reauthorization explicitly. [Slack token rotation and revocation](https://docs.slack.dev/authentication/using-token-rotation/)
6. **Close the pilot.** Remove synthetic messages and local pilot data according to the agreed policy. Retain the redacted evidence and record any scenarios that lacked a suitable fixture or permission.

## Verification and release gate

Use one entry per scenario in the proof-of-concept report. Record the tester alias, conversation type, method, granted scope, expected and actual outcomes, timings or error class where useful, and whether the result passed, failed, or remains unverified. Keep tokens, OAuth callback URLs, message bodies, Slack IDs, raw payloads and private screenshots out of the report.

Full messaging and distribution require two authenticated users, verified two-way communication and acceptable measured synchronization. Record read-state limitations and any missing evidence. The separately authorized local reader and fixture-specific composer provide the UI for gathering that evidence.

## Troubleshooting

| Symptom | Check or recovery |
|---|---|
| Slack rejects the callback | Compare the registered and requested callback exactly. Check that PKCE is enabled and that the request has user scopes only. |
| A method reports insufficient scope | Compare its documented scope to the actual grant. Obtain approval for a missing scope before asking the user to reauthorize. |
| Read state is absent | Record which field, method and conversation type are affected. Compare original Slack and keep the result unknown until verified. |
| Rate limiting persists | Observe the server-provided wait and reduce both clients' combined call budget for the affected method. |

## Related documents

- [Foundation and Slack API proof of concept](../specs/FOUNDATION_SLACK_API_POC.md)
- [Build plan](../../BUILD_PLAN.md)
- [API research](../../API_RESEARCH.md)

---
Version 0.3 · 2026-12-02
