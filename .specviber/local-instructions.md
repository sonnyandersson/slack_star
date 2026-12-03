# Local instructions — slack_star

<!-- spevi:workspaces 27 -->

<!-- This repo owns these instructions. SpecViber renders them into AGENTS.md.
     Keep the workspace marker and ask the agent to rebuild after changing rules. -->

## Stack

SlackClient runs locally on Windows from `C:\Projects\SlackClient` using Node.js 26.14.0, npm 11.21.3, the built-in Node HTTP server, plain HTML/CSS/JavaScript and the Slack Web API SDK. The pilot keeps message history and drafts in memory. SQLite caching and Windows packaging are later product work.

## Key files

- `README.md` — launch command, implemented features and next pilot step.
- `SYSTEMSPEC.md` — product scope, architecture, and security requirements.
- `API_RESEARCH.md` — Slack API assumptions to validate in the proof of concept.
- `BUILD_PLAN.md` — implementation stages and acceptance gates.

## Build, run and test

This repository contains the project documentation. Start the separate application with `C:\Projects\SlackClient\Start-SlackClient.cmd` and run `npm test` from its repository with the pinned Node.js runtime. Follow the proof-of-concept checks in `BUILD_PLAN.md` for live acceptance.

## Project rules

- Keep tokens out of the repository and shared installation files. Keep application code, credentials, and runtime data outside the Apache document root.
- Obtain workspace administrator approval for the test app and any added scopes. Keep live diagnostics in explicitly approved test conversations. The owner authorized composer use across accessible conversations on their installation. Keep Slack posting rules in force and verify the two-user integration checks before rollout to colleagues.

## Language

The project's default language for communication and documentation, including task titles and commit messages, is English. Specific language rules below take precedence.
