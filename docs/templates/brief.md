# Brief

A brief is a test plan for the agent. Copy this, fill it in, and paste it into the chat.

## Goal
What do you want, and why?

## Context
What does the agent need to know? Which files, which users, what has been decided already?

## Done looks like
How will you check the result? Write it so that you can answer yes or no.

## Avoid
What should the agent leave alone or not do?

## Check your work
What should the agent run or verify before it says it's finished?

---

## Example

**Goal:** Let users filter todos, so they can see only what's still open.

**Context:** This is the todo API in `src/`. A todo has an id, a title and a done flag.

**Done looks like:** `GET /todos?status=open` returns only open todos, and `?status=done`
only done ones. Any other `status` value returns status 400.

**Avoid:** Changing the other endpoints.

**Check your work:** Add tests for `open`, `done` and an invalid value, then run `npm test`.
