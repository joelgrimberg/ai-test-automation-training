# Block 5: Loops from the command line

14:10–14:50 · 10 min demo, 30 min hands-on

## Goal
Let an agent work in a loop until your tests pass, with a stop condition you have checked.

An agent loop is think, act, observe, repeat. Here we write the outer loop ourselves: run the
tests, and while they fail, ask the agent to fix one thing.

## Steps

### 1. Write the failing test first (Copilot, 8 min)
The new feature: todos get a due date, and you can ask for the overdue ones.

```text
We're adding due dates. Write tests only, in tests/, and don't change anything in src/.
- POST /todos accepts an optional "dueDate" as YYYY-MM-DD. An invalid date gives 400.
- GET /todos?overdue=true returns only open todos with a dueDate before today.
- A todo that is done, has no due date, or is due today is not overdue.
Use dates far in the past and future, so the tests don't depend on today's date, apart from
the "due today" case.
```

**Check:** read the tests. Is this what *you* mean by overdue? Then:

```powershell
npm test
```

**Check:** the new tests **fail**, because the feature doesn't exist yet. The old ones still pass.

### 2. Lock the test (terminal, 2 min)

```powershell
git add -A
git commit -m "Add failing tests for overdue filter"
```

**Check:** lazygit shows no uncommitted files. From now on, any change is the loop's doing.

### 3. Ask Copilot to write the loop (Copilot, 5 min)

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

**Check:** `loop.ps1` exists and has **not** been run.

### 4. Review it before you run it (editor, 5 min)
`--allow-all-tools` lets the agent do **anything** without asking you. Read the script and
tick every box:

- [ ] **Exit condition:** it stops when `npm test` succeeds, and only then reports success.
- [ ] **Max tries:** it can't run forever.
- [ ] **What it runs:** only `npm test`, `copilot -p` and `git rev-parse` / `log` / `status` / `diff`. Nothing else.
- [ ] **What it changes:** the script itself doesn't commit, push or delete.
- [ ] **The prompt:** it tells the agent to leave `tests/`, `package.json` and the test config alone,
      and says "Don't commit."
- [ ] **Whole repo:** `git status` and `git diff` at the end have no folder filter. A new file such
      as `vitest.config.js` can tell Vitest to skip your tests without touching `tests/`.
- [ ] **Starting point:** it saves `$start` *before* the loop, and compares with `$start`, not `HEAD`.
      The agent can commit too, and then a comparison with `HEAD` would show nothing.
- [ ] **Safety net:** your work is committed (step 2).
- [ ] **Committed after review:** `loop.ps1` is committed, so any change the agent makes to it shows up.

Anything not ticked? Tell Copilot what's wrong, and read it again. When everything else is
ticked, commit the script and tick the last box:

```powershell
git add loop.ps1
git commit -m "Add reviewed loop script"
```

**Check:** all nine boxes are ticked, and lazygit shows no uncommitted files.

### 5. Run the loop (terminal, 7 min)
In a normal PowerShell pane (not inside `copilot`):

```powershell
.\loop.ps1
```

Watch lazygit while it runs. `Ctrl+C` stops it.

If PowerShell refuses to run the script, paste the error into Copilot and ask what it means
before you change any settings (check at dry run).

**Check:** did it end with passing tests? Now read what `git status` and `git diff` list. Any
changed or new file **outside `src/`** is suspicious: for example a new `vitest.config.*`,
or a change in `tests/`, `package.json` or `loop.ps1`. If a file like that
affects the tests, the "success" doesn't count. Did `git log` show any
commits? Then the agent committed although you asked it not to: read those commits too.

### 6. Review the result (lazygit, 3 min)
Read the diff in `src/` (in lazygit, including any commits the agent made). Then try the feature yourself with `npm run api`, or ask:

```text
Explain the changes in src/ in five lines. Is there a case where the tests pass but the
overdue filter is still wrong? Don't change any files.
```

**Check:** you've read every changed line. Then commit:

```powershell
git add -A
git commit -m "Add due dates and overdue filter"
```

**Check:** lazygit shows no uncommitted files.

## Done looks like
- You reviewed and committed `loop.ps1` before running it.
- The tests pass, and the loop didn't touch them.
- The feature is committed.

## If you're stuck
Save your work and jump to the finished state of this block:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05-loop
npm install
```

## Stretch goal
What happens if the agent is allowed to change the tests? Try it on a separate branch:
1. `git switch -c experiment`
2. Remove "Do not modify files in tests/ or package.json." from the prompt in `loop.ps1`.
3. Add a test that expects something impossible, and commit: `git add -A; git commit -m "Experiment"`
4. Run `.\loop.ps1` and read what it did to your tests.
5. Throw nothing away by accident: `git add -A; git commit -m "Experiment result"`, then `git switch -`.

## Tester lens
A loop is only as good as its stop condition. "Don't change the tests" and "Don't commit" are
*requests*; comparing with the commit you started from is your *check*. Weak tests give you a loop that "succeeds" while the code is wrong.
