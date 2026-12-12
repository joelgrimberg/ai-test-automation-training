# Block 5: Spec-first with GitHub Spec Kit

**5a** 11:45–12:30 (the *what*) · **5b** 13:15–14:40 (the *how*) · hands-on

## Goal
Build a todo app that runs in the browser, with an API behind it and automated API tests, in
seven phases, **reviewing the output of every phase**. "Just build me something" can't be tested,
because nobody wrote down what *right* means. A spec does.

By the end, this works:
- `npm start`, then `http://localhost:3000` in your browser: you can **add, complete and delete** a todo.
- `npm test` is green, and you've seen a test fail because of a bug you planted.

All day, "**Copilot**" means the Copilot CLI or Copilot Chat in Agent mode: either is fine.

## The seven phases

| Phase | Command | Output | Your review question |
|---|---|---|---|
| 1. Constitution | `/speckit-constitution` | `.specify/memory/constitution.md` | Are both of your rules there, unchanged? |
| Grill | `/grill-me …` | `notes/grilled.md` | Which question surprised you? |
| 2. Specify | `/speckit-specify` | `spec.md` | Can every requirement pass or fail? What did it add that you never asked for? |
| 3. Clarify | `/speckit-clarify` | answers in `spec.md` | Where are the boundary values? |
| 4. Plan | `/speckit-plan` | `plan.md` | Did it pick the stack from the card, or invent its own? |
| 5. Tasks | `/speckit-tasks` | `tasks.md` | Is there a test task for every endpoint? Is it small (about 15 to 20 tasks)? |
| 6. Analyze | `/speckit-analyze` | a consistency report | Do spec, plan and tasks agree? |
| 7. Implement | `/speckit-implement` | code and tests | Are the tests green? Does the app work in the browser? Which tasks are still unchecked? |

---

# Part 5a: the *what* (45 min)

## Steps

### 1. Set up Spec Kit in this repo (terminal, 3 min)
Run this in the repo folder:

```powershell
specify init --here --force --integration copilot --script ps
```

Then restart `copilot` (`/exit`, then `copilot`). In VS Code, start a new chat.

**Check:** `.github/skills/` now has folders starting with `speckit-`, next to `grill-me`. Type `/speckit` and see
the commands appear (check at dry run). Run `git status`: your `AGENTS.md` should not show as changed.

### 2. Finish the constitution (editor, then Copilot, 8 min)
The constitution holds the rules everything else must follow. Open `docs/templates/constitution.md` in `micro` or
VS Code. It has **two gaps**, marked `>>> GAP`. Replace both lines with your own rules, in your own words.
One of them must say what has to be true of **every endpoint**, for example "every endpoint has API tests".
Save the file.

```text
/speckit-constitution Use the text in docs/templates/constitution.md as our constitution.
Keep my rules as written and don't add new principles.
```

**Check:** open `.specify/memory/constitution.md`. Are both of your rules there, unchanged?
Is there anything you didn't write or agree to?

### 3. Get grilled (Copilot, 10 min)
Before you specify anything, let the agent question your idea. It asks **one question at a time**:
it's exploratory testing of an *idea*.

```text
/grill-me I want to build a todo app: a small web page where I can add, complete and delete todos,
with an API behind it that stores them in a file.
```

Answer as you would for a real project. After about 10 minutes, say `That's enough. Save what we decided.`, then:

```text
Create notes/grilled.md with three headings: Decisions, Open questions, and Out of scope.
Use only what I said in this conversation. Don't add anything.
```

**Check:** read `notes/grilled.md`. Is there anything in it you didn't say? Which question surprised you?

### 4. Specify what the app does (Copilot, 12 min)

```text
/speckit-specify A small todo app: a web page and an API, based on notes/grilled.md. Where that
file conflicts with the contract below, the contract wins, because later exercises depend on it.

A todo is {"id": number, "title": string, "done": boolean}.
API:
- GET /todos returns all todos. GET /todos?status=open or ?status=done filters them.
  Any other status value gives 400.
- POST /todos with {"title": "..."} creates an open todo and returns it with status 201.
  A missing or empty title gives 400.
- GET /todos/{id} returns one todo.
- PATCH /todos/{id} with {"done": true} or {"done": false} updates it and returns it.
- DELETE /todos/{id} removes it and returns 204.
- An unknown id gives 404.
Web page, at / on the same server:
- It shows the list of todos, with a form to add one.
- Each todo has a way to mark it done and a way to delete it.
- If the API can't be reached, the page shows a short message.

Scope: create, list, filter open/done, get one, mark done and delete, with one small web page.
Nothing more: no auth, no users, no priorities, no due dates, no edit-title.
Ask at most 3 questions; when in doubt, leave it out.
```

