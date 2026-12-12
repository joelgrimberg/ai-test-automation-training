# Block 6: MCP. Let AI use your app

14:55–16:20 · 15 min concept, 70 min hands-on

## Goal
Know what MCP is and when to choose it over an API. Connect an existing MCP server (Playwright) to **your own app**,
then build your own MCP server, so Copilot can answer "what are my open todos?" and "mark 'buy milk' as done".

MCP (Model Context Protocol) is a standard plug between AI tools and other software. A
**server** offers **tools**; a **client**, such as Copilot, calls them.

All day, "Copilot" means Copilot Chat in Agent mode or the Copilot CLI: either is fine.

## MCP or API?

| | **API** | **MCP** |
|---|---|---|
| Who calls it | Code you wrote: your web page, your tests | An AI agent, during a conversation |
| How it knows what to call | You read the docs and write the call | The server *describes* its tools in plain language, and the model decides |
| Behaviour | Deterministic: the same call gives the same result | The model chooses which tool, when, with which arguments |
| Use it when | A program needs data or actions, reliably | You want an agent to use a system for you |
| Today | Your web page and your tests call the todo API | Copilot calls your MCP server, which calls the same API |

An MCP server usually sits **on top of** an API. It doesn't replace it, and your tests stay against the API.
Don't build an MCP server when a script would do. Don't build an API "for the AI" when an MCP server over
your existing API is enough.

## Steps

### Part 6a: connect an existing MCP server (20 min)

### 1. Start your app (terminal, 2 min)
Use the app from block 5. In the repo folder:

```powershell
npm start
```

**Leave it running** in this pane. Everything below uses it.

**Check:** `http://localhost:3000` shows your todo page. (Does `localhost` reach your server? Check at dry run.)

No working app? Take the finished one from block 5. **Stop the API first** (`Ctrl+C`), then:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/05-app
npm install
npm start
```

### 2. Create `.mcp.json` with the Playwright server (Copilot, 8 min)
Copilot finds MCP servers in a file called `.mcp.json` in the repo root. You create it by prompting.
Playwright MCP lets Copilot drive a browser.

```text
Create a file .mcp.json in the root of this repo, in the "mcpServers" format, with one server
named "playwright": type "stdio", command "npx",
args ["-y", "@playwright/mcp@0.0.86", "--browser", "msedge"].
Don't create or change any other files.
```

**Check:** the file looks like this (spacing may differ):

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

Restart `copilot` (`/exit`, then `copilot`). If it asks whether you trust this folder, say yes.
Then check that the server is known:

```text
/mcp list
```

**Check:** `playwright` is listed. In VS Code, start a new chat and look for `playwright` in the tools list of the
chat, or run **MCP: List Servers** from the Command Palette (check at dry run: both that VS Code reads
`.mcp.json`, and the exact names).

### 3. Let the agent test your app (Copilot, 10 min)

```text
Use the Playwright tools to open http://localhost:3000, add the todo "prepare demo", and check that it
appears in the list. Don't change any files.
```

**Check:** a browser (Edge) opens, and you see the agent type into **your** page. Then look yourself: refresh the
page in your own browser. Is "prepare demo" there? Ask the API too:

```powershell
Invoke-RestMethod http://localhost:3000/todos
```

The first start can take a moment, because the server is downloaded. A `.playwright-mcp/` folder may appear in your
repo: that's the server's own output.

An agent that tests *your* app through the browser is exactly the kind of tool you'll meet in test automation.
Don't believe its report: you just checked it against the API.

---

### Part 6b: build your own MCP server (45 min)

### 4. Give Copilot the brief (Copilot, 25 min)
The app from step 1 must still be running: your MCP server calls it.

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

The SDK version in this brief is re-checked at the dry run.

**Check:** read `mcp/index.js` in the diff. Can you point to each tool name, its input, and the
line that calls your API? Does `package.json` still say `"test": "vitest run"`? Did `src/` stay untouched?

### 5. Test it without AI (terminal, 10 min)
A tester checks the interface directly first. In a **second** terminal pane (the app keeps running in the first).
If `npx` asks "Ok to proceed?", answer `y`.

```powershell
npx @modelcontextprotocol/inspector@2.18.0 --cli node mcp/index.js --method tools/list
npx @modelcontextprotocol/inspector@2.18.0 --cli node mcp/index.js --method tools/call --tool-name list_todos
```

**Check:** the first lists your three tools; the second shows the same todos as your API.
(Prefer clicking? `npx @modelcontextprotocol/inspector@2.18.0 node mcp/index.js` opens it in the browser.)

Try a tool with a wrong input, such as an unknown id (check at dry run: the `--tool-arg` syntax):

```powershell
npx @modelcontextprotocol/inspector@2.18.0 --cli node mcp/index.js --method tools/call --tool-name complete_todo --tool-arg id=9999
```

**Check:** you get a clear message about an unknown id.

Now stop the app in the first pane (`Ctrl+C`) and run the `list_todos` call again.

**Check:** the **tool result** is your clear message: it says the API can't be reached, and how to start it.
At most one log line may show above it, never a stack trace. The Inspector may also print a `tool_is_error` line
and end with exit code 5: that's the Inspector reporting that the tool returned an error, which is correct.
Start the app again (`npm start`) in the first pane.

### 6. Connect it to Copilot (Copilot, 5 min)
You add your server to the **same** `.mcp.json`.

```text
Add a server named "todo" to .mcp.json: type "stdio", command "node", args ["mcp/index.js"].
Add it to the existing file and leave the playwright entry exactly as it is.
```

The path `mcp/index.js` is relative, so start `copilot` in the repo folder (check at dry run).

**Check:** read the diff: one entry added, nothing else changed. Restart `copilot` and run `/mcp list`
(in VS Code, look at the tools list again). Both `playwright` and `todo` are there.

### 7. Ask your own app (Copilot, 5 min)

```text
What are my open todos? Add a todo "water the plants", and then mark it as done.
```

**Check:** Copilot uses your tools (you'll see the tool calls), and the answer matches the API:
`Invoke-RestMethod "http://localhost:3000/todos?status=open"`. Then **refresh the browser**: is "water the plants" there, and is it done?

Does it read the code or call the API by itself instead? Say: `Use the todo MCP tool.`

### 8. Commit (terminal, 5 min)

```powershell
git add -A
git commit -m "Add todo MCP server"
```

**Check:** lazygit shows no uncommitted files.

## Done looks like
- Copilot drove your page through Playwright MCP, and you checked its report.
- Copilot lists, adds and completes todos through your own MCP server, and the browser shows the change.
- You've seen the clear message you get when the API is down.

## If you're stuck
Do these in order:

1. Stop the API: press `Ctrl+C` in the terminal where it runs. If you don't, the new one can't start:
   port 3000 is already taken, and the old code keeps answering.
2. Then:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/06-mcp
npm install
npm start
```

## Stretch goal
Use the other client. If you did the exercises in Copilot Chat, open the Copilot CLI in the same folder (or the other
way round) and ask the same question. Both read `.mcp.json`, so it should work without any extra setup
(check at dry run). Then try an unknown id: `Mark todo 9999 as done.`

## Tester lens
An MCP server is an interface, so test it like one. What happens when the API is down? With an
unknown id? With an empty title? And check what the AI *says* it did against what the API shows.
