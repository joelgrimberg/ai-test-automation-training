# Block 3: Spec-first with GitHub Spec Kit

11:25–12:35 · 10 min demo, 60 min hands-on

## Goal
Turn your idea into a spec, a plan and a task list that you have reviewed, before any code.
Keep the app small: you have to be able to review all of it.

## Steps

### 1. Set up Spec Kit in this repo (terminal, 5 min)
Run this in the repo folder:

```powershell
specify init --here --force --integration copilot --script ps
```

Then restart `copilot` (`/exit`, then `copilot`). In VS Code, start a new chat.

**Check:** `.github/skills/` now has folders starting with `speckit-`, next to `grill-me` and
`api-test-case`. Type `/speckit` and see the commands appear (check at dry run). Run
`git status`: your `AGENTS.md` should not show as changed.

### 2. Finish the constitution (editor, then Copilot, 8 min)
The constitution holds the rules everything else must follow. Open
`docs/templates/constitution.md`. It has **two gaps**, marked `>>> GAP`. Replace both lines with
your own rules, in your own words. Save the file.

```text
/speckit-constitution Use the text in docs/templates/constitution.md as our constitution.
Keep my rules as written and don't add new principles.
```

**Check:** open `.specify/memory/constitution.md`. Are both of your rules there, unchanged?
Is there anything you didn't write or agree to?

### 3. Specify what the app does (Copilot, 12 min)

```text
/speckit-specify A small todo API, based on notes/grilled.md. Where that file conflicts with
the contract below, the contract wins, because later exercises depend on it.

A todo is {"id": number, "title": string, "done": boolean}.
- GET /todos returns all todos. GET /todos?status=open or ?status=done filters them.
  Any other status value gives 400.
- POST /todos with {"title": "..."} creates an open todo and returns it with status 201.
  A missing or empty title gives 400.
- GET /todos/{id} returns one todo.
- PATCH /todos/{id} with {"done": true} or {"done": false} updates it and returns it.
- DELETE /todos/{id} removes it and returns 204.
- An unknown id gives 404.

Scope: create, list, get one, mark done, delete, and filter open/done. Nothing more: no auth,
no users, no priorities, no due dates (due dates come in block 5), no web page.
Ask at most 3 questions; when in doubt, leave it out.
```

**Check:** open the new `spec.md` under `specs/`. Can you write a pass/fail test for every
requirement? Did it add features you didn't ask for?

### 4. Clarify (Copilot, 15 min)
This is where testers shine. Don't rush it.

```text
/speckit-clarify Scope: create, list, get one, mark done, delete, and filter open/done. Nothing more: no auth,
no users, no priorities, no due dates (due dates come in block 5), no web page.
Ask at most 3 questions; when in doubt, leave it out.
```

Answer its questions. Then push it further:

```text
List edge cases and boundary values the spec still doesn't cover, such as very long titles,
spaces only, wrong data types and broken JSON. Pick the most important ones, ask me about
them one at a time, and add my answers to the spec. Don't change the contract for paths and
status codes.
Scope: create, list, get one, mark done, delete, and filter open/done. Nothing more: no auth,
no users, no priorities, no due dates (due dates come in block 5), no web page.
Ask at most 3 questions; when in doubt, leave it out.
```

**Check:** your answers appear in `spec.md`.

### 5. Plan (Copilot, 10 min)

```text
/speckit-plan
- Plain JavaScript with ES modules on Node. No TypeScript, no build step.
- A small web framework: Express or Hono. Pick one and say why.
- Store todos in data/todos.json. data/ is not in git, so the app must create the folder
  and the file if they're missing.
- The code goes in src/. src/server.js starts the API on http://127.0.0.1:3000.
- Export the app separately from starting the server, so tests don't need a running server.
- Tests in tests/ with Vitest and supertest. Tests must not touch the real data file.
- package.json must have "type": "module", and these scripts:
  "test": "vitest run" and "api": "node src/server.js".
  Never use plain "vitest": it keeps watching and never exits.
```

**Check:** open `plan.md` next to `spec.md`. Search it for `vitest run`. Is anything in there
that you don't need?

### 6. Make the task list (Copilot, 5 min)

```text
/speckit-tasks Put the tests for each endpoint before or together with its code.
```

**Check:** open `tasks.md`. Is there a test task for every endpoint?

### 7. Commit (terminal, 2 min)

```powershell
git add -A
git commit -m "Add spec, plan and tasks for the todo API"
```

**Check:** lazygit shows no uncommitted files.

## Done looks like
You have `spec.md`, `plan.md` and `tasks.md` under `specs/`, your two rules are in the
constitution, and it's all committed.

**Out of time?** Skip the second prompt in step 4. Don't skip steps 5 and 6.

## If you're stuck
Save your work and jump to the finished state of this block:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/03-spec
```

No `npm install` here: there's no app yet at this point.

## Stretch goal
Run `/speckit-analyze` and read what it says about gaps between your spec, plan and tasks.

## Tester lens
Review the spec as your test basis. Is every requirement testable? Where are the boundary
values? A vague line in the spec becomes a guess in the code.