If it asks questions, answer them. Short answers are fine: `A`, or `leave it out`.

**Check:** open the new `spec.md` under `specs/`. Can you write a pass/fail test for every
requirement? Did it add features you didn't ask for?

### 5. Clarify (Copilot, 10 min)
This is where testers shine. Don't rush it.

```text
/speckit-clarify Same scope as before: nothing more. Ask at most 3 questions; when in doubt, leave it out.
```

Answer its questions. **It may ask nothing, and that's fine.** It doesn't mean the spec is complete. Ask yourself
what is still vague, then push it:

```text
List edge cases and boundary values the spec still doesn't cover, such as very long titles,
spaces only, wrong data types and broken JSON. Pick the most important ones, ask me about
them one at a time, and add my answers to the spec. Don't change the contract for paths and
status codes. Ask at most 3 questions; when in doubt, leave it out.
```

**Check:** your answers appear in `spec.md`. Where are the boundary values (an empty title, a title of one
character, a very long one)?

### 6. Commit (terminal, 2 min)

```powershell
git add -A
git commit -m "Add constitution, notes and clarified spec"
```

**Check:** lazygit shows no uncommitted files.

## Done looks like (5a)
`constitution.md`, `notes/grilled.md` and a clarified `spec.md` exist, and it's all committed.

## If you're stuck (5a)
Do these in order. Stop the API first if it's running (`Ctrl+C` in the terminal where it runs); at this point
there normally isn't one.

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05a-spec
```

There's no app yet at this point, so there's no `npm install` for this checkpoint.

**Out of time?** The trainer may run `/speckit-clarify` live with the whole group.

---

# Part 5b: the *how* (85 min)

## Steps

### 7. Plan (Copilot, 8 min)

```text
/speckit-plan
- Plain JavaScript with ES modules on Node. No TypeScript, no build step.
- Express for the API. Store todos in data/todos.json. data/ is not in git, so the app must create
  the folder and the file if they're missing.
- The web page is public/index.html, with plain JavaScript that calls the API with fetch.
  No framework, no bundler, no CDN. Express serves public/ and the API from the same server.
- The code goes in src/. src/server.js starts the server with app.listen(3000), with no host
  argument, so that "localhost" works whether your computer resolves it to IPv4 or IPv6.
- Export the app separately from starting the server, so tests don't need a running server.
- Tests in tests/ with Vitest and supertest, for the API only. Tests must not touch the real data file.
- package.json must have "type": "module", and these scripts:
  "test": "vitest run" and "start": "node src/server.js".
  Never use plain "vitest": it keeps watching and never exits.
```

(Whether `localhost` reaches the server on every Windows laptop: check at dry run.)

**Check:** open `plan.md` next to `spec.md`. Search it for `vitest run`. Did it pick this stack,
or invent its own? Is anything in there that you don't need?

### 8. Make the task list (Copilot, 6 min)

```text
/speckit-tasks Put the tests for each endpoint before or together with its code.
Keep it small: no task for anything that isn't in the spec.
```

**Check:** open `tasks.md`. Is there a test task for every endpoint? Count the tasks: about 15 to 20 is
right. Many more means the scope grew. Ask Copilot to remove what isn't in the spec.

### 9. Commit, then analyze (Copilot, 8 min)

```powershell
git add -A
git commit -m "Add plan and tasks"
```

```text
/speckit-analyze
```

Read the report. It looks for places where your spec, plan and tasks disagree, and rates each finding
CRITICAL, HIGH, MEDIUM or LOW. Fix every CRITICAL and HIGH one now, before any code exists. Don't fix
the MEDIUM and LOW ones: note them (in `notes/analyze.md`), and look at them again after implement.

```text
Fix every CRITICAL and HIGH finding from the analysis in spec.md, plan.md and tasks.md. Change nothing else,
and don't write code. Write the MEDIUM and LOW findings, unchanged, to notes/analyze.md.
```

**Check:** do spec, plan and tasks agree on the endpoints, the web page and the stack? Is every CRITICAL
and HIGH finding gone, and are the other findings in `notes/analyze.md`?

**If you're stuck (5b, tasks):** do these in order. If the API runs, stop it first.

1. Stop the API: press `Ctrl+C` in the terminal where it runs.
2. Then:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05b-tasks
```

There's no app yet at this point, so there's no `npm install` for this checkpoint.

