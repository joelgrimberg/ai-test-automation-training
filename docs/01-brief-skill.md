# Block 1: From prompt to brief to skill

10:00–10:40 · 10 min demo, 30 min hands-on

## Goal
You can write a brief instead of a one-liner, you've given the agent standing instructions
(`AGENTS.md`), and you've made your first skill.

## Steps

### 1. One-liner against brief (Copilot, 6 min)
First the one-liner:

```text
Write test cases for a login page.
```

Start a new conversation (`/clear` in the CLI, **New Chat** in VS Code). Now the brief:

```text
Goal: I want test cases for a login page, so a colleague can run them by hand.

Context: The page has an email field, a password field and a "Log in" button. After 5 wrong
passwords the account is locked for 15 minutes.

Done looks like: a table with columns ID, scenario, steps, expected result. It covers the
happy path, boundary values (the 4th, 5th and 6th wrong attempt) and negative cases.

Avoid: automation code, and features I didn't mention.

Check your work: every rule in the context has at least one test case. Don't create files.
```

**Check:** count what the second answer covers that the first missed. Did either invent a rule?

### 2. Write AGENTS.md (Copilot, 8 min)
Open `AGENTS.md` and read the TODOs. Then paste this, and change the answers to what *you* want:

```text
Fill in every TODO in AGENTS.md with these rules. Keep it short and don't add rules of your own.
- Project: a small todo app with a REST API, and later an MCP server that uses that API.
- Language: plain JavaScript with ES modules on Node. No TypeScript, no build step.
- Tests: Vitest and supertest, in the tests/ folder, run with "npm test". The test script is
  "vitest run", never plain "vitest".
- Always: write or update tests for every change, and run them before saying you're done.
- Never: delete or weaken a failing test to make it pass.
Edit only AGENTS.md. Don't create .github/copilot-instructions.md.
```

**Check:** read the diff. No line starts with `TODO:` any more, and nothing was added that you
didn't ask for.
Use only `AGENTS.md`: Copilot
[combines instruction files](https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference),
and two files can contradict each other.

### 3. Make your first skill (Copilot, 8 min)

```text
Read docs/templates/skill-template.md. Then create .github/skills/api-test-case/SKILL.md.

The skill turns a user story into API test cases: happy path, edge cases and negative cases.
Output: a table with ID, scenario, request, expected status and expected response.
If the story is missing information, the skill asks instead of guessing.
Write the description with the words I would type, such as "test cases for this story".
Keep it to one page.
```

**Check:** the folder name and `name:` are both `api-test-case`. Read every line: is this how
*you* would test?

### 4. Test the skill in a fresh conversation (Copilot, 5 min)
Start a new conversation. In the CLI, first run `/skills reload`. You call a skill with a slash
and its name ([CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills),
[VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)).

```text
/api-test-case As a user I want to add a todo with a title, so that I don't forget it.
```

Your skill asks instead of guessing, so it may ask you questions first. **One round of questions
is fine:** answer them all in one message, and then it should give you the table.

**Check:** you get the table after at most one round of questions, without having to explain how
to write test cases. Did it ask about things the story doesn't say, such as an empty title or a
very long one?

### 5. Fix one thing and commit (Copilot, then terminal, 3 min)
Tell Copilot what was wrong or missing:

```text
Update .github/skills/api-test-case/SKILL.md so that <what you missed in the last result>.
```

**Check:** run the skill again in a new conversation. Is it better? Then commit:

```powershell
git add -A
git commit -m "Add agent instructions and api-test-case skill"
```

**Check:** lazygit shows no uncommitted files.

## Done looks like
- No line in `AGENTS.md` starts with `TODO:`.
- `/api-test-case` gives a usable table in a fresh conversation, after at most one round of questions.
- Both are committed.

## Stretch goal
Write a second skill for something you do every week, such as turning rough notes into a bug report.

## Tester lens
A skill is a reusable test procedure. Test it in a **new** conversation: if you have to add
context in the chat, the skill isn't finished.
