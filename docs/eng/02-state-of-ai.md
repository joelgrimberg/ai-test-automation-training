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
This repo has a skill you can use before you build anything new: `.github/skills/grill-me/SKILL.md`.
It makes the agent interview you about your idea, one question at a time.
Open it in your editor. How long is it? Could you have written it? Then ask Copilot:

```text
Read .github/skills/grill-me/SKILL.md and explain in five lines what it makes you do. Don't change any files.
```

**Check:** does the explanation match what you read in the file? Did it make anything up?

### AGENTS.md or SKILL.md?

| | `AGENTS.md` | `SKILL.md` |
|---|---|---|
| Loaded | Always, in full | Only the description at first; the full body when relevant |
| Scope | One repo or directory | One task or capability |
| Format | Free Markdown | Frontmatter (name, description) plus Markdown |
| Extras | None | Can include `scripts/`, `references/`, `assets/` |
| Reuse | Specific to that project | Reusable across projects and tools |
| Answers | "What do I need to know to work here?" | "How do I do X well?" |

### Exercise: three small skill exercises (10 min)
1. **Sort it (1 min).** Does each line belong in `AGENTS.md` or in a skill?
   "We test with Vitest" · "How to write a good bug report" · "Tests live in `tests/`" · "How to review a pull request"
2. **Write one (5 min).** Ask Copilot:
   ```text
   Create .github/skills/bug-report/SKILL.md. It turns a rough note into a bug report
   with: title, steps to reproduce, expected result, actual result. Keep it under 20 lines.
   ```
   **Check:** open the file. Does it have a `name` and a `description`? Is the description written as words you'd type?
3. **Test it (4 min).** Open a **new** chat and type: `I clicked save and nothing happened`.
   Did it use your skill? If you had to explain more, the skill isn't finished:
   improve the `description`, not your prompt.

<details>
<summary>Answers to exercise 1</summary>

- `AGENTS.md`: "We test with Vitest" and "Tests live in `tests/`". They're facts about *this* project.
- Skill: "How to write a good bug report" and "How to review a pull request". They're *how to do X well*, in any project.
</details>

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
