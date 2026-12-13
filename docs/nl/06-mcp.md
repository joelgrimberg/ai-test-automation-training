# Blok 6: MCP. Laat AI je app gebruiken

14:55–16:20 · 15 min uitleg, 70 min zelf aan de slag

## Doel
Weten wat MCP is en wanneer je het kiest in plaats van een API. Een bestaande MCP-server (Playwright) koppelen aan **je eigen app**,
en daarna je eigen MCP-server bouwen, zodat Copilot antwoord kan geven op "wat zijn mijn open todo's?" en "vink 'melk kopen' af".

MCP (Model Context Protocol) is een standaardstekker tussen AI-tools en andere software. Een
**server** biedt **tools** aan; een **client**, zoals Copilot, roept ze aan.

De hele dag betekent "Copilot" Copilot Chat in Agent-modus of de Copilot CLI: allebei is goed.

De prompts op deze kaart zijn in het Engels. Kopieer ze zoals ze zijn: zo zijn ze getest.

## MCP of API?

| | **API** | **MCP** |
|---|---|---|
| Wie roept aan | Code die jij schreef: je webpagina, je tests | Een AI-agent, tijdens een gesprek |
| Hoe weet hij wat hij moet aanroepen | Jij leest de docs en schrijft de aanroep | De server *beschrijft* zijn tools in gewone taal, en het model beslist |
| Gedrag | Deterministisch: dezelfde aanroep geeft hetzelfde resultaat | Het model kiest welke tool, wanneer, met welke argumenten |
| Gebruik het als | Een programma betrouwbaar data of acties nodig heeft | Je wilt dat een agent een systeem voor je gebruikt |
| Vandaag | Je webpagina en je tests roepen de todo-API aan | Copilot roept je MCP-server aan, en die roept dezelfde API aan |

Een MCP-server zit meestal **bovenop** een API. Hij vervangt hem niet, en je tests blijven tegen de API draaien.
Bouw geen MCP-server als een script volstaat. Bouw geen API "voor de AI" als een MCP-server bovenop
je bestaande API genoeg is.

## Stappen

### Deel 6a: een bestaande MCP-server koppelen (20 min)

### 1. Start je app (terminal, 2 min)
Gebruik de app uit blok 5. In de repomap:

```powershell
npm start
```

**Laat hem draaien** in dit paneel. Alles hieronder gebruikt hem.

**Controle:** `http://localhost:3000` laat je todo-pagina zien. (Bereikt `localhost` je server? Controleren bij de proefrun.)

Geen werkende app? Neem de afgemaakte uit blok 5. **Stop eerst de API** (`Ctrl+C`), en dan:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05-app
npm install
npm start
```

### 2. Maak `.mcp.json` met de Playwright-server (Copilot, 8 min)
Copilot vindt MCP-servers in een bestand `.mcp.json` in de root van de repo. Je maakt het door te prompten.
Met Playwright MCP kan Copilot een browser besturen.

```text
Create a file .mcp.json in the root of this repo, in the "mcpServers" format, with one server
named "playwright": type "stdio", command "npx",
args ["-y", "@playwright/mcp@0.0.86", "--browser", "msedge"].
Don't create or change any other files.
```

**Controle:** het bestand ziet er zo uit (de spaties kunnen verschillen):

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@playwright/mcp@0.0.86", "--browser", "msedge"]
    }
  }
}
```

Herstart `copilot` (`/exit`, en dan `copilot`). Vraagt hij of je deze map vertrouwt, zeg dan ja.
Controleer daarna of de server bekend is:

```text
/mcp list
```

**Controle:** `playwright` staat in de lijst. Begin in VS Code een nieuwe chat en zoek `playwright` in de toollijst van de
chat, of voer **MCP: List Servers** uit vanuit het Command Palette (controleren bij de proefrun: zowel of VS Code
`.mcp.json` leest, als de precieze namen).

### 3. Laat de agent je app testen (Copilot, 10 min)

```text
Use the Playwright tools to open http://localhost:3000, add the todo "prepare demo", and check that it
appears in the list. Don't change any files.
```

**Controle:** er opent een browser (Edge), en je ziet de agent typen in **jouw** pagina. Kijk daarna zelf: ververs de
pagina in je eigen browser. Staat "prepare demo" erbij? Vraag het ook aan de API:

```powershell
Invoke-RestMethod http://localhost:3000/todos
```

De eerste start kan even duren, omdat de server wordt gedownload. Er kan een map `.playwright-mcp/` in je
repo verschijnen: dat is de eigen uitvoer van de server.

Een agent die *jouw* app via de browser test, is precies het soort tool dat je in testautomatisering tegenkomt.
Geloof zijn verslag niet zomaar: je hebt het net tegen de API gecontroleerd.

---

### Deel 6b: je eigen MCP-server bouwen (50 min)

### 4. Geef Copilot de briefing (Copilot, 25 min)
De app uit stap 1 moet nog draaien: je MCP-server roept hem aan.

