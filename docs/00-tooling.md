# Block 0: Tooling. Where does your agent live?

09:30–10:00 · 15 min demo, 15 min hands-on

## Goal
Your Copilot CLI is logged in, and you have a screen layout where you can talk to the agent
and watch what it changes.

## Steps

All day, "**Copilot CLI**" means `copilot` running in a terminal, and "**Copilot Chat**" means
the chat panel in VS Code, set to **Agent** mode. Where a card says "Copilot", either is fine.

### 1. Check that git knows who you are (terminal, 2 min)
You'll commit your own work today.

```powershell
git config --global user.name
git config --global user.email
```

If either prints nothing, set it:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Check:** both commands now print a value.

### 2. Start the Copilot CLI in this repo (Windows Terminal, 3 min)
Open Windows Terminal with a PowerShell 7 tab, go to the folder where you cloned this repo, and run:

```powershell
copilot
```

Log in if it asks. If it asks whether you trust this folder, say yes.

```text
What is in this folder? Explain in five lines what this repo is for. Don't change anything.
```

**Check:** the answer mentions the training and the todo app. Compare it with `README.md`:
did it make anything up?

### 3. Build your layout (Windows Terminal, 7 min)
1. `Alt+Shift+=` splits side by side. In the new pane, go to the repo folder and run `lazygit`.
2. With the right pane selected, `Alt+Shift+-` splits it top and bottom. In the new pane, run `yazi`.
3. `Alt` + arrow keys moves between panes.

```text
┌──────────────────────────────┬──────────────────┐
│                              │  git diff        │
│   agent (copilot)            │  (lazygit)       │
│   ← this is where you talk   ├──────────────────┤
│                              │  file tree       │
│                              │  (yazi)          │
└──────────────────────────────┴──────────────────┘
```

Prefer to stay in VS Code? Use the split terminal: `copilot` on one side, `lazygit` on the other.

**Check:** you can see the agent and the diff at the same time.

### 4. See a change appear in the diff (Copilot CLI, 3 min)

```text
Create a file notes/hello.md with one sentence about what I'm going to learn today.
```

Approve the change when asked.

**Check:** the new file shows up in lazygit. Open it there and read it. Then delete it:

```text
Delete notes/hello.md.
```

**Check:** it's gone from lazygit.

## Done looks like
- `copilot` answers you in this folder.
- You can see the agent and the diff side by side.

## Stretch goal
Do step 4 again in Copilot Chat in VS Code. What's different about how you see and approve the change?

## Tester lens
The diff pane is your test oracle. **Never** accept anything you haven't seen in the diff.

---

## Reference: your tooling options

### Two ways to work with an agent

| | **Copilot Chat in VS Code** (Agent mode) | **Copilot CLI** (`copilot`) |
|---|---|---|
| Where | Side panel in your editor | A terminal |
| Strong at | Visual diffs, approving per change, getting started | Scripting, loops, parallel sessions, remote machines |
| Weak at | Automating, running several at once | Fewer visuals: you need your own diff view |
| Start here if… | you're new to agents | you want to automate, or you like the keyboard |

They share the same ideas: `AGENTS.md`, skills and MCP (`.mcp.json`, which you create in block 6). What you learn in one,
you can use in the other. There isn't one right setup.

### Ways to build the layout

| Tool | What it is | Runs on | Sessions survive… |
|---|---|---|---|
| **Windows Terminal** (our default) | Split panes | Windows | nothing: close it and they're gone |
| **VS Code split terminal** | Terminal panes next to your editor | Everywhere | nothing |
| **WezTerm / Ghostty / iTerm2** | Terminals with split panes | all / macOS and Linux / macOS | nothing |
| **tmux** | Terminal multiplexer: panes, detach and attach | macOS, Linux, Windows only through WSL | closing the terminal or losing an SSH connection |
| **Zellij** | A multiplexer that shows its shortcuts on screen | macOS, Linux, WSL | same as tmux |

### Can my agent keep working when I close my laptop lid?

tmux doesn't help here. It keeps a session alive when you close the *terminal*. When your
*laptop* sleeps, everything on it stops, tmux included.

What does work:
1. **Run the agent on a machine that stays on:** a dev VM, a home server, or a GitHub Codespace.
   A Codespace stops after 30 minutes without activity by default (terminal output counts as
   activity), and after 12 hours at most.
2. **A cloud agent:** assign a GitHub issue to the Copilot cloud agent. It works in the cloud and
   opens a pull request, which you review like a colleague's. More in block 7.

Short, interactive work happens on your laptop, next to your diff. Long work with a clear issue
and tests can go to an agent that runs without you.
