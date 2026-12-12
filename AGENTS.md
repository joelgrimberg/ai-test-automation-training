# Instructions for AI agents in this repo

Copilot reads this file in VS Code and in the Copilot CLI. Keep it short.

## What this project is
A small todo app for a training: a web page in `public/` and a REST API in `src/` that stores
todos in `data/todos.json`. Later an MCP server in `mcp/` that uses the API.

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