### 10. Implement (Copilot, 34 min)
Keep lazygit visible.

```text
/speckit-implement Write the tests before or together with the code. When you're done, run
"npm test" and show me the result. Don't start the server in this session.
Tell me which tasks you did not finish.
```

It will ask to run commands such as `npm install`. Read each one before you approve it.
Implement is a **loop**: the agent writes code, runs the tests, reads the failures and fixes them, until
they pass. Watch it do that.

**Check:** watch the diff while it works. If it goes somewhere you didn't ask for, stop it
(`Esc` in the CLI) and say what you want instead.

**Tasks still unchecked?** That's common. Two tasks may be about starting the server, which you told it not to do.
Open `tasks.md` and look at what's left:
- Is the work done, but the box isn't ticked? Ask: `Tick the tasks in tasks.md that are done.`
- Is the work not done? Ask: `Continue with the unchecked tasks in tasks.md, except starting the server. Run "npm test" at the end.`

What counts is not every box: it's **the app works, and the tests are green**.

**Tests still red?** Ask: `Run "npm test", and fix one cause at a time, until all tests pass. Don't change or delete a failing test.`

**No `tasks.md`?** Use this instead of the command above:

```text
Build a small todo app in plain JavaScript with ES modules, using Express.
A todo is {"id": number, "title": string, "done": boolean}.
GET /todos (optional ?status=open|done, other values give 400), POST /todos with {"title"}
(201, empty title gives 400), GET /todos/:id, PATCH /todos/:id with {"done"},
DELETE /todos/:id (204). Unknown id gives 404.
Store todos in data/todos.json. data/ is not in git, so create the folder and the file if
they're missing. Code in src/. src/server.js starts it with app.listen(3000), with no host argument.
Serve a web page from public/index.html with plain JavaScript that lists todos, adds one,
marks one done and deletes one.
Tests in tests/ with Vitest and supertest, not touching the real data file.
package.json needs "type": "module", "test": "vitest run" and "start": "node src/server.js".
Run "npm test" when you're done.
```

### 11. Check the setup, then try it in the browser (terminal and browser, 7 min)

```powershell
Get-Content package.json
npm test
```

**Check:** you see `"type": "module"` and `"test": "vitest run"`, the tests pass, and the command
**ends by itself**. If it keeps waiting, press `q` and tell Copilot:
`Change the test script in package.json to "vitest run".`

Now start the app and **leave it running**:

```powershell
npm start
```

Open `http://localhost:3000` in your browser. Add a todo, complete it, add another, delete one. Then
refresh the page.

**Check:** the todos are still there after the refresh. Now try to break it: an empty title, a very long
title. Does it do what your spec says? In a second terminal pane you can also ask the API directly:

```powershell
Invoke-RestMethod http://localhost:3000/todos
```

Found a bug? Report it like a tester:

```text
Bug: <what I did>. Expected: <what the spec says>. Actual: <what happened>.
First add a test that fails because of this bug, then fix it.
```

Stop the app with `Ctrl+C` when you're done.

### 12. Read the tests critically (Copilot, 7 min)

```text
For each requirement in the spec, show which test covers it. List the requirements without a
test, and the tests that would still pass if the code were wrong. Don't change any files yet.
```

**Check:** open one test file yourself. Does each test check the response body, or only the status? The web
page has no automated test today: who checks it? (You just did, by hand.)

Also read `notes/analyze.md`: is any of it still true? Fix or note it.

```text
Add tests for the gaps you listed. Run "npm test".
```

**Check:** `npm test` passes and ends by itself.

### 13. Plant a bug (editor and terminal, 15 min). Don't skip this step
First commit, so you can undo:

```powershell
git add -A
git commit -m "Add todo app with tests"
```

**Check:** lazygit shows no uncommitted files.

Now break something **by hand** in `src/`. For example, make `?status=open` return the done
todos, or return 200 where it should be 404. Save, then:

```powershell
npm test
```

**Check:** does a test fail? If everything passes, you found a hole in your tests. (If a test did catch it,
there's nothing to commit later: that's fine.)

Undo your bug:

```powershell
git restore src
```

**Check:** `npm test` passes again. If you found a hole, close it:

```text
My tests didn't notice when <the bug you planted>. Add a test that would catch it.
Don't change the code in src/.
```

**Check:** run the tests, then commit:

```powershell
git add -A
git commit -m "Close gap found by planting a bug"
```

## Done looks like
- `npm start`, then in the browser at `http://localhost:3000`: add, complete and delete all work.
- `npm test` is green and ends by itself.
- You have seen at least one test fail because of a bug you planted.
- Everything is committed.