```text
Goal: build an MCP server, so that an AI assistant can use my todo API.

Context:
- The API runs separately. Read its base URL from the environment variable TODO_API_URL,
  default http://localhost:3000.
- A todo is {"id": number, "title": string, "done": boolean}.
- GET /todos?status=open|done lists todos filtered by status; without status it lists all.
- POST /todos with {"title": "..."} creates a todo (201). An empty title gives 400.
- PATCH /todos/{id} with {"done": true} completes a todo. Unknown id gives 404.
- Plain JavaScript with ES modules on Node. No TypeScript, no build step.
- Use the official MCP TypeScript SDK, version 2: the package @modelcontextprotocol/server,
  with the stdio transport. Check its README before writing code, and don't mix in the old v1
  package @modelcontextprotocol/sdk.

Done looks like:
- mcp/index.js starts with "node mcp/index.js".
- It has three tools: list_todos with an optional filter ("open", "done", or leave it out for all),
  add_todo(title), and complete_todo(id).
- If the API is not running, or returns an error, the tool result is a clear message: it says
  what went wrong, which URL it tried, and for an unreachable API, to start it with "npm start".
  The server does not crash.
- On an error, write ONE line to stderr, with no stack trace. The tool result is the clear message.

Avoid:
- Changing anything in src/, public/ or tests/.
- Writing anything to stdout except MCP messages. Log to stderr.

Check your work: install what you need with npm, check the file with "node --check
mcp/index.js", call list_todos once with @modelcontextprotocol/inspector@2.18.0 in CLI mode,
and run "npm test".
```

De SDK-versie in deze briefing wordt bij de proefrun opnieuw gecontroleerd.

**Controle:** lees `mcp/index.js` in de diff. Kun je per tool de naam aanwijzen, de invoer, en de
regel die je API aanroept? Staat er in `package.json` nog steeds `"test": "vitest run"`? Is `src/` onaangeroerd gebleven?

### 5. Test hem zonder AI (terminal, 10 min)
Een tester controleert de interface eerst rechtstreeks. In een **tweede** terminalpaneel (de app blijft in het eerste draaien).
Vraagt `npx` "Ok to proceed?", antwoord dan `y`.

```powershell
npx @modelcontextprotocol/inspector@2.18.0 --cli node mcp/index.js --method tools/list
npx @modelcontextprotocol/inspector@2.18.0 --cli node mcp/index.js --method tools/call --tool-name list_todos
```

**Controle:** de eerste somt je drie tools op; de tweede laat dezelfde todo's zien als je API.
(Klik je liever? `npx @modelcontextprotocol/inspector@2.18.0 node mcp/index.js` opent hem in de browser.)

Probeer een tool met verkeerde invoer, zoals een onbekend id (controleren bij de proefrun: de syntax van `--tool-arg`):

```powershell
npx @modelcontextprotocol/inspector@2.18.0 --cli node mcp/index.js --method tools/call --tool-name complete_todo --tool-arg id=9999
```

**Controle:** je krijgt een duidelijke melding over een onbekend id.

Stop nu de app in het eerste paneel (`Ctrl+C`) en voer de `list_todos`-aanroep opnieuw uit.

**Controle:** het **toolresultaat** is je duidelijke melding: die zegt dat de API niet bereikbaar is, en hoe je hem start.
Erboven mag hooguit één logregel staan, nooit een stack trace. De Inspector kan ook een regel `tool_is_error` printen
en eindigen met exitcode 5: dat is de Inspector die meldt dat de tool een fout teruggaf, en dat klopt.
Start de app opnieuw (`npm start`) in het eerste paneel.

### 6. Koppel hem aan Copilot (Copilot, 5 min)
Je voegt je server toe aan **hetzelfde** `.mcp.json`.

```text
Add a server named "todo" to .mcp.json: type "stdio", command "node", args ["mcp/index.js"].
Add it to the existing file and leave the playwright entry exactly as it is.
```

Het pad `mcp/index.js` is relatief, dus start `copilot` in de repomap (controleren bij de proefrun).

**Controle:** lees de diff: één item toegevoegd, verder niets gewijzigd. Herstart `copilot` en voer `/mcp list` uit
(kijk in VS Code opnieuw naar de toollijst). Zowel `playwright` als `todo` staan erin.

### 7. Stel een vraag aan je eigen app (Copilot, 5 min)

```text
What are my open todos? Add a todo "water the plants", and then mark it as done.
```

**Controle:** Copilot gebruikt je tools (je ziet de tool-aanroepen), en het antwoord klopt met de API:
`Invoke-RestMethod "http://localhost:3000/todos?status=open"`. **Ververs daarna de browser**: staat "water the plants" erbij, en is hij afgevinkt?

Leest hij in plaats daarvan de code, of roept hij zelf de API aan? Zeg dan: `Use the todo MCP tool.`

### 8. Commit (terminal, 5 min)

```powershell
git add -A
git commit -m "Add todo MCP server"
```

**Controle:** lazygit laat geen ongecommitte bestanden zien.

## Klaar ziet eruit als
- Copilot heeft je pagina bestuurd via Playwright MCP, en jij hebt zijn verslag gecontroleerd.
- Copilot somt todo's op, voegt ze toe en vinkt ze af via je eigen MCP-server, en de browser laat de wijziging zien.
- Je hebt de duidelijke melding gezien die je krijgt als de API uitstaat.

## Als je vastloopt
Doe dit in deze volgorde:

1. Stop de API: druk op `Ctrl+C` in de terminal waar hij draait. Doe je dat niet, dan kan de nieuwe niet starten:
   poort 3000 is al bezet, en de oude code blijft antwoorden.
2. Daarna:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/06-mcp
npm install
npm start
```

## Extra uitdaging
Gebruik de andere client. Deed je de opdrachten in Copilot Chat, open dan de Copilot CLI in dezelfde map (of
andersom) en stel dezelfde vraag. Ze lezen allebei `.mcp.json`, dus het zou zonder extra instellingen moeten werken
(controleren bij de proefrun). Probeer daarna een onbekend id: `Mark todo 9999 as done.`

## Testersbril
Een MCP-server is een interface, dus test hem ook zo. Wat gebeurt er als de API uitstaat? Met een
onbekend id? Met een lege titel? En leg wat de AI *zegt* dat hij deed naast wat de API laat zien.
