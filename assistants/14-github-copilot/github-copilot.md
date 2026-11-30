# 14. [github copilot](https://docs.github.com/en/copilot/)

## 1. prompt interfaces

C-A-E-W = Cli-App-Extension-Web
* c:cli
* a:[desktop app](https://apps.microsoft.com/detail/xpdck2l0r6v76j?hl=en-US&gl=DK)
* e:vscode (copilot is built in)
* w:[browser extension `GitHub Copilot`](https://chromewebstore.google.com/detail/github-copilot/hblomdgalaelcilcdepgohfcogjiijhe)

---
## 2. file structure 

### configuration
* e:vscode
  * Global level: `~\.vscode\setting.json`
  * Project level: `.\.mcp.json`
  * User level: `.\.vscode\setting.json`

---
## 3. c:cli - copilot

---
## 4. a:desktop app

### 4a. Plugin Microsoft Foundry
#### [Microsoft Foundry Canvas](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/foundry-canvas#install-microsoft-foundry-canvas)

With Foundry Canvas you can quickstart agents with a scenario, build and deploy them.  

To open it you can  
```prompt
/open-foundry-canvas
```
![open-foundry-canvas](img/a-open-foundry-canvas.png)

or you can
* open **Customize** - select **Plugin** - and search for `microsoft-foundry` - Install the plugin from the **awesome-copilot** marketplace  
![open-foundry-canvas-via-plugins](img/a-open-foundry-canvas-via-plugins.png)


---
## 5. e:vscode

---
## 6. w:browser

Via [browser extension `GitHub Copilot`](https://chromewebstore.google.com/detail/github-copilot/hblomdgalaelcilcdepgohfcogjiijhe) your prompt can interact with your current page, e.g.
```bash
# read page header
which page is open in my browser?

# goto url
Open github.com in my browser
```

HowTo [set it up](chrome-extension://hblomdgalaelcilcdepgohfcogjiijhe/gettingStarted.html)

---
## 7. connectors / tools

### 7a. add mcp server

Via VSCode:
* Open Chat: Open Customizations from the Command Palette, then choose MCP Servers.

Via CLI:
```bash
# add mcp
copilot mcp add --transport http my-server https://your-server.example/mcp
# list mcps
copilot mcp list
```

This will add to your `.vscode\setting.json` or you can move it to project level `.mcp.json`

```json
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://your-server.example/mcp",
      "tools": ["*"]
    }
  }
}
```

---