## If you're stuck (5b, app)
Do these in order:

1. Stop the API: press `Ctrl+C` in the terminal where it runs. If you don't, the new one can't start:
   port 3000 is already taken, and the old code keeps answering.
2. Then:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05-app
npm install
```

Start the app again with `npm start` when you need it.

**Out of time?** `checkpoint/05b-tasks` or `checkpoint/05-app`: see above.

## Stretch goal: a loop in a script
`/speckit-implement` already loops inside the agent. Here you write the **outer** loop yourself: run
the tests, and while they fail, ask the agent to fix one thing. It uses `--allow-all-tools`, so
**the agent can do anything without asking you**. Read before you run.

### A. Write a failing test first (Copilot)
Due dates are **deliberately outside your spec** (it says "no due dates", and the constitution says to build
only what the spec asks for). This exercise is about the loop. On a real project you would first update the
spec, or run `/speckit-specify` for the change, and only then write tests.

Make sure everything is committed. Then add a feature as tests only:

```text
We're adding due dates. Write tests only, in tests/, and don't change anything in src/.
- POST /todos accepts an optional "dueDate" as YYYY-MM-DD. An invalid date gives 400.
- GET /todos?overdue=true returns only open todos with a dueDate before today.
- A todo that is done, has no due date, or is due today is not overdue.
Use dates far in the past and future, so the tests don't depend on today's date, apart from
the "due today" case.
```

Run `npm test`.

**Check:** **most** of the new tests fail, because the feature doesn't exist yet. A few already pass, such as the
ones about todos without a date. The old tests still pass. Commit the tests: `git add -A; git commit -m "Add due date tests"`.

### B. Ask Copilot to write the loop

```text
Write a PowerShell 7 script loop.ps1 in the repo root. Don't run it.
It must:
1. First save the current commit: $start = git rev-parse HEAD
2. Try at most 5 times. In each try, run "npm test". If it passes ($LASTEXITCODE is 0), stop the loop.
3. If it fails, run:
   copilot -p "The tests are failing. Fix ONE cause. Do not modify files in tests/ or package.json. Don't add or change test config. Don't commit." --allow-all-tools
4. After the loop, run "npm test" once more and print clearly whether it passed or failed.
5. Then show these, so I can see what happened since the start, even if something was committed:
   git log --oneline "$start..HEAD"
   git status --short
   git diff --stat $start
Keep it short, with a comment on each part. It must not commit, push or delete anything.
```

### C. Review it before you run it
Tick every box:

- [ ] **Stops:** it stops when `npm test` succeeds, and it can't run forever (at most 5 tries).
- [ ] **What it runs:** only `npm test`, `copilot -p` and `git rev-parse` / `log` / `status` / `diff`.
- [ ] **The prompt:** it tells the agent to leave `tests/`, `package.json` and the test config alone
      (a new `vitest.config.js` could make Vitest skip your tests), and says "Don't commit."
- [ ] **Starting point:** it saves `$start` *before* the loop and compares with `$start`, not `HEAD`
      (the agent can commit too). `git status` and `git diff` have no folder filter.
- [ ] **Committed after review:** your work is committed, and so is `loop.ps1`. Then any change the agent makes shows up.

```powershell
git add loop.ps1
git commit -m "Add reviewed loop script"
```

### D. Run it and judge the result
In a normal PowerShell pane (not inside `copilot`), with the API stopped:

```powershell
.\loop.ps1
```

If PowerShell refuses to run the script, paste the error into Copilot and ask what it means
before you change any settings (check at dry run). `Ctrl+C` stops the loop.

**Check:** did it end with passing tests? Read what `git status` and `git diff` list. Any changed or new
file **outside `src/`** is suspicious: a new `vitest.config.*`, or a change in `tests/`, `package.json` or
`loop.ps1`. If a file like that affects the tests, the "success" doesn't count. Did `git log` show commits?
Then the agent committed although you asked it not to: read those commits too.

**Ended red?** Five tries weren't enough. Run `.\loop.ps1` once more. Still red? Read the last test output
yourself and decide what the next prompt should say.

When you're done: `git add -A; git commit -m "Add due dates and overdue filter"`.

## Tester lens
`implement` is a loop, and a loop is only as good as its stop condition. Green tests written by the same
agent that wrote the code prove very little on their own. A test you've seen fail is a test you can trust
more. "Don't change the tests" and "Don't commit" are *requests*; comparing with the commit you started from
is your *check*.
