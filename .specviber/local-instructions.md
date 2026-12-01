# Local instructions — slack_star

<!-- spevi:workspaces 27 -->

<!-- This repo owns these instructions. SpecViber renders them into AGENTS.md.
     Keep the workspace marker and ask the agent to rebuild after changing rules. -->

## Stack

SlackClient is a proposed local Windows client. The design calls for Node.js LTS, Express, plain HTML/CSS/JavaScript, the Slack Web API SDK, and SQLite. Pin Node.js and choose the package tooling when implementation starts.

## Key files

- `README.md` — project overview and proposed next step.
- `SYSTEMSPEC.md` — product scope, architecture, and security requirements.
- `API_RESEARCH.md` — Slack API assumptions to validate in the proof of concept.
- `BUILD_PLAN.md` — implementation stages and acceptance gates.

## Build, run and test

This repository currently contains documentation only and has no build, run, or test commands. Follow the proof-of-concept checks in `BUILD_PLAN.md` before starting UI implementation.

## Project rules

- Keep tokens out of the repository and shared installation files. Keep application code, credentials, and runtime data outside the Apache document root.
- Obtain workspace administrator approval for the test app and validate the Slack API assumptions with two users before implementing the UI.

## Language

The project's default language for communication and documentation, including task titles and commit messages, is English. Specific language rules below take precedence.
