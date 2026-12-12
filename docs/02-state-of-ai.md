# Block 2: State of AI. Five levels of working with AI

09:30–10:15 · demo and talk. Nothing to build: this page is your handout.

## Goal
You can place any AI tool on a map of five levels, say who is in control at each level, and
recognise a **skill** when you see one.

The same idea, a small todo app, runs through all five demos. What changes is the level, not the task.

## The five levels

| Level | What it is | Demo in the room | Who is in control |
|---|---|---|---|
| **1. Autocomplete** | The editor guesses the next line or lines | Copilot's grey "ghost text" in VS Code | You, line by line |
| **2. Assistant (small prompts)** | A chat answers one question at a time | "Write a test for this function" in Copilot Chat | You, per question |
| **3. Big assistant (projects)** | An agent reads and changes a whole repo. It learns the project from `AGENTS.md` and **skills** | Copilot agent mode on a repo, and a look inside a skill | You, per task. You review the diff |
| **4. Agentic team** | Several agents with fixed roles hand work to each other | A router, a builder and a checker agent, side by side in terminal panes | You, per assignment. The checker reviews first |
| **5. Factory** | Agents that keep working without you: on a schedule, in the cloud, from an issue | A GitHub issue assigned to the **Copilot cloud agent**, while the laptop lid is closed | You, at the end. You review the pull request |

**Tester lens:** the higher the level, the later you see the work, and the more your review *is* the
quality gate.

## What is a skill?
A skill is a **folder with one page of instructions**, which the agent loads when it's relevant:

```text
.github/skills/<name>/SKILL.md
```

- The page starts with a header (frontmatter) with a `name` and a `description`.
  Write the description as the **words you would type**, such as "test cases for this story",
  because the agent uses it to decide when the skill applies.
- The rest is plain text: what to do, in what order, and what the output looks like.
- You call a skill with a slash and its name, for example `/grill-me`.
  ([Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills),
  [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills))

A skill is a **reusable test procedure**: write it once, run it the same way every time.

### Look at one
This repo has a skill that you will use in block 5: `.github/skills/grill-me/SKILL.md`.
It makes the agent interview you about your idea, one question at a time.
Open it in your editor. How long is it? Could you have written it? Then ask Copilot:

```text
Read .github/skills/grill-me/SKILL.md and explain in five lines what it makes you do. Don't change any files.
```

**Check:** does the explanation match what you read in the file? Did it make anything up?

## The lid question
"What happens to my agent when I close my laptop lid?" At level 5 the answer is: it keeps working,
if it isn't running on your laptop. See the end of [`04-tooling.md`](04-tooling.md).

## Team trade-offs (level 4)
- **You gain:** independent review, fixed roles, clean contexts, work in parallel.
- **You pay:** overhead, tokens, and handoffs that go wrong.
- One example from practice: the reviewer agent couldn't report its verdict, because it had been given too few tools.
  Roles have to be *set up*, not only described.

## Tester lens
**A skill is a reusable test procedure, and a cloud agent's pull request is a system under test.**
You'll review one at the wrap-up: does it match the issue, and are there tests?
