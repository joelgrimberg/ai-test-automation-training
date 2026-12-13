# Blok 4: Waar woont je agent?

11:00–11:45 · 20 min demo, 25 min zelf aan de slag

## Doel
Je Copilot CLI is ingelogd, en je hebt een schermindeling waarin je met de agent praat,
een beetje zelf bewerkt en ziet wat er verandert. Je hebt dezelfde kleine taak geprobeerd in VS Code en in de CLI.

De hele dag betekent "**Copilot CLI**" `copilot` in een terminal, en "**Copilot Chat**"
het chatpaneel in VS Code, ingesteld op **Agent**-modus. Staat er op een kaart "Copilot", dan is allebei goed.

## De vraag
Een agent als **paneel in de IDE**, of de agent **in de CLI als hoofdvenster** met een kleine editor ernaast?
De demo laat dezelfde kleine taak vier keer zien: VS Code met Copilot agent mode, de Copilot CLI,
de Claude CLI (alleen een demo: je hebt geen licentie nodig), en tmux en rex.

## Stappen

### 1. Controleer of git weet wie je bent (terminal, 2 min)
Je commit vandaag je eigen werk.

```powershell
git config --global user.name
git config --global user.email
```

Print een van beide niets, stel het dan in:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Controle:** beide commando's printen nu een waarde.

### 2. Start de Copilot CLI in deze repo (Windows Terminal, 3 min)
Open Windows Terminal met een PowerShell 7-tabblad, ga naar de map waarin je deze repo hebt gekloond, en voer uit:

```powershell
copilot
```

Log in als hij erom vraagt. Vraagt hij of je deze map vertrouwt, zeg dan ja.

```text
What is in this folder? Explain in five lines what this repo is for. Don't change anything.
```

**Controle:** het antwoord noemt de training en de todo-app. Vergelijk het met `README.md`:
heeft hij iets verzonnen?

### 3. Bouw je opstelling (Windows Terminal, 7 min)
1. `Alt+Shift+=` splitst naast elkaar. Ga in het nieuwe paneel naar de repomap en voer `micro` uit.
2. Met het rechterpaneel geselecteerd splitst `Alt+Shift+-` het in boven en onder. Voer in het nieuwe paneel `lazygit` uit.
3. `Alt` + pijltjestoetsen springt tussen de panelen.

```text
┌──────────────────────────────┬──────────────────┐
│                              │  micro           │
│   copilot                    │  (small editor)  │
│   ← this is where you talk   ├──────────────────┤
│                              │  lazygit         │
│                              │  (git diff)      │
└──────────────────────────────┴──────────────────┘
```

`micro` werkt als een gewone editor: `Ctrl+S` slaat op, `Ctrl+Q` sluit af. Liever `nvim`? Gebruik dat.
Blijf je liever in VS Code? Gebruik dan de gesplitste terminal daar: `copilot` aan de ene kant, `lazygit` aan de andere.

**Controle:** je ziet de agent, een editor en de diff tegelijk.

### 4. Geef dezelfde prompt twee keer (Copilot CLI, daarna Copilot Chat, 10 min)
In de Copilot CLI:

```text
Create a file notes/hello.md with one sentence about what I'm going to learn today.
```

Keur de wijziging goed als hij erom vraagt. **Controle:** het nieuwe bestand verschijnt in lazygit. Open het in `micro`.

Zeg tegen de CLI `Delete notes/hello.md.` Geef daarna dezelfde aanmaakprompt in Copilot Chat in VS Code
(Agent-modus), en keur de wijziging daar goed.

**Controle:** schrijf per manier één ding op dat je beviel. Hoe zag je de wijziging, en hoe keurde je hem goed?

### 5. Opruimen (terminal, 3 min)

Vraag een van beide Copilots het bestand weer te verwijderen: `Delete notes/hello.md.`

**Controle:** het is weg uit lazygit, en `git status` laat niets nieuws zien.

## Klaar ziet eruit als
- `copilot` antwoordt je in deze map.
- Je ziet de agent, een editor en de diff naast elkaar.
- Je hebt zowel het IDE-paneel als de CLI geprobeerd.

## Extra uitdaging
Vraag Copilot één regel in een bestand te wijzigen terwijl dat bestand open staat in `micro`. Wat gebeurt er? Welk paneel vertrouw je?

## Testersbril
Het diff-paneel is je testorakel. Keur **nooit** iets goed dat je niet in de diff hebt gezien.

---

## Naslag: je tooling-opties

### Twee manieren om met een agent te werken

| | **Agentpaneel in de IDE** (VS Code + Copilot agent mode) | **Agent in de CLI** (`copilot`, `claude`) + kleine editor |
|---|---|---|
| Hoofdvenster | De editor. De agent is een zijpaneel | De agent. De editor is een klein paneel |
| Sterk in | Visuele diffs, per wijziging goedkeuren, beginnen | Scripts, loops, parallelle sessies, machines op afstand |
| Zwak in | Automatiseren, meerdere tegelijk draaien | Minder visueel: je hebt een eigen diff-weergave nodig |
| Begin hier als… | agents nieuw voor je zijn | je wilt automatiseren, of vooral met het toetsenbord werkt |

Ze delen dezelfde ideeën: `AGENTS.md`, skills en MCP (`.mcp.json`, dat ze allebei lezen: controleren bij de proefrun). Wat je in de ene leert,
kun je in de andere gebruiken. Er is niet één juiste opstelling.

### Manieren om de opstelling te bouwen

| Tool | Wat het is | Draait op | Sessies overleven… |
|---|---|---|---|
| **Windows Terminal** (onze standaard) | Gesplitste panelen | Windows | niets: sluit hem en ze zijn weg |
| **Gesplitste terminal in VS Code** | Terminalpanelen naast je editor | Overal | niets |
| **WezTerm / Ghostty / iTerm2** | Terminals met gesplitste panelen | alles / macOS en Linux / macOS | niets |
| **tmux** | Terminal-multiplexer: panelen, loskoppelen en weer aankoppelen | macOS, Linux, Windows alleen via WSL | het sluiten van de terminal of een verbroken SSH-verbinding |
| **Zellij** | Een multiplexer die zijn sneltoetsen op het scherm laat zien | macOS, Linux, WSL | hetzelfde als tmux |
| **rex** | Een multiplexer met een server en clients (de eigen opstelling van de trainer) | Linux | hetzelfde, en je kunt aankoppelen vanaf een andere client |

### Kan mijn agent doorwerken als ik mijn laptop dichtklap?

tmux helpt hier niet. Het houdt een sessie in leven als je de *terminal* sluit. Gaat je
*laptop* slapen, dan stopt alles wat erop draait, tmux ook.

Wat wel werkt:
1. **Draai de agent op een machine die aan blijft:** een dev-VM, een thuisserver of een GitHub Codespace.
   Een Codespace stopt standaard na 30 minuten zonder activiteit (terminaluitvoer telt als
   activiteit), en na hooguit 12 uur.
2. **Een cloud agent:** wijs een GitHub-issue toe aan de Copilot cloud agent. Die werkt in de cloud en
   opent een pull request, die je reviewt zoals die van een collega.

Kort, interactief werk doe je op je laptop, naast je diff. Lang werk met een duidelijk issue
en tests kan naar een agent die zonder jou draait.
