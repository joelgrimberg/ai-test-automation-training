# Block 7: The AI factory and agents that keep working

16:05–16:30 · live demo and discussion, then wrap-up at 16:30

## Goal
See what a team of agents adds over one agent, make a reviewer agent of your own, and see how
work continues with your laptop closed.

## Steps

### 1. Watch the factory demo (7 min)
Your trainer shows three agents: one hands out the work, one builds, one checks. Write down:
- What does the checker see that the builder didn't?
- Where did information get lost between them?

**Check:** you have one answer to each.

### 2. Make your own reviewer agent (Copilot, 5 min)
In Copilot, a custom agent is a file in `.github/agents/`.

```text
Create .github/agents/reviewer.agent.md, a custom agent that reviews code like a tester.
It compares the code in src/ and mcp/ with the spec under specs/, and reports: requirements
that aren't met, missing tests and unhandled errors. For each: the file, the line, the problem
and a test that would show it.
Give it only tools for reading and searching: it must not edit files or run commands.
Look up the correct tool names for the frontmatter instead of guessing.
```

**Check:** open the file. The `tools:` line has nothing that can edit files or run commands
(check at dry run).

### 3. Let it review your work (Copilot CLI, 6 min)
Restart `copilot`, run `/agent`, pick the reviewer, then:

```text
Review the todo API and the MCP server.
```

**Check:** pick one finding and verify it yourself. Is it real? Did the agent change any files?
(lazygit should show only the new agent file.)

### 4. Watch the closed-lid demo (5 min)
Your trainer assigns a GitHub issue ("add a priority field") to the **Copilot cloud agent** and
closes the laptop lid. The work continues in the cloud and ends in a pull request.

**Check:** when the pull request is shown, name one thing you would test before approving it.

### 5. Discuss (2 min)
One agent or a team? A team gives you independent review, fixed roles, fresh context and parallel
work. You pay with overhead, tokens and handoffs that go wrong. Roles have to be set up as well
as described: an agent without the right tools can't do its job.

**Check:** can you name one task at your work for each?

### Wrap-up (16:30–16:45)
Commit your work:

```powershell
git add -A
git commit -m "Add reviewer agent"
```

**Check:** lazygit shows no uncommitted files.

Then, together: one thing that surprised you, and one thing you'll do on Monday.

## Done looks like
You have a reviewer agent, you've verified one of its findings, and you've written down your
next step for Monday.

## If you're stuck
Save your work and start this block from a finished app:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/06-mcp
npm install
```

## Stretch goal
If you have your own GitHub repository with the cloud agent enabled, assign it a small, clear
issue and look at the pull request later.

## Tester lens
The checker *is* a tester. And a pull request from an agent gets the same review as one from a
colleague.
