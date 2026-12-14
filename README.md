# From manual tester to AI-assisted test automator

A one-day, hands-on training. You build a small todo app that runs in the browser, with an API
and tests, spec-first with GitHub Spec Kit. Then you build an MCP server so Copilot can use your app.
All with AI, on your own laptop.

**There is no starter code.** You prompt your way through the whole day, in Copilot
Chat or the Copilot CLI, and Copilot builds everything. The prompts in `docs/` are
the "code" of this training (cards in English and Dutch).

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
Windows, and Spec Kit recommends it too. Spec Kit's PowerShell scripts need PowerShell 7 or later (see its
[installation docs](https://github.github.io/spec-kit/installation.html#installing-powershell-7-or-later)).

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
| ☐ | micro (a small editor) | latest | `winget install zyedidia.micro` |
| ☐ | Spec Kit (`specify`) | latest | see below |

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

Install it after uv, as the [Spec Kit quickstart](https://github.github.io/spec-kit/quickstart.html) does:

```powershell
uv tool install specify-cli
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
| micro       | micro --version   | any |
| Spec Kit    | specify --version | any |

Reply with one table with the columns Tool, Required, Found and PASS/FAIL. If a command
doesn't work, that is a FAIL. Never guess a version: only report what a command printed.
Under the table, say how to fix each FAIL.
```

## Schedule

| Time | Block | Type | Output by the end of the block |
|---|---|---|---|
| 09:00–09:30 | 1. Intro: the subject (AI), agenda, the "don't touch it" video, quick laptop check (by prompting) | — | Everyone's environment works |
| 09:30–10:15 | 2. State of AI: five levels | Demo + talk | A map of the levels; the cloud-agent issue is assigned (comes back at the wrap-up) |
| 10:15–10:45 | 3. The effects of AI | Discussion | Each person's "one thing I'll watch out for" |
| 10:45–11:00 | ☕ Break | | |
| 11:00–11:45 | 4. Where does your agent live? VS Code + Copilot, Copilot CLI, Claude CLI, tmux, rex | Demo 20 / hands-on 25 | Their own layout: agent CLI + small editor + diff |
| 11:45–12:30 | 5a. Spec Kit, together, following the [quickstart](https://github.github.io/spec-kit/quickstart.html): constitution → specify → clarify | Hands-on | A new `todo-app` folder with a constitution and a clarified spec |
| 12:30–13:15 | 🍽 Lunch | | |
| 13:15–14:40 | 5b. Spec Kit, together: plan → checklist → tasks → analyze → implement → converge | Hands-on | Todo app (Node.js + SQLite) running in the browser, tests green |
| 14:40–14:55 | ☕ Break | | |
| 14:55–16:20 | 6. MCP: what it is, MCP vs API, connect one, build one | Concept 15 / hands-on 70 | Playwright MCP driving *their own* app, plus their own todo MCP server |
| 16:20–16:45 | Wrap-up: review the cloud agent's PR together, retro, Monday | — | Each person's personal next step |

Each block has a page, in English in `docs/eng/` and in Dutch in `docs/nl/`:

| Block | English | Nederlands |
|---|---|---|
| 2. State of AI | [02-state-of-ai](docs/eng/02-state-of-ai.md) | [02-state-of-ai](docs/nl/02-state-of-ai.md) |
| 3. Effects of AI | [03-effects](docs/eng/03-effects.md) | [03-effects](docs/nl/03-effects.md) |
| 4. Tooling | [04-tooling](docs/eng/04-tooling.md) | [04-tooling](docs/nl/04-tooling.md) |
| 6. MCP | [06-mcp](docs/eng/06-mcp.md) | [06-mcp](docs/nl/06-mcp.md) |

The prompts are in English on both versions: copy them as they are.

For **Spec Kit** there's no card: we follow the official
[Spec Kit quickstart](https://github.github.io/spec-kit/quickstart.html) together, step by step, and build
our todo app (Node.js + SQLite) instead of its example app. You create it in a new folder, `todo-app`,
**next to** this repo, not inside it.
You create `.mcp.json` yourself in block 6, by prompting.

## Fallen behind?

Raise your hand, or pair up with a neighbour. We do Spec Kit together, step by step, so nobody is left behind there.
There are no checkpoint branches.

## What's in this repo

| Path | What it is |
|---|---|
| `AGENTS.md` | Instructions for the AI: the rules of this project |
| `docs/eng/`, `docs/nl/` | One page per block, with the prompts, in English and in Dutch |
| `slides/index.html` | The presentation, in English and Dutch |
| `.github/skills/grill-me/` | The `/grill-me` skill by Matt Pocock. A pinned older version, MIT licensed |

The todo app itself is not in this repo: you create it with Spec Kit in its own folder, `todo-app`, next to this one.
Its code, tests, `mcp/` and `.mcp.json` are made there, by you and Copilot.
