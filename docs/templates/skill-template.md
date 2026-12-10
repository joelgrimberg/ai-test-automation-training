# Skill template

A skill is a reusable test procedure: one page, one job.

Save it as `.github/skills/<name>/SKILL.md`. The folder name and `name` must match.
In Copilot Chat you can then type `/<name>`.

## Template

```markdown
---
name: your-skill-name
description: What it does. Use when the user asks to ..., says "...", or wants ...
---

# Title

## Input
What the skill needs from the user.

## Steps
1. First step.
2. Second step.

## Output
Exactly what the result looks like.

## Rules
- Things it must always or never do.
```

The `description` decides when the agent picks up your skill. Write it with the words
you would really type.

## Example: `.github/skills/bug-report/SKILL.md`

```markdown
---
name: bug-report
description: Turn rough notes about a bug into a clear bug report. Use when the user says "write a bug report", "log this bug", or pastes notes about something broken.
---

# Bug report

## Input
Rough notes about what went wrong.

## Steps
1. Find what the user did, what they expected and what happened instead.
2. If one of those is missing, ask for it. Don't make it up.
3. Write the report.

## Output
- **Title:** one line, what is broken and where
- **Steps to reproduce:** numbered
- **Expected:** one or two sentences
- **Actual:** one or two sentences
- **Severity:** low, medium or high, with one reason

## Rules
- Only use facts from the notes or the user's answers.
```

## Test your skill
Open a **new** chat and use it. If you have to explain more in the chat, the skill isn't finished.
