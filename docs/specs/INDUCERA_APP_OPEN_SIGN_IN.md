# Inducera-published Slack app and open sign-in — Action spec

<!-- spevi:meta
doc_id: 243
doc_status: todo
doc_type: action_spec
lifecycle_class: task
areas: [implementation_delivery, client_requirements, slack_api_sync]
relations:
  - part_of: D238
  - depends_on: D235
  - references: D240
  - references: D234
  - depends_on_by: D239
content_updated: 2026-12-04
meta_updated: 2026-12-04
-->

## Summary

SlackClient is built and published by Inducera AB (inducera.eu). Its users are the owner's colleagues in the AnimalOOO Slack workspace. Today the pilot works for one pre-configured account only, because the local configuration pins the workspace ID, the user ID and a test conversation. The owner decided on 2026-12-04 to keep the Slack app as an internal app in AnimalOOO, and that everyone who signs in can read and write. This spec lets any AnimalOOO member sign in with their own Slack consent without editing files, adds sign-out, updates the existing app's manifest and developer information, and publishes the code privately on GitHub. It is a Zone 2 spec. All owner decisions are taken, and no investigation is deferred.

## Context and sources

- D238 — `docs/specs/BUILD_SLACKCLIENT_PRODUCT.md`: umbrella; the "Publisher and sign-in" decision and phase 1a.
- D239 — `docs/specs/FOUNDATION_SLACK_API_POC.md`: its two-user live pilot (`Run the approved two-user live pilot`) needs users A and B to sign in without per-user configuration, and includes a read-cursor test where approved.
- D240 — `docs/reports/SLACKCLIENT_PILOT_RUNBOOK.md`: assumes a per-tester `slackclient.local.json` and the `testChannel`/`writeScopes` setup; must follow the new model.
- D235 — `SYSTEMSPEC.md`: §1 and §5 describe distribution "to colleagues in the same organisation" and the security model; F10 covers connect/disconnect.
- D234 — `README.md`, D232 — `BUILD_PLAN.md`, `API_RESEARCH.md`: user-facing instructions, delivery status and API assumptions. API_RESEARCH.md records the Tier 3 limits for internal customer-built apps.
- [Slack changelog 2025-05-29: rate-limit changes for non-Marketplace apps](https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps/): the reason the app stays internal.
- Slack help: [Manage app approval](https://slack.com/help/articles/222386767-Manage-app-approval-for-your-workspace) and [free-plan limits](https://slack.com/help/articles/115002422943-Usage-limits-for-free-workspaces).
- `C:\Projects\SlackClient` code anchors:
  - `src/config.js`: `parseConfig` requires `clientId`, `teamId` and `userId`, and gates writing with `testChannel`, `writeScopes` and `allowConversationSending`. `dataDirectory()` is `%LOCALAPPDATA%\SlackClient\pilot`.
  - `src/oauth.js`: the authorize URL sends `team: config.teamId`.
  - `src/credentials.js`: `credentialStore` names the file `<clientId>-<teamId>-<userId>.dpapi` and rejects a record whose IDs differ from the configuration.
  - `src/reader.js`:
    - `canWriteTo`/`pilotDestination` gate sending and reactions.
    - `config.userId` is the self ID for history, threads, activity (`latestIncoming`), reactions (`mine`) and ambiguous-send matching.
    - `getClient` compares `auth.test` with the configuration.
    - `reconnect()` reduces any error to the state `failed`.
    - No sign-out exists.
  - `src/pilot.js` and `src/cli.js`: the diagnostic CLI.
    - `inspect`, `watch`, `send` and `mark` use `config.testChannel`.
    - `connect --write` and `mark` use `config.writeScopes`, including the `*:write` read-cursor scopes.
    - `auth.test` is compared with the configured IDs.
  - `web/reader.js`: uses the returned `teamId` for the unread reset and the "Open in Slack" link.
  - `config/slack-app-read.yaml`, `config/slack-app-write.yaml`: neither lists `users:read` or `files:read`, which the reader requests for names and image previews.
  - `Install-SlackClient.cmd` and `src/install-app.js`: create shortcuts to an existing checkout. They do not copy code, run `npm ci` or install Node.js.

## Investigation status

**Investigated at authoring:**
- The code paths listed above, both manifests and the runbook's per-tester setup.
- Slack's app-approval setting and the free-plan limits. App approval is an owner setting on all plans. A free workspace allows 10 apps, and SlackClient counts as one.
- Slack's changelog of 2025-05-29. Apps "commercially distributed outside of the Marketplace" get 1 request per minute and 15 objects on `conversations.history` and `conversations.replies`. "Internal customer-built applications are not impacted." Keeping the app internal to AnimalOOO avoids that limit.

**To be investigated during execution:** nothing deferred. Whether AnimalOOO requires owner approval for the scope update is observed when the owner saves the manifest.

## Decisions

| Decision | Choice | Why |
|---|---|---|
| App registration | The existing internal Slack app in AnimalOOO stays. Its manifest is updated, its display name becomes SlackClient and its developer information names Inducera AB. Inducera builds and publishes the code. | Owner decision 2026-12-04 (Decide 0). It is the least complex option and keeps Slack's normal limits for internal apps. |
| Allowed workspace | Only AnimalOOO. The shipped configuration holds its team ID, and the OAuth `team` parameter stays. | Owner decision 2026-12-04 (Decide 1). An internal app can only be installed in its own workspace anyway. The check costs nothing. |
| Sending | Everyone who signs in can read and write, within Slack's posting permissions. There is no separate sending switch. Rollout to colleagues still follows the two-user check in D239 (project rule). | Owner decision 2026-12-04 (Decide 2). |
| Workspace name in documentation | The documents keep the name AnimalOOO. | Owner decision 2026-12-04 (Decide 3). |
| Repository | Private GitHub repository under the owner's account. LICENSE: "Copyright Inducera AB, all rights reserved". | Owner decision 2026-12-04 (Decide 4). The visibility can change later. |
| Identity | The signed-in user comes from Slack's OAuth response and `auth.test`, stored in the credential record. Every use of `config.userId` switches to the stored identity. The team ID stays in the configuration and must match. | Removes per-user setup; each Windows user signs in themselves. |
| Shipped configuration | The public client ID and team ID are committed in `config/slackclient.json`. `slackclient.local.json` overrides them for development and may hold the CLI-only keys below. No client secret exists. | PKCE public clients have no secret; a client ID is visible in every authorize URL. The repository is private. |
| Credential and data location | One DPAPI file `<clientId>-<teamId>.dpapi` per Windows user in the existing `%LOCALAPPDATA%\SlackClient\pilot` directory. Sign-out deletes it, and `settings.json` (display preferences) is kept. | DPAPI CurrentUser and the per-user directory already isolate Windows users; preferences hold no Slack content. |
| Sign-out | Sign-out calls `auth.revoke` for the token, deletes the credential file, and clears all in-memory clients and conversation, send, image and activity state. | A local delete alone would leave a valid token at Slack. |
| Wrong workspace | A sign-in whose team differs from the configured team calls `auth.revoke` on the issued token and reports `workspace_not_allowed` with a readable message. | No unused token remains, and the user sees why. |
| Diagnostics CLI | Keeps using `testChannel` and `writeScopes`, now optional and development-only in `slackclient.local.json`. The read-cursor `*:write` scopes stay out of the product manifest. They are listed in `config/slack-app-diagnostics.yaml`, to be added to the app only for the runbook's cursor test. | The runbook's diagnostics stay explicit without widening everyday scopes. |

## Owner decisions

All decisions were given in chat on 2026-12-04; the Decisions table records them.

- [x] @user **Decide 0: how the Slack app is registered** — answer in a comment; blocks "Update the manifests for the Inducera app", "Create or update the Slack app per Decide 0", "Investigate Slack distribution for a PKCE desktop app", "Move the owner's installation to the new app registration" and "Remove the pilot app from the pilot workspace"

  Decided: (a), keep the internal app in AnimalOOO.

- [x] @user **Decide 1: which workspaces may sign in** — answer in a comment; blocks the allowlist part of "Replace the pinned identity with the identity from Slack" and "Ship the app configuration"

  Decided: only AnimalOOO.

- [x] @user **Decide 2: sending for colleagues** — answer in a comment; blocks "Replace the pilot write gate"

  Decided: everyone can read and write directly.

- [x] @user **Decide 3: the pilot workspace's name in the public documentation** — answer in a comment; blocks "Align the documentation"

  Decided: keep the name AnimalOOO.

- [x] @user **Decide 4: SlackClient repository ownership and visibility** — answer in a comment; blocks "Publish the SlackClient repository" and "Deliver the app to the colleague's PC"

  Decided: private repository on the owner's GitHub account.

## Target state

- The AnimalOOO Slack app is named SlackClient and shows Inducera AB as developer. Its manifest lists every scope the app requests.
- An AnimalOOO colleague installs SlackClient, clicks Connect and approves in Slack, without editing any file. They see their own conversations, names and previews, and can send.
- A sign-in to another workspace is refused with a readable message, and the issued token is revoked.
- The user can sign out, which revokes the token, deletes the credential file and clears all state. They can then sign in as another Slack user without any data from the first.
- The code is in a private GitHub repository with an Inducera AB copyright notice.

## Scope

**In scope:** the existing app's manifest and developer information, configuration, OAuth, credential storage, every use of the configured user ID in the reader, CLI and web client, sign-out, removal of the pilot write gate, automated tests, the colleague's install path for the verification, the owner's migration, the private repository, and updates to D232, D234, D235, D238, D239 and D240.

**Out of scope:** the two-user live pilot itself (D239), Windows packaging with a bundled runtime (D238 phase 6), distribution to other workspaces or the Slack Marketplace, and rewriting published Git history.

## Plan

- [-] **Investigate Slack distribution for a PKCE desktop app**

  Not needed: the app stays internal (Decide 0). To be dropped.

- [ ] **Update the manifests for the Inducera app**

  Write `config/slack-app.yaml` for the existing internal app. It contains:
  - `display_information` with the name SlackClient and a description naming Inducera AB;
  - the existing redirect, PKCE and token rotation;
  - the product's user scopes: the eight read scopes, `users:read`, `files:read`, `chat:write` and `reactions:write`.

  Replace `slack-app-write.yaml` with `config/slack-app-diagnostics.yaml`, which adds the `*:write` read-cursor scopes for the runbook only. Remove `slack-app-read.yaml` if nothing references it.

- [ ] @user **Create or update the Slack app per Decide 0**

  At api.slack.com, open the existing app in AnimalOOO and go to App Manifest. Paste `config/slack-app.yaml` and save. Under Basic Information, set the app name to SlackClient and fill in the developer information for Inducera AB. If Slack asks for reinstallation or owner approval for the new scopes, approve it. Confirm in a comment.

- [ ] **Replace the pinned identity with the identity from Slack**

  `parseConfig` accepts `clientId` and `teamId`. `userId` is no longer accepted. `testChannel` and `writeScopes` remain optional local keys for the CLI only. After the token exchange:
  - take the user from the OAuth response and confirm user and team with `auth.test`;
  - if the team differs from `teamId`, call `auth.revoke` and fail with `workspace_not_allowed`;
  - otherwise store the user in the credential record (`<clientId>-<teamId>.dpapi`).

  Switch every use of the user ID to the stored identity:
  - `reader.js`: `getClient`, the self ID passed to `readMessages`, `readThread` and `readLatestActivity`, reaction `mine`, and `matchingMessage`;
  - `pilot.js` and `cli.js`: the `auth.test` comparison, `snapshot`'s `latestFromSelf`, and the `postProbe` confirmation.

  Make `reconnect()` keep a public error code so that `GET /api/connect` and the UI show `workspace_not_allowed` with a readable message (add it to `publicErrors`).

- [ ] **Replace the pilot write gate**

  Remove `pilotDestination` and `allowConversationSending` from the reader. Sending and reactions require only the granted scopes and Slack's posting permission (`item.posting`). The CLI write diagnostics keep using the local `testChannel`.

- [ ] **Add sign-out**

  Add `POST /api/disconnect` (same origin, session required). It calls `auth.revoke`, deletes the credential file, and clears the reader's client cache, identity, conversation membership, pending sends, image references and activity tracking. Add a Sign out entry in the UI. Afterwards Connect starts a new sign-in, which may use another Slack account.

- [ ] **Ship the app configuration**

  Commit `config/slackclient.json` with the client ID and team ID. `readConfig` reads it and lets `slackclient.local.json` override it. Update `slackclient.example.json` to show only the local override keys.

- [ ] **Update and extend the automated tests**

  Adjust the existing configuration, OAuth, credential, reader, pilot and CLI tests. Add cases for:

  - the user taken from the OAuth response;
  - a sign-in to another workspace being revoked and reported with `workspace_not_allowed` through `/api/connect`;
  - a credential record from another user, team or client ID being rejected;
  - two Windows users with separate data directories;
  - self-dependent output with the stored identity: the "You" author, `latestIncoming` excluding own messages, `mine` reactions and send matching;
  - sign-out followed by a sign-in as another user, with revoke called and no client, conversation, send, image or activity state left from the first user;
  - sending allowed in any conversation where Slack permits posting, and refused where `posting` is read-only;
  - the product manifest's user scopes covering every scope `oauth.js` can request.

- [ ] **Move the owner's installation to the shipped configuration**

  Keep a copy of the owner's `slackclient.local.json` outside Git. Reduce the file to development keys, or remove it, then start the app and let the owner sign in. Delete the old `<clientId>-<teamId>-<userId>.dpapi` file after the new sign-in works.

- [-] @user **Remove the pilot app from the pilot workspace**

  Not needed: the existing app is kept (Decide 0). To be dropped.

- [ ] **Align the documentation**

  Update D235 §1 and §5:
  - publisher Inducera AB, with the app as an internal app in AnimalOOO;
  - sign-in for all AnimalOOO members, and sign-out with revoke;
  - the known constraints: 10 apps on the free plan, 90 days of visible history on the free plan, and why the app is not distributed.

  Update the README (D234) and BUILD_PLAN.md (D232) status text. In D240, replace the per-tester configuration with: install, Connect, approve in Slack. Keep the diagnostic CLI setup with the local keys and the diagnostic manifest. Record the D243 decisions in D238 and D239 where they still describe open choices.

- [ ] **Publish the SlackClient repository**

  Add the LICENSE file ("Copyright Inducera AB, all rights reserved"). Create a private repository under the owner's GitHub account, add it as `origin` and push `main`. Run the content check in Verification first.

- [ ] **Deliver the app to the colleague's PC**

  This step covers the colleague verification, before phase 6 packaging exists. Give the colleague access to the private repository and clone it, or give them a source archive. Install Node.js 26.14.0 the same way as on the owner's PC (`%LOCALAPPDATA%\SlackClientDev`), then run `npm ci` and `Install-SlackClient.cmd`. Write these steps into D240's install section.

## Verification

- [ ] **Run the automated test suite**

  Run `npm test` with Node.js 26.14.0. Expect all tests to pass, including every case listed in the test step. Record the count in a comment.

- [ ] **Check the shipped files for secrets and personal data**

  Scan tracked files and history in `C:\Projects\SlackClient` for tokens, client secrets, user or channel IDs, and local paths. The deliberately shipped client ID and team ID are expected. Expect nothing else. Record the result in a comment.

- [ ] @user **Sign in with your own account after the update**

  Start SlackClient from the Start menu and click Connect. Approve SlackClient in Slack. Expect your conversation list, names, image previews, a reaction you add, and sending. Confirm in a comment.

- [ ] @user **Let one colleague sign in on their own Windows account**

  On the colleague's PC, after "Deliver the app to the colleague's PC", start SlackClient, click Connect and approve. Expect their own conversations and working sending, with no file editing. Note in a comment whether Slack asked for an owner approval.

- [ ] **Verify sign-out and account switch live**

  On the owner's PC, sign out. Confirm the credential file is gone, the list is empty, and the old token is rejected (`auth.test` returns `invalid_auth` or `token_revoked`). Then sign in again. If a second Slack account is available, sign in with it and confirm that no conversation from the first account appears. Otherwise record that the switch was covered by the automated test only. Record the result in a comment.
