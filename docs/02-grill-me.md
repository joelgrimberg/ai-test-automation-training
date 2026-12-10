# Block 2: Get grilled with /grill-me

10:40–11:10 · hands-on

## Goal
Find the holes in your todo app idea before any code exists.

## Steps

### 1. Read the skill (any editor, 3 min)
Open `.github/skills/grill-me/SKILL.md`. It's a few lines long.

It was written by Matt Pocock. We use an older version on purpose (see `NOTICE.md` next to it),
so if you look it up online you'll find a different file.

**Check:** can you say in one sentence what it tells the agent to do?

### 2. Start the interview (Copilot, 15 min)
Start a new conversation, then:

```text
/grill-me I want to build a todo app with an API
```

Answer one question at a time. Short answers are fine. "I don't know yet" is a good answer too.
The agent suggests an answer with each question: disagree when you see it differently.

If it asks several questions at once, say: `One question at a time, please.`

Keep the app small. If a question leads to accounts, sharing or a web page, say it's out of scope.

**Check:** after a few questions, ask yourself: has it found something you hadn't thought of?

### 3. Save the result (same conversation, 5 min)
After about 15 minutes:

```text
Stop the interview here. Write what we decided to notes/grilled.md with three headings:
Decisions, Open questions, Out of scope. Only include what I actually said or agreed to.
Don't write any code.
```

**Check:** read the file. Is every "decision" really yours, or did the agent decide some for you?
Fix those by hand or tell it to.

### 4. Commit (terminal, 2 min)

```powershell
git add -A
git commit -m "Add grilled idea for the todo app"
```

**Check:** `notes/grilled.md` is no longer listed in lazygit.

## Done looks like
`notes/grilled.md` exists, you agree with every line in it, and it's committed.

## Stretch goal
Look at the skill file again. Its author later split it into two skills. Why do you think he did
that? What would *you* change in it?

## Tester lens
This is exploratory testing of an idea. Each question it asks is a defect you might otherwise
have found in production. Your answers feed the spec in block 3.
