# Block 6: MCP. Let AI use your app

15:05–16:05 · 5 min concept, 55 min hands-on

## Goal
Use an existing MCP server, then build your own, so Copilot can answer "what are my open todos?"

MCP (Model Context Protocol) is a standard plug between AI tools and other software. A
**server** offers **tools**; a **client**, such as Copilot, calls them.

## Steps

### 1. Connect an existing MCP server (Copilot, 8 min)
Copilot finds MCP servers in a file called `.mcp.json` in the repo root. You create it, with the
Playwright server in it, which lets Copilot drive a browser.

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
Then:

```text
/mcp list
```

**Check:** `playwright` is listed. (Copilot Chat reads the same file: check at dry run.)

```text
Use the Playwright tools to open https://example.com and describe what you see on the page.
```

**Check:** a browser (Edge) is used, and the description matches the page when you open it
yourself. The first start can take a moment, because the server is downloaded.

### 2. Start your API (second pane, 2 min)

```powershell
npm run api
```

**Leave it running.** Your MCP server will call it.

**Check:** in another pane, `Invoke-RestMethod http://127.0.0.1:3000/todos` answers.

No working API? Take the finished one from block 4, then run `npm run api` again:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/04-api
npm install
```

The `.mcp.json` you made stays behind on your old branch, so do step 1 again after switching.

### 3. Give Copilot the brief (Copilot, 20 min)

```text
Goal: build an MCP server, so that an AI assistant can use my todo API.

Context:
- The API runs separately. Read its base URL from the environment variable TODO_API_URL,
  default http://127.0.0.1:3000.
- A todo is {"id": number, "title": string, "done": boolean}.
- GET /todos?status=open|done lists todos filtered by status; without status it lists all.
- POST /todos with {"title": "..."} creates a todo (201).
- PATCH /todos/{id} with {"done": true} completes a todo. Unknown id gives 404.
- Plain JavaScript with ES modules on Node. No TypeScript, no build step.
- Use the official MCP TypeScript SDK, version 2: the package @modelcontextprotocol/server,
  with the stdio transport. Check its README before writing code, and don't mix in the old v1
  package @modelcontextprotocol/sdk.

Done looks like:
- mcp/index.js starts with "node mcp/index.js".
- It has one tool, list_todos, with an optional filter: "open", "done" or leave it out for all.
- If the API is not running, the tool returns a clear error that says the API can't be reached,
  which URL it tried, and to start it with "npm run api". The server does not crash.

Avoid:
- Changing anything in src/ or tests/.
- Writing anything to stdout except MCP messages. Log to stderr.

Check your work: install what you need with npm, check the file with "node --check
mcp/index.js", call list_todos once with
@modelcontextprotocol/inspector@2.18.0 in CLI mode, and run "npm test".
```

The SDK version in this brief is re-checked at the dry run.

**Check:** read `mcp/index.js` in the diff. Can you point to the tool name, its input, and the
line that calls your API? Does `package.json` still say `"test": "vitest run"`?

### 4. Test it without AI (terminal, 7 min)
A tester checks the interface directly first. If `npx` asks "Ok to proceed?", answer `y`.

```powershell
npx @modelcontextprotocol/inspector@2.18.0 --cli node mcp/index.js --method tools/list
npx @modelcontextprotocol/inspector@2.18.0 --cli node mcp/index.js --method tools/call --tool-name list_todos
```

**Check:** the first shows `list_todos`; the second shows the same todos as your API.
(Prefer clicking? `npx @modelcontextprotocol/inspector@2.18.0 node mcp/index.js` opens it in the browser.)

Now stop the API (`Ctrl+C`) and run the second command again.

**Check:** you get your clear error message, not a stack trace. Start the API again.

### 5. Connect it to Copilot (Copilot, 5 min)

```text
Add a server named "todo" to .mcp.json: type "stdio", command "node", args ["mcp/index.js"].
Add it to the existing file and leave the playwright entry exactly as it is.
```

The path `mcp/index.js` is relative, so start `copilot` in the repo folder (check at dry run).

**Check:** read the diff: one entry added, nothing else changed. Restart `copilot` and run
`/mcp list`. Both `playwright` and `todo` are there.

### 6. Ask your own app a question (Copilot, 5 min)

```text
What are my open todos?
```

**Check:** Copilot uses your `list_todos` tool (you'll see the tool call), and the answer matches:
`Invoke-RestMethod "http://127.0.0.1:3000/todos?status=open"`

Does it read the code or call the API by itself instead? Say: `Use the todo MCP tool.`

### 7. Commit (terminal, 2 min)

```powershell
git add -A
git commit -m "Add todo MCP server"
```

**Check:** lazygit shows no uncommitted files.

## Done looks like
Copilot lists your open todos through your own MCP server, and you've seen the error you get
when the API is down.

## If you're stuck
Save your work and jump to the finished state of this block:

```powershell
Remove-Item data\todos.json -ErrorAction SilentlyContinue
git add -A
git commit -m "My work so far"
git switch checkpoint/06-mcp
npm install
```

## Stretch goal
Add two more tools:

```text
Add two tools to mcp/index.js, in the same style as list_todos:
add_todo(title), which uses POST /todos, and complete_todo(id), which uses PATCH /todos/{id}.
Give a clear error for an empty title, an unknown id, and an API that is down.
Don't change src/ or tests/.
```

**Check:** restart `copilot`, then ask: `Add a todo 'prepare demo', then mark it as done.`
Verify with `Invoke-RestMethod http://127.0.0.1:3000/todos`. Try `complete todo 9999`. Commit.

## Tester lens
An MCP server is an interface, so test it like one. What happens when the API is down? With an
unknown id? With an empty title? And check what the AI *says* it did against what the API shows.
