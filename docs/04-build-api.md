# Block 4: Build and test the API

13:15–14:10 · hands-on

## Goal
A working todo API with passing tests, and proof that the tests can catch a bug.

## Steps

### 1. Let the agent build it (Copilot, 20 min)
Keep lazygit visible.

```text
/speckit-implement Write the tests before or together with the code. When you're done, run
"npm test" and show me the result. Don't start the server in this session.
```

It will ask to run commands such as `npm install`. Read each one before you approve it.

**Check:** watch the diff while it works. If it goes somewhere you didn't ask for, stop it
(`Esc` in the CLI) and say what you want instead.

**No `tasks.md` from block 3?** Use this instead of the command above:

```text
Build a small todo API in plain JavaScript with ES modules, using Express.
A todo is {"id": number, "title": string, "done": boolean}.
GET /todos (optional ?status=open|done, other values give 400), POST /todos with {"title"}
(201, empty title gives 400), GET /todos/:id, PATCH /todos/:id with {"done"},
DELETE /todos/:id (204). Unknown id gives 404.
Store todos in data/todos.json. data/ is not in git, so create the folder and the file if
they're missing. Code in src/, src/server.js starts it on http://127.0.0.1:3000.
Tests in tests/ with Vitest and supertest, not touching the real data file.
package.json needs "type": "module", "test": "vitest run" and "api": "node src/server.js".
Run "npm test" when you're done.
```

### 2. Check the setup (terminal, 3 min)

```powershell
Get-Content package.json
npm test
```

**Check:** you see `"type": "module"` and `"test": "vitest run"`, the tests pass, and the command
**ends by itself**. If it keeps waiting, press `q` and tell Copilot:
`Change the test script in package.json to "vitest run".`

### 3. Try it yourself (two terminals, 7 min)
In one pane, start the API and leave it running:

```powershell
npm run api
```

In another pane:

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:3000/todos -ContentType 'application/json' -Body '{"title":"buy milk"}'
Invoke-RestMethod "http://127.0.0.1:3000/todos?status=open"
```

**Check:** your todo comes back, with `done` false. Now try to break it: an empty title, an id
that doesn't exist, `?status=banana`. Does it do what your spec says?

Found a bug? Report it like a tester:

```text
Bug: <what I did>. Expected: <what the spec says>. Actual: <what happened>.
First add a test that fails because of this bug, then fix it.
```

**Check:** `npm test` passes. Stop the API with `Ctrl+C`.

### 4. Read the tests critically (Copilot, 8 min)
**Don't skip steps 4 and 5.** They matter more than extra features.

```text
For each requirement in the spec, show which test covers it. List the requirements without a
test, and the tests that would still pass if the code were wrong. Don't change any files yet.
```

**Check:** open one test file yourself. Does each test check the response body, or only the status?

Add what's missing:

```text
Add tests for the gaps you listed. Run "npm test".
```

**Check:** `npm test` passes and ends by itself.

### 5. Plant a bug (editor and terminal, 7 min)
First commit, so you can undo:

```powershell
git add -A
git commit -m "Add todo API with tests"
```

**Check:** lazygit shows no uncommitted files.

Now break something **by hand** in `src/`. For example, make `?status=open` return the done
todos, or return 200 where it should be 404. Save, then:

```powershell
npm test
```

**Check:** does a test fail? If everything passes, you found a hole in your tests.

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
- `npm test` passes and ends by itself.
- You have seen at least one test fail because of a bug you planted.
- Everything is committed.

## If you're stuck
Save your work and jump to the finished state of this block:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/04-api
npm install
```

## Stretch goal
Plant a second, sneakier bug, such as accepting a title of only spaces. Does anything notice?

## Tester lens
Green tests written by the same agent that wrote the code prove very little on their own.
A test you've seen fail is a test you can trust more.
