# Block 4: Where does your agent live?

11:00–11:45 · 20 min demo, 25 min hands-on

## Goal
Your Copilot CLI is logged in, and you have a screen layout where you can talk to the agent,
edit a little, and watch what changes. You have tried the same small task in VS Code and in the CLI.

All day, "**Copilot CLI**" means `copilot` running in a terminal, and "**Copilot Chat**" means
the chat panel in VS Code, set to **Agent** mode. Where a card says "Copilot", either is fine.

## The question
An agent **pane inside the IDE**, or the agent **in the CLI as the main window** with a small editor beside it?
The demo shows the same small task four times: VS Code with Copilot agent mode, the Copilot CLI,
the Claude CLI (a demo only: you don't need a licence), and tmux and rex.

## Steps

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
1. `Alt+Shift+=` splits side by side. In the new pane, go to the repo folder and run `micro`.
2. With the right pane selected, `Alt+Shift+-` splits it top and bottom. In the new pane, run `lazygit`.
3. `Alt` + arrow keys moves between panes.

```text
┌──────────────────────────────┬──────────────────┐
│                              │  micro           │
│   copilot                    │  (small editor)  │
│   ← this is where you talk   ├──────────────────┤
│                              │  lazygit         │
│                              │  (git diff)      │
└──────────────────────────────┴──────────────────┘
```

`micro` works like a normal editor: `Ctrl+S` saves, `Ctrl+Q` quits. Prefer `nvim`? Use that.
Prefer to stay in VS Code? Use its split terminal: `copilot` on one side, `lazygit` on the other.

**Check:** you can see the agent, an editor and the diff at the same time.

### 4. Give the same prompt twice (Copilot CLI, then Copilot Chat, 10 min)
In the Copilot CLI:

```text
Create a file notes/hello.md with one sentence about what I'm going to learn today.
```

Approve the change when asked. **Check:** the new file shows up in lazygit. Open it in `micro`.

Tell the CLI `Delete notes/hello.md.` Then give the same creating prompt in Copilot Chat in VS Code
(Agent mode), and approve the change there.

**Check:** write down one thing you liked about each. How did you see the change, and how did you approve it?

### 5. Clean up (terminal, 3 min)

Ask either Copilot to delete the file again: `Delete notes/hello.md.`

**Check:** it's gone from lazygit, and `git status` shows nothing new.

## Done looks like
- `copilot` answers you in this folder.
- You can see the agent, an editor and the diff side by side.
- You have tried both the IDE pane and the CLI.

## Stretch goal
Ask Copilot to change one line in a file while that file is open in `micro`. What happens? Which pane do you trust?

## Tester lens
The diff pane is your test oracle. **Never** accept anything you haven't seen in the diff.

---

## Reference: your tooling options

### Two ways to work with an agent

| | **Agent pane in the IDE** (VS Code + Copilot agent mode) | **Agent in the CLI** (`copilot`, `claude`) + small editor |
|---|---|---|
| Main window | The editor. The agent is a side panel | The agent. The editor is a small pane |
| Strong at | Visual diffs, approving per change, getting started | Scripting, loops, parallel sessions, remote machines |
| Weak at | Automating, running several at once | Fewer visuals: you need your own diff view |
| Start here if… | you're new to agents | you want to automate, or you work keyboard-first |

They share the same ideas: `AGENTS.md`, skills and MCP (`.mcp.json`, which both read: check at dry run). What you learn in one,
you can use in the other. There isn't one right setup.

### Ways to build the layout

| Tool | What it is | Runs on | Sessions survive… |
|---|---|---|---|
| **Windows Terminal** (our default) | Split panes | Windows | nothing: close it and they're gone |
| **VS Code split terminal** | Terminal panes next to your editor | Everywhere | nothing |
| **WezTerm / Ghostty / iTerm2** | Terminals with split panes | all / macOS and Linux / macOS | nothing |
| **tmux** | Terminal multiplexer: panes, detach and attach | macOS, Linux, Windows only through WSL | closing the terminal or losing an SSH connection |
| **Zellij** | A multiplexer that shows its shortcuts on screen | macOS, Linux, WSL | same as tmux |
| **rex** | A multiplexer with a server and clients (the trainer's own setup) | Linux | same, and you can attach from another client |

### Can my agent keep working when I close my laptop lid?

tmux doesn't help here. It keeps a session alive when you close the *terminal*. When your
*laptop* sleeps, everything on it stops, tmux included.

What does work:
1. **Run the agent on a machine that stays on:** a dev VM, a home server, or a GitHub Codespace.
   A Codespace stops after 30 minutes without activity by default (terminal output counts as
   activity), and after 12 hours at most.
2. **A cloud agent:** assign a GitHub issue to the Copilot cloud agent. It works in the cloud and
   opens a pull request, which you review like a colleague's.

Short, interactive work happens on your laptop, next to your diff. Long work with a clear issue
and tests can go to an agent that runs without you.
