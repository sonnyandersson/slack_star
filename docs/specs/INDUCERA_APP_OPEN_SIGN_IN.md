# Inducera-published Slack app and open sign-in — Action spec

<!-- spevi:meta
doc_id: 243
doc_status: backlog
doc_type: action_spec
lifecycle_class: task
areas: [implementation_delivery, client_requirements, slack_api_sync]
relations:
  - part_of: D238
  - depends_on: D235
  - references: D240
  - references: D234
  - depends_on_by: D239
content_updated: 2026-12-03
meta_updated: 2026-12-03
-->

## Summary

SlackClient is built and published by Inducera AB (inducera.eu). The first users are colleagues in the pilot workspace, which has no other role in the product. Today the pilot works for one pre-configured account only: the local configuration pins the workspace ID, the user ID and a test conversation. This spec lets any permitted user sign in with their own Slack consent, adds sign-out, keeps sending behind the two-user gate, and aligns the public documentation and repository ownership with Inducera as publisher. How the Slack app itself is registered is an open owner decision (Decide 0), because Slack throttles distributed apps that are not listed in the Marketplace. This is a Zone 2 work plan with five open owner decisions. Steps that do not depend on them can start first.

## Context and sources

- D238 — `docs/specs/BUILD_SLACKCLIENT_PRODUCT.md`: umbrella; the "Publisher and sign-in" decision and phase 1a.
- D239 — `docs/specs/FOUNDATION_SLACK_API_POC.md`: its two-user live pilot (`Run the approved two-user live pilot`) needs users A and B to sign in without per-user configuration, and includes a read-cursor test where approved.
- D240 — `docs/reports/SLACKCLIENT_PILOT_RUNBOOK.md`: assumes an internal app, a per-tester `slackclient.local.json` and the `testChannel`/`writeScopes` setup; must follow the new model.
- D235 — `SYSTEMSPEC.md`: §1 and §5 describe distribution "to colleagues in the same organisation" and the security model; F10 covers connect/disconnect.
- D234 — `README.md`, D232 — `BUILD_PLAN.md` (P0 names an "intern Slack-testapp"), `API_RESEARCH.md` (records the Tier 3 limits for internal customer-built apps): name the pilot workspace or describe the internal app.
- [Slack changelog 2025-05-29: rate-limit changes for non-Marketplace apps](https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps/): the throttling behind Decide 0.
- Slack help: [Manage app approval](https://slack.com/help/articles/222386767-Manage-app-approval-for-your-workspace) and [free-plan limits](https://slack.com/help/articles/115002422943-Usage-limits-for-free-workspaces); the PKCE guide `https://docs.slack.dev/authentication/using-pkce/`.
- `C:\Projects\SlackClient` code anchors:
  - `src/config.js`: `parseConfig` requires `clientId`, `teamId` and `userId`, and gates writing with `testChannel`, `writeScopes` and `allowConversationSending`. `dataDirectory()` is `%LOCALAPPDATA%\SlackClient\pilot`.
  - `src/oauth.js`: the authorize URL sends `team: config.teamId`.
  - `src/credentials.js`: `credentialStore` names the file `<clientId>-<teamId>-<userId>.dpapi` and rejects a record whose IDs differ from the configuration.
  - `src/reader.js`: `canWriteTo`/`pilotDestination` gate sending and reactions. `config.userId` is the self ID for history, threads, activity (`latestIncoming`), reactions (`mine`) and ambiguous-send matching. `conversations()` returns `teamId: config.teamId`. `getClient` compares `auth.test` with the configuration. `reconnect()` reduces any error to the state `failed`. No sign-out exists.
  - `src/pilot.js` and `src/cli.js`: diagnostic CLI. `inspect`, `watch`, `send` and `mark` use `config.testChannel`; `connect --write` and `mark` use `config.writeScopes`, including the `*:write` read-cursor scopes. `auth.test` is compared with the configured IDs.
  - `web/reader.js`: uses the returned `teamId` for the unread reset and the "Open in Slack" link.
  - `config/slack-app-read.yaml`, `config/slack-app-write.yaml`: neither lists `users:read` or `files:read`, which the reader requests for names and image previews.
  - `Install-SlackClient.cmd` and `src/install-app.js`: create shortcuts to an existing checkout. They do not copy code, run `npm ci` or install Node.js.

## Investigation status

**Investigated at authoring:** the code paths listed above; both manifests; the runbook's per-tester setup; Slack's app-approval and free-plan limits. App approval is an owner setting on all plans. A free workspace allows 10 apps, and SlackClient counts as one. The Slack changelog of 2025-05-29 states: "applications that are commercially distributed outside of the Marketplace (also called "unlisted" apps)" get 1 request per minute and at most 15 objects on `conversations.history` and `conversations.replies`. This applies to new apps and new installations immediately. "Internal customer-built applications are not impacted." The changelog does not define whether an app registered by Inducera and installed in another organisation's workspace counts as distributed. The project's API_RESEARCH.md already assumes internal-app limits. The owner has signed in to the current pilot app; the owner's workspace role was deliberately not checked.

**To be investigated during execution:** only if Decide 0 is (b) or (c), what Slack's distribution checklist requires for a PKCE app with an `http://localhost` redirect, and whether Slack confirms which limits apply. Whether the pilot workspace requires owner approval for the app is observed when the first colleague signs in.

## Decisions

| Decision | Choice | Why |
|---|---|---|
| Identity | The signed-in user and workspace come from Slack's OAuth response and `auth.test`, stored in the credential record. Every use of `config.userId`/`config.teamId` switches to the stored identity. | Removes per-user setup; each Windows user signs in themselves. |
| Shipped configuration | The public client ID, the allowed team IDs (Decide 1) and the sending switch are committed in `config/slackclient.json`. `slackclient.local.json` overrides them for development and may still hold the CLI-only keys below. No client secret exists. | PKCE public clients have no secret; a client ID is visible in every authorize URL. |
| Credential and data location | One DPAPI file `<clientId>.dpapi` per Windows user in the existing `%LOCALAPPDATA%\SlackClient\pilot` directory. Sign-out deletes it; `settings.json` (display preferences) is kept. | DPAPI CurrentUser and the per-user directory already isolate Windows users; preferences hold no Slack content. |
| Sign-out | Calls `auth.revoke` for the token, deletes the credential file and clears all in-memory clients and conversation, send, image and activity state. | A local delete alone would leave a valid token at Slack. |
| Refused workspace | A sign-in to a workspace outside the allowlist calls `auth.revoke` on the issued token and reports `workspace_not_allowed` with a readable message. | No unused token remains, and the user sees why. |
| Diagnostics CLI | Keeps using `testChannel` and `writeScopes`, now optional and development-only in `slackclient.local.json`. The read-cursor `*:write` scopes stay in a separate diagnostic manifest, `config/slack-app-diagnostics.yaml`, which replaces `slack-app-write.yaml`. | The runbook's write and read-cursor diagnostics stay explicit and auditable without widening the product app's scopes. |
| Sending before the two-user gate | The shipped configuration sets `sendingEnabled: false`. The owner and pilot users A/B set it to `true` in their local file. After D239's two-user check passes and the owner approves, the next release sets it to `true`. | Keeps the project rule that colleagues get sending only after the two-user check, while A and B can test sending. |

## Open decisions

> How to answer: write a comment with your choice and why, then check the box. Each decision names the steps that wait for it.

- [ ] @user **Decide 0: how the Slack app is registered** — answer in a comment; blocks "Update the manifests for the Inducera app", "Create or update the Slack app per Decide 0", "Investigate Slack distribution for a PKCE desktop app", "Move the owner's installation to the new app registration" and "Remove the pilot app from the pilot workspace"

  | Option | Recommendation | Why |
  |---|---|---|
  | (a) Internal app in each customer workspace: the app is created inside the pilot workspace, shows Inducera AB as developer, and Inducera people are collaborators. Inducera builds and publishes the code. | (a) | Slack's normal limits apply ("internal customer-built applications are not impacted"). This is how the pilot already works. Each new customer workspace needs its own registration and client ID. |
  | (b) One app registered in Inducera's workspace and distributed unlisted | — | As a new unlisted distributed app, history and threads would likely be limited to 1 call per minute with 15 messages, which makes the reader unusable. |
  | (c) One Inducera app listed in the Slack Marketplace | — | Normal limits and one registration, but requires Slack's review and Marketplace obligations; disproportionate for the first customer. |

- [ ] @user **Decide 1: which workspaces may sign in** — answer in a comment; blocks the allowlist part of "Replace the pinned identity with the identity from Slack" and "Ship the app configuration"

  | Option | Recommendation | Why |
  |---|---|---|
  | (a) Only workspaces listed in the shipped configuration (the pilot workspace now) · (b) any workspace where the app is installed | (a) | Keeps support and risk to the intended audience; another team ID can be added without code changes. Under Decide 0 (a) the app exists only in that workspace anyway. |

- [ ] @user **Decide 2: sending for colleagues** — answer in a comment; blocks "Replace the pilot write gate"

  | Option | Recommendation | Why |
  |---|---|---|
  | (a) Same as the owner: write where Slack permits, switched on after D239's two-user check · (b) read-only for colleagues until a later decision | (a) | The owner already sends across conversations; Slack still enforces posting permissions. The switch mechanism is in the Decisions table. |

- [ ] @user **Decide 3: the pilot workspace's name in the public documentation** — answer in a comment; blocks "Align the documentation"

  | Option | Recommendation | Why |
  |---|---|---|
  | (a) Replace the name with neutral wording ("the pilot workspace") in all current files and keep slack_star public · (b) make slack_star private · (c) keep as is | (a) | The workspace is not part of the product. Earlier commits still contain the name; rewriting published history needs separate authorization. |

- [ ] @user **Decide 4: SlackClient repository ownership and visibility** — answer in a comment; blocks "Publish the SlackClient repository" and "Deliver the app to the colleague's PC"

  | Option | Recommendation | Why |
  |---|---|---|
  | (a) Private repository under an Inducera GitHub account, LICENSE "Copyright Inducera AB, all rights reserved" · (b) public with an open-source license (for example MIT, copyright Inducera AB) | (a) first | Visibility can be changed later. A content check found no secrets or real Slack IDs. Commits are authored with the inducera.eu address, which fits Inducera as publisher. |

## Target state

- The Slack app is registered as decided in Decide 0, shows Inducera AB as developer, and its manifest lists every scope the app requests.
- A colleague installs SlackClient, clicks Connect and approves in Slack, without editing any file, and sees their own conversations, names and previews.
- Sign-in to a workspace outside the allowlist is refused with a readable message, and the issued token is revoked.
- Sending stays off for colleagues until the two-user check passes; Slack's posting permissions always apply.
- The user can sign out, which revokes the token, deletes the credential file and clears all state, and can then sign in as another Slack user without any data from the first.
- Public documentation and repository ownership follow Decide 3 and Decide 4.

## Scope

**In scope:** Slack app registration and manifests, configuration, OAuth, credential storage, every use of the configured identity in the reader, CLI and web client, sign-out, the sending switch, automated tests, the colleague's install path for the verification, the owner's migration, and updates to D232, D234, D235, D238, D239, D240, D243 and API_RESEARCH.md.

**Out of scope:** the two-user live pilot itself (D239), Windows packaging with a bundled runtime (D238 phase 6), a Marketplace listing unless Decide 0 is (c), and rewriting published Git history.

## Plan

- [ ] **Investigate Slack distribution for a PKCE desktop app**

  Only if Decide 0 is (b) or (c); drop this step with a reason otherwise. Read Slack's current "Manage distribution" requirements and the PKCE guide. Confirm whether an app with the PKCE `http://localhost:8765/oauth/callback` redirect and user scopes only can be distributed, which checklist items apply, and which rate limits Slack applies. Record the findings in a comment. If the limits apply, stop and return Decide 0 to the owner.

- [ ] **Update the manifests for the Inducera app**

  After Decide 0. Write `config/slack-app.yaml` with `display_information` naming SlackClient and Inducera AB as developer, the existing redirect, PKCE, token rotation, and the product's user scopes: the eight read scopes, `users:read`, `files:read`, `chat:write` and `reactions:write`. Replace `slack-app-write.yaml` with `config/slack-app-diagnostics.yaml`, which adds the `*:write` read-cursor scopes for the runbook only. Remove `slack-app-read.yaml` if nothing references it.

- [ ] @user **Create or update the Slack app per Decide 0**

  Under (a): at api.slack.com open the existing pilot app, or create a new app from a manifest in the pilot workspace, paste `config/slack-app.yaml`, set the developer information to Inducera AB, and add Inducera collaborators under Collaborators. Under (b) or (c): create the app from the manifest in Inducera's workspace and follow the distribution findings. Post the client ID (public, not a secret) in a comment.

- [ ] **Replace the pinned identity with the identity from Slack**

  `parseConfig` accepts `clientId`, `allowedTeamIds` (Decide 1) and `sendingEnabled`. `teamId` and `userId` are no longer accepted from the shipped configuration. `testChannel` and `writeScopes` remain optional local keys for the CLI only. `oauth.js` sends `team` only as a hint when exactly one team is allowed. After the token exchange, take the team and user from the OAuth response and confirm them with `auth.test`. If the team is outside the allowlist, call `auth.revoke` and fail with `workspace_not_allowed`. Otherwise store the identity in the credential record (`<clientId>.dpapi`). Switch every identity use to the stored identity:

  - `reader.js`: `getClient`, the self ID passed to `readMessages`, `readThread` and `readLatestActivity`, reaction `mine`, `matchingMessage`, and the `teamId` returned by `conversations()`.
  - `pilot.js` and `cli.js`: the `auth.test` comparison, `snapshot`'s `latestFromSelf`, and the `postProbe` confirmation.

  Make `reconnect()` keep a public error code so that `GET /api/connect` and the UI show `workspace_not_allowed` with a readable message (add it to `publicErrors`).

- [ ] **Replace the pilot write gate**

  Per Decide 2: remove `pilotDestination` and `allowConversationSending` from the reader. Sending and reactions require `sendingEnabled`, the granted scopes and Slack's posting permission (`item.posting`). The CLI write diagnostics keep using the local `testChannel`.

- [ ] **Add sign-out**

  Add `POST /api/disconnect` (same origin, session required) that calls `auth.revoke`, deletes the credential file, and clears the reader's client cache, identity, conversation membership, pending sends, image references and activity tracking. Add a Sign out entry in the UI. Afterwards Connect starts a new sign-in, which may use another Slack account.

- [ ] **Ship the app configuration**

  After Decide 0 and Decide 1. Commit `config/slackclient.json` with the client ID, `allowedTeamIds` and `sendingEnabled: false`. `readConfig` reads it and lets `slackclient.local.json` override it. Update `slackclient.example.json` to show only the local override keys.

- [ ] **Update and extend the automated tests**

  Adjust the existing configuration, OAuth, credential, reader, pilot and CLI tests. Add cases for:

  - identity taken from the OAuth response;
  - a workspace outside the allowlist being revoked and reported with `workspace_not_allowed` through `/api/connect`;
  - a credential record from another user or client ID being rejected;
  - two Windows users with separate data directories;
  - self-dependent output with the stored identity: the "You" author, `latestIncoming` excluding own messages, `mine` reactions, send matching and the returned `teamId`;
  - sign-out followed by a sign-in as another user, with revoke called and no client, conversation, send, image or activity state left from the first user;
  - sending refused with `sendingEnabled: false` and allowed with `true`;
  - the product manifest's user scopes covering every scope `oauth.js` can request.

- [ ] **Move the owner's installation to the new app registration**

  After the app exists per Decide 0. Keep a copy of the owner's `slackclient.local.json` outside Git, reduce the file to the local override keys (`sendingEnabled: true`, and CLI keys if needed), start the app and let the owner sign in. Delete the old `<clientId>-<teamId>-<userId>.dpapi` file after the new sign-in works.

- [ ] @user **Remove the pilot app from the pilot workspace**

  Only if Decide 0 created a new registration. After your installation works with it, open the old "SlackClient API Pilot" app at api.slack.com and delete it, or uninstall it under Tools & settings → Manage apps. Confirm in a comment.

- [ ] **Align the documentation**

  Per Decide 3, update every current file in slack_star that names the pilot workspace: README.md (D234), BUILD_PLAN.md (D232), API_RESEARCH.md, D238, D239 and this spec. Update D235 §1 and §5 with the publisher (Inducera AB), the app registration chosen in Decide 0, the workspace allowlist, sign-out with revoke, and the known constraints: 10 apps on the free plan, 90 days of visible history on the free plan, and the non-Marketplace rate limits. Update BUILD_PLAN.md P0's "intern Slack-testapp" to match Decide 0. In D240, replace the per-tester configuration with: install, Connect, approve in Slack; a workspace owner approves the app once only if the workspace requires it. Keep the diagnostic CLI setup with the local keys and the diagnostic manifest.

- [ ] **Publish the SlackClient repository**

  Per Decide 4: add the LICENSE file, create the repository under the chosen Inducera GitHub account, add it as `origin` and push `main`. Before pushing, run the content check in Verification.

- [ ] **Deliver the app to the colleague's PC**

  For the colleague verification, before phase 6 packaging exists. Give the colleague the code by cloning the repository from Decide 4, or with a source archive if they have no access. Install Node.js 26.14.0 the same way as on the owner's PC (`%LOCALAPPDATA%\SlackClientDev`), then run `npm ci` and `Install-SlackClient.cmd`. Write these steps into D240's install section.

## Verification

- [ ] **Run the automated test suite**

  Run `npm test` with Node.js 26.14.0. Expect all tests to pass, including every case listed in the test step. Record the count in a comment.

- [ ] **Check the shipped files for secrets and personal data**

  Scan tracked files and history in `C:\Projects\SlackClient` for tokens, client secrets, real team/user/channel IDs other than the deliberately shipped client ID and allowlist, and local paths. Expect nothing else. Record the result in a comment.

- [ ] @user **Sign in with your own account through the new app registration**

  Start SlackClient from the Start menu and click Connect. Approve SlackClient, shown with Inducera AB as developer, in Slack. Expect your conversation list, names, image previews, a reaction you add, and sending, because your local file sets `sendingEnabled: true`. Confirm in a comment.

- [ ] @user **Let one colleague sign in on their own Windows account**

  On the colleague's PC, after "Deliver the app to the colleague's PC", start SlackClient, click Connect and approve. Expect their own conversations and no file editing, and no sending yet. Note in a comment whether Slack asked for an owner approval.

- [ ] **Verify sign-out and account switch live**

  On the owner's PC, sign out. Confirm the credential file is gone, the list is empty, and the old token is rejected (`auth.test` returns `invalid_auth` or `token_revoked`). Then sign in again. If a second Slack account is available, sign in with it and confirm that no conversation from the first account appears. Otherwise record that the switch was covered by the automated test only. Record the result in a comment.
