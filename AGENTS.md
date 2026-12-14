# Instructions for AI agents in this repo

Copilot reads this file in VS Code and in the Copilot CLI. Keep it short.

## What this project is
The material for a one-day training: the slides, the exercise cards (`docs/eng/`, `docs/nl/`) and
the `grill-me` skill. The todo app (Node.js + SQLite) is not in here: participants build it with
Spec Kit in a separate `todo-app` folder.

## Language
Plain JavaScript with ES modules on Node. No TypeScript, no build step, no front-end framework.

## Tests
Vitest and supertest, in `tests/`, run with `npm test`. The test script is `"vitest run"`, never plain `vitest`.
Tests must not touch the real data file.

## Always
- Write or update tests for every change, and run them before saying you're done.
- Keep changes small and tell me which files you changed.

## Never
- Delete or weaken a failing test to make it pass.
- Start the server in the middle of a task unless I ask you to.
