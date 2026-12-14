# Blok 2: Waar staat AI? Vijf niveaus van werken met AI

09:30–10:15 · demo en uitleg. Je bouwt niets: deze pagina is je hand-out.

## Doel
Je kunt elke AI-tool plaatsen op een kaart van vijf niveaus, je kunt zeggen wie per niveau de regie heeft,
en je herkent een **skill** als je er een ziet.

Hetzelfde idee, een kleine todo-app, loopt door alle vijf de demo's. Wat verandert is het niveau, niet de taak.

## De vijf niveaus

| Niveau | Wat het is | Demo in de zaal | Wie heeft de regie |
|---|---|---|---|
| **1. Autocomplete** | De editor raadt de volgende regel of regels | De grijze "spooktekst" van Copilot in VS Code | Jij, regel voor regel |
| **2. Assistent (kleine prompts)** | Een chat beantwoordt één vraag tegelijk | "Schrijf een test voor deze functie" in Copilot Chat | Jij, per vraag |
| **3. Grote assistent (projecten)** | Een agent leest en wijzigt een hele repo. Hij leert het project kennen via `AGENTS.md` en **skills** | Copilot agent mode op een repo, en een kijkje in een skill | Jij, per taak. Jij reviewt de diff |
| **4. Agent-team** | Meerdere agents met vaste rollen geven werk aan elkaar door | Een router-, een builder- en een checker-agent naast elkaar in terminalpanelen | Jij, per opdracht. De checker reviewt eerst |
| **5. Fabriek** | Agents die doorwerken zonder jou: volgens een schema, in de cloud, vanuit een issue | Een GitHub-issue toegewezen aan de **Copilot cloud agent**, terwijl de laptop dicht is | Jij, aan het eind. Jij reviewt de pull request |

**Testersbril:** hoe hoger het niveau, hoe later je het werk ziet, en hoe meer jouw review de
kwaliteitspoort *is*.

## Wat is een skill?
Een skill is een **map met één pagina instructies**, die de agent laadt als hij relevant is:

```text
.github/skills/<name>/SKILL.md
```

- De pagina begint met een kop (frontmatter) met een `name` en een `description`.
  Schrijf de description als de **woorden die je zou typen**, zoals "test cases for this story",
  want de agent bepaalt daarmee wanneer de skill van toepassing is.
- De rest is gewone tekst: wat hij moet doen, in welke volgorde, en hoe het resultaat eruitziet.
- Je roept een skill aan met een slash en zijn naam, bijvoorbeeld `/grill-me`.
  ([Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills),
  [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills))

Een skill is een **herbruikbare testprocedure**: één keer schrijven, en elke keer op dezelfde manier uitvoeren.

### Bekijk er een
In deze repo staat een skill die je kunt gebruiken voordat je iets nieuws bouwt: `.github/skills/grill-me/SKILL.md`.
Daarmee interviewt de agent je over je idee, één vraag tegelijk.
Open hem in je editor. Hoe lang is hij? Had jij hem kunnen schrijven? Vraag dan aan Copilot:

```text
Read .github/skills/grill-me/SKILL.md and explain in five lines what it makes you do. Don't change any files.
```

**Controle:** klopt de uitleg met wat je in het bestand las? Heeft hij iets verzonnen?

### AGENTS.md of SKILL.md?

| | `AGENTS.md` | `SKILL.md` |
|---|---|---|
| Geladen | Altijd, helemaal | Eerst alleen de description; de hele tekst als hij relevant is |
| Bereik | Eén repo of map | Eén taak of vaardigheid |
| Vorm | Vrije Markdown | Frontmatter (name, description) plus Markdown |
| Extra's | Geen | Kan `scripts/`, `references/`, `assets/` bevatten |
| Hergebruik | Specifiek voor dat project | Herbruikbaar over projecten en tools heen |
| Beantwoordt | "Wat moet ik weten om hier te werken?" | "Hoe doe ik X goed?" |

### Opdracht: drie kleine skill-opdrachten (10 min)
1. **Sorteer (1 min).** Hoort elke regel in `AGENTS.md` of in een skill?
   "We testen met Vitest" · "Hoe schrijf je een goed bugrapport" · "Tests staan in `tests/`" · "Hoe review je een pull request"
2. **Schrijf er een (5 min).** Vraag Copilot:
   ```text
   Create .github/skills/bug-report/SKILL.md. It turns a rough note into a bug report
   with: title, steps to reproduce, expected result, actual result. Keep it under 20 lines.
   ```
   **Controle:** open het bestand. Heeft het een `name` en een `description`? Is de description geschreven als woorden die je zou typen?
3. **Test hem (4 min).** Open een **nieuwe** chat en typ: `I clicked save and nothing happened`.
   Gebruikte hij je skill? Moest je meer uitleggen, dan is de skill niet af:
   verbeter de `description`, niet je prompt.

<details>
<summary>Antwoorden bij opdracht 1</summary>

- `AGENTS.md`: "We testen met Vitest" en "Tests staan in `tests/`". Dat zijn feiten over *dit* project.
- Skill: "Hoe schrijf je een goed bugrapport" en "Hoe review je een pull request". Dat is *hoe je X goed doet*, in elk project.
</details>

## De klepvraag
"Wat gebeurt er met mijn agent als ik mijn laptop dichtklap?" Op niveau 5 is het antwoord: hij werkt door,
als hij niet op je laptop draait. Zie het eind van [`04-tooling.md`](04-tooling.md).

## Wat een team oplevert en kost (niveau 4)
- **Wat je wint:** onafhankelijke review, vaste rollen, een schone context, parallel werken.
- **Wat het kost:** overhead, tokens, en overdrachten die misgaan.
- Een voorbeeld uit de praktijk: de reviewer-agent kon zijn oordeel niet doorgeven, omdat hij te weinig tools had gekregen.
  Rollen moet je *inrichten*, niet alleen beschrijven.

## Testersbril
**Een skill is een herbruikbare testprocedure, en de pull request van een cloud agent is een systeem dat je test.**
Bij de afsluiting review je er een: klopt hij met het issue, en zijn er tests?
