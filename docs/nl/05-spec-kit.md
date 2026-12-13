# Blok 5: Eerst de spec, met GitHub Spec Kit

**5a** 11:45–12:30 (het *wat*) · **5b** 13:15–14:40 (het *hoe*) · zelf aan de slag

## Doel
Bouw een todo-app die in de browser draait, met een API erachter en geautomatiseerde API-tests, in
zeven fases, en **controleer het resultaat van elke fase**. "Bouw maar iets" is niet te testen,
want niemand heeft opgeschreven wat *goed* is. Een spec doet dat wel.

Aan het eind werkt dit:
- `npm start`, en dan `http://localhost:3000` in je browser: je kunt een todo **toevoegen, afvinken en verwijderen**.
- `npm test` is groen, en je hebt een test zien falen door een bug die je er zelf in stopte.

De hele dag betekent "**Copilot**" de Copilot CLI of Copilot Chat in Agent-modus: allebei is goed.

De prompts op deze kaart zijn in het Engels. Kopieer ze zoals ze zijn: zo zijn ze getest, en Copilot
werkt er het best mee.

## De zeven fases

| Fase | Commando | Resultaat | Jouw reviewvraag |
|---|---|---|---|
| 1. Constitution | `/speckit-constitution` | `.specify/memory/constitution.md` | Staan je twee regels erin, ongewijzigd? |
| Grill | `/grill-me …` | `notes/grilled.md` | Welke vraag verraste je? |
| 2. Specify | `/speckit-specify` | `spec.md` | Kan elke eis slagen of falen? Wat heeft hij toegevoegd waar je nooit om vroeg? |
| 3. Clarify | `/speckit-clarify` | antwoorden in `spec.md` | Waar zitten de grenswaarden? |
| 4. Plan | `/speckit-plan` | `plan.md` | Koos hij de stack van de kaart, of verzon hij er zelf een? |
| 5. Tasks | `/speckit-tasks` | `tasks.md` | Is er een testtaak voor elk endpoint? Is het klein (zo'n 15 tot 20 taken)? |
| 6. Analyze | `/speckit-analyze` | een consistentierapport | Kloppen spec, plan en taken met elkaar? |
| 7. Implement | `/speckit-implement` | code en tests | Zijn de tests groen? Werkt de app in de browser? Welke taken staan nog open? |

---

# Deel 5a: het *wat* (45 min)

## Stappen

### 1. Zet Spec Kit op in deze repo (terminal, 3 min)
Voer dit uit in de repomap:

```powershell
specify init --here --force --integration copilot --script ps
```

Herstart daarna `copilot` (`/exit`, en dan `copilot`). Begin in VS Code een nieuwe chat.

**Controle:** in `.github/skills/` staan nu mappen die met `speckit-` beginnen, naast `grill-me`. Typ `/speckit` en kijk of
de commando's verschijnen (controleren bij de proefrun). Voer `git status` uit: je `AGENTS.md` hoort niet als gewijzigd te verschijnen.

### 2. Maak de constitution af (editor, daarna Copilot, 8 min)
De constitution bevat de regels waar al het andere zich aan moet houden. Open `docs/templates/constitution.md` in `micro` of
VS Code. Er zitten **twee gaten** in, gemarkeerd met `>>> GAP`. Vervang beide regels door je eigen regels, in je eigen woorden.
Eén ervan moet zeggen wat er voor **elk endpoint** moet gelden, bijvoorbeeld "every endpoint has API tests".
Sla het bestand op.

```text
/speckit-constitution Use the text in docs/templates/constitution.md as our constitution.
Keep my rules as written and don't add new principles.
```

**Controle:** open `.specify/memory/constitution.md`. Staan je twee regels erin, ongewijzigd?
Staat er iets in dat je niet hebt geschreven of waar je niet mee hebt ingestemd?

### 3. Laat je doorzagen (Copilot, 10 min)
Voordat je iets specificeert, laat je de agent je idee bevragen. Hij stelt **één vraag tegelijk**:
het is exploratory testing van een *idee*.

```text
/grill-me I want to build a todo app: a small web page where I can add, complete and delete todos,
with an API behind it that stores them in a file.
```

Antwoord zoals je dat bij een echt project zou doen. Zeg na zo'n 10 minuten `That's enough. Save what we decided.`, en daarna:

```text
Create notes/grilled.md with three headings: Decisions, Open questions, and Out of scope.
Use only what I said in this conversation. Don't add anything.
```

**Controle:** lees `notes/grilled.md`. Staat er iets in dat je niet hebt gezegd? Welke vraag verraste je?

### 4. Specificeer wat de app doet (Copilot, 12 min)

```text
/speckit-specify A small todo app: a web page and an API, based on notes/grilled.md. Where that
file conflicts with the contract below, the contract wins, because later exercises depend on it.

A todo is {"id": number, "title": string, "done": boolean}.
API:
- GET /todos returns all todos. GET /todos?status=open or ?status=done filters them.
  Any other status value gives 400.
- POST /todos with {"title": "..."} creates an open todo and returns it with status 201.
  A missing or empty title gives 400.
- GET /todos/{id} returns one todo.
- PATCH /todos/{id} with {"done": true} or {"done": false} updates it and returns it.
- DELETE /todos/{id} removes it and returns 204.
- An unknown id gives 404.
Web page, at / on the same server:
- It shows the list of todos, with a form to add one.
- Each todo has a way to mark it done and a way to delete it.
- If the API can't be reached, the page shows a short message.

Scope: create, list, filter open/done, get one, mark done and delete, with one small web page.
Nothing more: no auth, no users, no priorities, no due dates, no edit-title.
Ask at most 3 questions; when in doubt, leave it out.
```

Stelt hij vragen, beantwoord ze dan. Korte antwoorden zijn prima: `A`, of `leave it out`.

**Controle:** open de nieuwe `spec.md` onder `specs/`. Kun je voor elke eis een test schrijven die slaagt of faalt?
Heeft hij functies toegevoegd waar je niet om vroeg?

### 5. Clarify (Copilot, 10 min)
Hier blinken testers uit. Neem er de tijd voor.

```text
/speckit-clarify Same scope as before: nothing more. Ask at most 3 questions; when in doubt, leave it out.
```

Beantwoord zijn vragen. **Het kan zijn dat hij niets vraagt, en dat is prima.** Het betekent niet dat de spec compleet is. Vraag jezelf
af wat er nog vaag is, en duw dan door:

```text
List edge cases and boundary values the spec still doesn't cover, such as very long titles,
spaces only, wrong data types and broken JSON. Pick the most important ones, ask me about
them one at a time, and add my answers to the spec. Don't change the contract for paths and
status codes. Ask at most 3 questions; when in doubt, leave it out.
```

**Controle:** je antwoorden staan in `spec.md`. Waar zitten de grenswaarden (een lege titel, een titel van één
teken, een heel lange)?

### 6. Commit (terminal, 2 min)

```powershell
git add -A
git commit -m "Add constitution, notes and clarified spec"
```

**Controle:** lazygit laat geen ongecommitte bestanden zien.

## Klaar ziet eruit als (5a)
`constitution.md`, `notes/grilled.md` en een uitgekristalliseerde `spec.md` bestaan, en alles is gecommit.

## Als je vastloopt (5a)
Doe dit in deze volgorde. Stop eerst de API als die draait (`Ctrl+C` in de terminal waar hij draait); op dit moment
draait er normaal gesproken nog geen.

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05a-spec
```

Er is op dit moment nog geen app, dus voor dit checkpoint hoef je geen `npm install` te doen.

**Geen tijd meer?** De trainer kan `/speckit-clarify` live met de hele groep doen.

---

# Deel 5b: het *hoe* (85 min)

## Stappen

### 7. Plan (Copilot, 8 min)

```text
/speckit-plan
- Plain JavaScript with ES modules on Node. No TypeScript, no build step.
- Express for the API. Store todos in data/todos.json. data/ is not in git, so the app must create
  the folder and the file if they're missing.
- The web page is public/index.html, with plain JavaScript that calls the API with fetch.
  No framework, no bundler, no CDN. Express serves public/ and the API from the same server.
- The code goes in src/. src/server.js starts the server with app.listen(3000), with no host
  argument, so that "localhost" works whether your computer resolves it to IPv4 or IPv6.
- Export the app separately from starting the server, so tests don't need a running server.
- Tests in tests/ with Vitest and supertest, for the API only. Tests must not touch the real data file.
- package.json must have "type": "module", and these scripts:
  "test": "vitest run" and "start": "node src/server.js".
  Never use plain "vitest": it keeps watching and never exits.
```

(Of `localhost` de server op elke Windows-laptop bereikt: controleren bij de proefrun.)

**Controle:** open `plan.md` naast `spec.md`. Zoek erin naar `vitest run`. Koos hij deze stack,
of verzon hij er zelf een? Staat er iets in dat je niet nodig hebt?

### 8. Maak de takenlijst (Copilot, 6 min)

```text
/speckit-tasks Put the tests for each endpoint before or together with its code.
Keep it small: no task for anything that isn't in the spec.
```

**Controle:** open `tasks.md`. Is er een testtaak voor elk endpoint? Tel de taken: zo'n 15 tot 20 is
goed. Veel meer betekent dat de scope is gegroeid. Vraag Copilot weg te halen wat niet in de spec staat.

### 9. Commit, en dan analyze (Copilot, 8 min)

```powershell
git add -A
git commit -m "Add plan and tasks"
```

```text
/speckit-analyze
```

Lees het rapport. Het zoekt plekken waar je spec, plan en taken het niet met elkaar eens zijn, en geeft elke bevinding
de waardering CRITICAL, HIGH, MEDIUM of LOW. Los elke CRITICAL en HIGH nu op, voordat er code bestaat. Los
de MEDIUM en LOW niet op: noteer ze (in `notes/analyze.md`), en bekijk ze na implement opnieuw.

```text
Fix every CRITICAL and HIGH finding from the analysis in spec.md, plan.md and tasks.md. Change nothing else,
and don't write code. Write the MEDIUM and LOW findings, unchanged, to notes/analyze.md.
```

**Controle:** zijn spec, plan en taken het eens over de endpoints, de webpagina en de stack? Is elke CRITICAL-
en HIGH-bevinding weg, en staan de andere bevindingen in `notes/analyze.md`?

**Als je vastloopt (5b, taken):** doe dit in deze volgorde. Draait de API, stop hem dan eerst.

1. Stop de API: druk op `Ctrl+C` in de terminal waar hij draait.
2. Daarna:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05b-tasks
```

Er is op dit moment nog geen app, dus voor dit checkpoint hoef je geen `npm install` te doen.

### 10. Implement (Copilot, 34 min)
Houd lazygit in beeld.

```text
/speckit-implement Write the tests before or together with the code. When you're done, run
"npm test" and show me the result. Don't start the server in this session.
Tell me which tasks you did not finish.
```

Hij vraagt of hij commando's mag uitvoeren, zoals `npm install`. Lees elk commando voordat je het goedkeurt.
Implement is een **loop**: de agent schrijft code, draait de tests, leest de fouten en lost ze op, tot
ze slagen. Kijk hoe hij dat doet.

**Controle:** kijk naar de diff terwijl hij werkt. Gaat hij een kant op waar je niet om vroeg, stop hem dan
(`Esc` in de CLI) en zeg wat je wél wilt.

**Staan er nog taken open?** Dat komt vaak voor. Twee taken kunnen over het starten van de server gaan, en dat had je hem verboden.
Open `tasks.md` en kijk wat er nog over is:
- Is het werk af, maar het vakje niet aangevinkt? Vraag: `Tick the tasks in tasks.md that are done.`
- Is het werk niet af? Vraag: `Continue with the unchecked tasks in tasks.md, except starting the server. Run "npm test" at the end.`

Het gaat niet om elk vakje: het gaat erom dat **de app werkt en de tests groen zijn**.

**Zijn de tests nog rood?** Vraag: `Run "npm test", and fix one cause at a time, until all tests pass. Don't change or delete a failing test.`

**Geen `tasks.md`?** Gebruik dan dit in plaats van het commando hierboven:

```text
Build a small todo app in plain JavaScript with ES modules, using Express.
A todo is {"id": number, "title": string, "done": boolean}.
GET /todos (optional ?status=open|done, other values give 400), POST /todos with {"title"}
(201, empty title gives 400), GET /todos/:id, PATCH /todos/:id with {"done"},
DELETE /todos/:id (204). Unknown id gives 404.
Store todos in data/todos.json. data/ is not in git, so create the folder and the file if
they're missing. Code in src/. src/server.js starts it with app.listen(3000), with no host argument.
Serve a web page from public/index.html with plain JavaScript that lists todos, adds one,
marks one done and deletes one.
Tests in tests/ with Vitest and supertest, not touching the real data file.
package.json needs "type": "module", "test": "vitest run" and "start": "node src/server.js".
Run "npm test" when you're done.
```

### 11. Controleer de opzet, en probeer het dan in de browser (terminal en browser, 7 min)

```powershell
Get-Content package.json
npm test
```

**Controle:** je ziet `"type": "module"` en `"test": "vitest run"`, de tests slagen, en het commando
**stopt vanzelf**. Blijft het wachten, druk dan op `q` en zeg tegen Copilot:
`Change the test script in package.json to "vitest run".`

Start nu de app en **laat hem draaien**:

```powershell
npm start
```

Open `http://localhost:3000` in je browser. Voeg een todo toe, vink hem af, voeg er nog een toe, verwijder er een. Ververs daarna
de pagina.

**Controle:** de todo's staan er na het verversen nog. Probeer het nu stuk te maken: een lege titel, een heel lange
titel. Doet hij wat je spec zegt? In een tweede terminalpaneel kun je de API ook rechtstreeks bevragen:

```powershell
Invoke-RestMethod http://localhost:3000/todos
```

Een bug gevonden? Meld hem zoals een tester dat doet:

```text
Bug: <what I did>. Expected: <what the spec says>. Actual: <what happened>.
First add a test that fails because of this bug, then fix it.
```

Stop de app met `Ctrl+C` als je klaar bent.

### 12. Lees de tests kritisch (Copilot, 7 min)

```text
For each requirement in the spec, show which test covers it. List the requirements without a
test, and the tests that would still pass if the code were wrong. Don't change any files yet.
```

**Controle:** open zelf één testbestand. Controleert elke test de response body, of alleen de status? De web-
pagina heeft vandaag geen geautomatiseerde test: wie controleert hem? (Jij net, met de hand.)

Lees ook `notes/analyze.md`: klopt daar nog iets van? Los het op of noteer het.

```text
Add tests for the gaps you listed. Run "npm test".
```

**Controle:** `npm test` slaagt en stopt vanzelf.

### 13. Stop er een bug in (editor en terminal, 15 min). Sla deze stap niet over
Commit eerst, zodat je terug kunt:

```powershell
git add -A
git commit -m "Add todo app with tests"
```

**Controle:** lazygit laat geen ongecommitte bestanden zien.

Maak nu **met de hand** iets stuk in `src/`. Laat bijvoorbeeld `?status=open` de afgevinkte
todo's teruggeven, of geef 200 terug waar het 404 moet zijn. Sla op, en dan:

```powershell
npm test
```

**Controle:** faalt er een test? Slaagt alles, dan heb je een gat in je tests gevonden. (Ving een test hem wel,
dan is er straks niets te committen: dat is prima.)

Draai je bug terug:

```powershell
git restore src
```

**Controle:** `npm test` slaagt weer. Heb je een gat gevonden, dicht het dan:

```text
My tests didn't notice when <the bug you planted>. Add a test that would catch it.
Don't change the code in src/.
```

**Controle:** draai de tests, en commit dan:

```powershell
git add -A
git commit -m "Close gap found by planting a bug"
```

## Klaar ziet eruit als
- `npm start`, en dan in de browser op `http://localhost:3000`: toevoegen, afvinken en verwijderen werken allemaal.
- `npm test` is groen en stopt vanzelf.
- Je hebt minstens één test zien falen door een bug die je er zelf in stopte.
- Alles is gecommit.

## Als je vastloopt (5b, app)
Doe dit in deze volgorde:

1. Stop de API: druk op `Ctrl+C` in de terminal waar hij draait. Doe je dat niet, dan kan de nieuwe niet starten:
   poort 3000 is al bezet, en de oude code blijft antwoorden.
2. Daarna:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05-app
npm install
```

Start de app opnieuw met `npm start` als je hem nodig hebt.

**Geen tijd meer?** `checkpoint/05b-tasks` of `checkpoint/05-app`: zie hierboven.

## Extra uitdaging: een loop in een script
`/speckit-implement` loopt al binnen de agent. Hier schrijf je de **buitenste** loop zelf: draai
de tests, en zolang ze falen, vraag je de agent één ding op te lossen. Hij gebruikt `--allow-all-tools`, dus
**de agent mag alles zonder het jou te vragen**. Lees voordat je iets draait.

### A. Schrijf eerst een falende test (Copilot)
Vervaldatums vallen **bewust buiten je spec** (die zegt "no due dates", en de constitution zegt dat je
alleen bouwt wat de spec vraagt). Deze opdracht gaat over de loop. In een echt project pas je eerst de
spec aan, of draai je `/speckit-specify` voor de wijziging, en pas daarna schrijf je tests.

Zorg dat alles gecommit is. Voeg dan een functie toe, alleen als tests:

```text
We're adding due dates. Write tests only, in tests/, and don't change anything in src/.
- POST /todos accepts an optional "dueDate" as YYYY-MM-DD. An invalid date gives 400.
- GET /todos?overdue=true returns only open todos with a dueDate before today.
- A todo that is done, has no due date, or is due today is not overdue.
Use dates far in the past and future, so the tests don't depend on today's date, apart from
the "due today" case.
```

Voer `npm test` uit.

**Controle:** de **meeste** nieuwe tests falen, want de functie bestaat nog niet. Een paar slagen al, zoals de
tests over todo's zonder datum. De oude tests slagen nog steeds. Commit de tests: `git add -A; git commit -m "Add due date tests"`.

### B. Vraag Copilot de loop te schrijven

```text
Write a PowerShell 7 script loop.ps1 in the repo root. Don't run it.
It must:
1. First save the current commit: $start = git rev-parse HEAD
2. Try at most 5 times. In each try, run "npm test". If it passes ($LASTEXITCODE is 0), stop the loop.
3. If it fails, run:
   copilot -p "The tests are failing. Fix ONE cause. Do not modify files in tests/ or package.json. Don't add or change test config. Don't commit." --allow-all-tools
4. After the loop, run "npm test" once more and print clearly whether it passed or failed.
5. Then show these, so I can see what happened since the start, even if something was committed:
   git log --oneline "$start..HEAD"
   git status --short
   git diff --stat $start
Keep it short, with a comment on each part. It must not commit, push or delete anything.
```

### C. Review hem voordat je hem draait
Vink elk vakje aan:

- [ ] **Stopt:** hij stopt als `npm test` slaagt, en hij kan niet eindeloos doorgaan (hooguit 5 pogingen).
- [ ] **Wat hij uitvoert:** alleen `npm test`, `copilot -p` en `git rev-parse` / `log` / `status` / `diff`.
- [ ] **De prompt:** die zegt de agent van `tests/`, `package.json` en de testconfiguratie af te blijven
      (een nieuwe `vitest.config.js` kan Vitest je tests laten overslaan), en zegt "Don't commit."
- [ ] **Startpunt:** hij bewaart `$start` *voor* de loop en vergelijkt met `$start`, niet met `HEAD`
      (de agent kan ook committen). `git status` en `git diff` hebben geen mapfilter.
- [ ] **Gecommit na de review:** je werk is gecommit, en `loop.ps1` ook. Dan valt elke wijziging van de agent op.

```powershell
git add loop.ps1
git commit -m "Add reviewed loop script"
```

### D. Draai hem en beoordeel het resultaat
In een gewoon PowerShell-paneel (niet binnen `copilot`), met de API gestopt:

```powershell
.\loop.ps1
```

Weigert PowerShell het script te draaien, plak de foutmelding dan in Copilot en vraag wat die betekent
voordat je instellingen verandert (controleren bij de proefrun). `Ctrl+C` stopt de loop.

**Controle:** eindigde hij met slagende tests? Lees wat `git status` en `git diff` opsommen. Elk gewijzigd of nieuw
bestand **buiten `src/`** is verdacht: een nieuwe `vitest.config.*`, of een wijziging in `tests/`, `package.json` of
`loop.ps1`. Beïnvloedt zo'n bestand de tests, dan telt het "succes" niet. Liet `git log` commits zien?
Dan heeft de agent gecommit terwijl je hem dat had verboden: lees die commits ook.

**Rood geëindigd?** Vijf pogingen waren niet genoeg. Draai `.\loop.ps1` nog een keer. Nog steeds rood? Lees de laatste testuitvoer
zelf en bepaal wat de volgende prompt moet zeggen.

Als je klaar bent: `git add -A; git commit -m "Add due dates and overdue filter"`.

## Testersbril
`implement` is een loop, en een loop is maar zo goed als zijn stopconditie. Groene tests die geschreven zijn door dezelfde
agent die de code schreef, bewijzen op zichzelf heel weinig. Een test die je hebt zien falen, is een test die je
meer kunt vertrouwen. "Blijf van de tests af" en "Don't commit" zijn *verzoeken*; vergelijken met de commit waarmee je begon,
is je *controle*.
