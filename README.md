# From manual tester to AI-assisted test automator

A one-day, hands-on training. You build a small todo app with an API, test it, and
then build an MCP server so Copilot can use your app. All with AI, on your own laptop.

**There is no starter code.** You prompt your way through the whole day, in Copilot
Chat or the Copilot CLI, and Copilot builds everything. The prompts in `docs/` are
the "code" of this training.

The idea that runs through the whole day: **AI output is a system under test.**
You already have the most important AI skill, which is not believing something until you've checked it.

## Start here

Do this **before** the training day.

1. Install everything on the [prerequisites checklist](#prerequisites-checklist).
2. Clone this repo and open the folder in VS Code.
3. In the VS Code terminal, run `copilot` and log in.
4. Paste the [installation check prompt](#check-your-installation) into the Copilot CLI.
5. Fix every `FAIL`, then run the check again.
6. Send the final table to your trainer.

## Prerequisites checklist

You need Windows and a **GitHub Copilot licence** with agent mode, CLI, MCP and cloud
agent enabled. Your organisation's admin may have to switch these on.

Install these yourself, in a terminal. Start with PowerShell 7: the Copilot CLI prefers it on
Windows, and Spec Kit recommends it too. The
[docs for Spec Kit v1.5.0](https://github.com/github/spec-kit/blob/v1.5.0/docs/installation.md#installing-powershell-7-or-later),
the version we use, say: "Windows PowerShell 5.1 (`powershell.exe`) remains supported but is
deprecated."

| ✓ | Tool | Minimum version | Install |
|---|---|---|---|
| ☐ | PowerShell | 7 | `winget install Microsoft.PowerShell` |
| ☐ | VS Code | 1.116 | `winget install -e --id Microsoft.VisualStudioCode` |
| ☐ | GitHub Copilot in VS Code | built into VS Code | see below |
| ☐ | git | latest | `winget install -e --id Git.Git` |
| ☐ | Node.js | `^22.23.4 \|\| ^24.22.1 \|\| >=26.12.1` (that is: 22.23.4 or later in 22, 24.22.1 or later in 24, or 26.12.1 and up) | `winget install -e --id OpenJS.NodeJS.LTS` |
| ☐ | uv | latest | `winget install -e --id astral-sh.uv` |
| ☐ | Copilot CLI | latest | `winget install GitHub.Copilot` |
| ☐ | lazygit | latest | `winget install -e --id JesseDuffield.lazygit` |
| ☐ | yazi | latest | `winget install sxyazi.yazi` |
| ☐ | Spec Kit (`specify`) | exactly `v1.5.0` | see below |

**Restart VS Code completely** after installing. A new terminal isn't enough: it
doesn't find newly installed tools.

### GitHub Copilot in VS Code

From VS Code 1.116, Copilot (including Copilot Chat) is built in, so there is normally
nothing to install. Open the Extensions view (`Ctrl+Shift+X`), type `@builtin copilot`
and check that **GitHub Copilot** is listed (some versions call it **GitHub Copilot Chat**).
Then sign in with your GitHub account.

If it's missing, update VS Code. If it's still missing, search for **GitHub Copilot Chat** in
the Extensions view and select **Install**, or run:

```powershell
code --install-extension GitHub.copilot-chat
```

### Spec Kit

Install it after uv, with exactly this version:

```powershell
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.5.0
```

If `specify` isn't found afterwards, run this and restart VS Code completely:

```powershell
uv tool update-shell
```

## Check your installation

Start `copilot` in this folder and paste this prompt. When Copilot asks permission to
run a command, check that it only reads a version number.

The prompt can't check Copilot in VS Code, because it's built in. Check that one by hand:
see [GitHub Copilot in VS Code](#github-copilot-in-vs-code).

```text
Check whether my Windows laptop is ready for a training. Run each command below and
compare the version it prints with what's required. Only check: don't install, update or
change anything, and don't create any files.

| Tool        | Command           | Required |
|-------------|-------------------|-----------------|
| VS Code     | code --version    | 1.116 |
| git         | git --version     | any |
| Node.js     | node --version    | 22.23.4 or later in 22, 24.22.1 or later in 24, or 26.12.1 or higher. Versions 23 and 25 fail |
| PowerShell  | pwsh --version    | 7.0 |
| uv          | uv --version      | any |
| Copilot CLI | copilot --version | any |
| lazygit     | lazygit --version | any |
| yazi        | yazi --version    | any |
| Spec Kit    | specify --version | EXACTLY v1.5.0. Not a minimum: newer or older is a FAIL. Ignore a leading "v" |

Reply with one table with the columns Tool, Required, Found and PASS/FAIL. If a command
doesn't work, that is a FAIL. Never guess a version: only report what a command printed.
Under the table, say how to fix each FAIL.
```

## Schedule

| Time | Block | What you have at the end |
|---|---|---|
| 09:00–09:30 | Introduction | A laptop that works |
| 09:30–10:00 | 0. Tooling: where does your agent live? | Your own split-screen layout |
| 10:00–10:40 | 1. From prompt to brief to skill | `AGENTS.md` and your first skill |
| 10:40–11:10 | 2. Get grilled: `/grill-me` | A sharper idea for your app |
| 11:10–11:25 | Break | |
| 11:25–12:35 | 3. Spec-first with GitHub Spec Kit | A spec, a plan and a task list |
| 12:35–13:15 | Lunch | |
| 13:15–14:10 | 4. Build and test the API | A working todo API with passing tests |
| 14:10–14:50 | 5. Loops from the command line | A new feature, built by a test-driven loop |
| 14:50–15:05 | Break | |
| 15:05–16:05 | 6. MCP: let AI use your app | Your own MCP server, connected to Copilot |
| 16:05–16:30 | 7. The AI factory and agents that keep working | A look at teams of agents |
| 16:30–16:45 | Wrap-up | Your next step for Monday |

In block 6 you create `.mcp.json` by prompting and connect the Playwright MCP server. Then you
build your own MCP server, using the prompt in `docs/06-mcp.md`, and add it to the same file.

## Fallen behind?

No problem. There's a checkpoint branch to jump to:

| Branch | Where you are |
|---|---|
| `checkpoint/03-spec` | Spec and task list are done |
| `checkpoint/04-api` | The API works and its tests pass |
| `checkpoint/05-loop` | The loop feature is added |
| `checkpoint/06-mcp` | The MCP server is done |

Save your own work first, then switch. The first line deletes the todos you made while testing,
because the app on another branch may not be able to read them.

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/04-api
npm install
```

Skip `npm install` for `checkpoint/03-spec`: there's no app yet at that point.

## What's in this repo

| Path | What it is |
|---|---|
| `AGENTS.md` | Instructions for the AI. You write these in block 1 |
| `docs/templates/` | Templates for a brief, a skill and the constitution |
| `slides/index.html` | The presentation, in English and Dutch |
| `.github/skills/grill-me/` | The `/grill-me` skill by Matt Pocock (block 2). A pinned older version, MIT licensed |

Everything else (the app, its tests, the MCP server and `.mcp.json`) is made by you and Copilot.
