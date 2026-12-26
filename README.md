# awesome-ai-assistants
Cheat sheets abouts AI assistants - GenAI

Grouped into **Types**  
* [1. developer-assistants](#1-developer-assistants)
* non-dev-assistants
  * [2. vibe-coders](#2-non-dev-vibe-coder-assistants)
  * [3. creational-ai](#3-non-dev-creational-ai-assistants)
  * [4. productivity-ai](#4-non-dev-productivity-ai-assistants)

Grouped into **Companies**
|oss|.com|known for|comments|
|---|---|---|---|
||c01. openai|chatgpt / codex|
||[c02.](./companies/c02-anthropic/) anthropic|claude|
||[c03.](./companies/c03-microsoft/) microsoft|copilot|
||[c04.](./companies/c04-google/) google|gemini|
||[c05.](./companies/c05-aws/) aws|kiro|
||c06. [alibaba](http://github.com/QwenLM)|qwen code|
||[c07.](./companies/c07-vercel/) vercel|v0 / next.js||
||c08. x (twitter)|grok (cursor)|
||c09. meta|muse|
|y|c10. [anomalyco](https://github.com/anomalyco)|opencode
|y|c11. [openclaw](https://github.com/openclaw)|
||c12. [cognition](https://cognition.com/)|devin / [windsurf](https://windsurf.me/)|
||c13. [aider](https://github.com/Aider-AI)|
||c14. [moonshot ai](https://github.com/moonshotai)|kimi code|
||c15. [osaurus](https://github.com/osaurus-ai)||local llm|
|y|c16. [nous research](https://github.com/nousresearch)|hermes agent|
||c17. loveable|
||c18. [stackblitz](https://github.com/stackblitz)|bolt.new|
||c19. base44|
||c20. replit|
||c21. brave|

### abbreviations in columns
* **prompt i/f** (interface): C-A-E-W-P = Cli-App-Extension-Web-Plugin
  * extension: e.g. VSCode extention
  * plugin: e.g. plugin to other tools (e.g. claude)
* **agent**: local-cloud

### 1. **developer**-assistants

Build apps with code
Agentic (automate)  

|.com|tool|i/f|cli|agent|
|---|---|---|---|---|
|c01. openai|codex|c|||
|c02. anthropic|claude code|c-a-e-[w](https://claude.ai/code)|claude||
|c03. microsoft|[**github** copilot](/assistants/c03-1-github-copilot/github-copilot.md) (X IQ)|[c](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview)-[a](https://docs.github.com/en/copilot/how-tos/github-copilot-app)-e-w|copilot|l-[c](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent)|
|c04. google|antigravity|[c-a](https://antigravity.google/download/)-[e](https://marketplace.visualstudio.com/items?itemName=Google.google-antigravity)|agy|c:jules|
|c05. aws|[kiro](https://kiro.dev/ide/) ide|c-[a](https://kiro.dev/ide/)-[e](https://marketplace.visualstudio.com/items?itemName=kiro.kiro-for-vscode)-[w](https://app.kiro.dev/home)|||
|c07. vercel|vercel plugin|[p](https://github.com/vercel/vercel-plugin)|
|c08. x|[grok build](https://grok.com/news/cursor-is-now-grok-build) ([cursor](https://cursor.com/))|e|||
|c10. anomalyco|[open code](/assistants/c08-1-opencode/opencode.md)|[c](https://opencode.ai/docs/cli)-[w](https://opencode.ai/docs/cli/web/)|opencode||
|c12. cognition|windsurf|e||c:devin|

### 2. non-dev **vibe-coder**-assistants

Build apps without coding

|.com|tool|i/f|
|---|---|---|
|c01. openai|21. chatgpt|a|
|c04. google|27. ai studio|[w](https://aistudio.google.com/)|
|c07. vercel|24. v0||
|c17. loveable|22. loveable||
|c18. stackblitz|23. bolt.new||
|c19. base44|25. base44||
|c20. replit|26. replit||

### 3. non-dev **creational**-ai-assistants

Build e.g. images  
Agentic (automate)  

|.com|tool|i/f|
|---|---|---|
|c01. openai|21. chatgpt|a-[w](https://chatgpt.com/)|
|c02. anthropic|12. claude|a-[w](https://claude.ai/new)|
|c03. microsoft|32. microsoft [copilot **chat**](https://www.microsoft.com/en-us/copilot) (Web IQ)|[a](https://www.microsoft.com/en-us/copilot/download-copilot-app)|
|c03. microsoft|33. microsoft copilot **studio** (X IQ)|[a](https://www.microsoft.com/en-us/copilot/products/copilot-studio)| // build agents
|c04. google|15. gemini|a-[w](https://gemini.google.com/app)|
|c05. aws|35. [kiro](https://kiro.dev/) crew|a-[w](https://app.kiro.dev/home)|
|c07. vercel|v0.app|[w](https://v0.app/)|
|c08. x|34. grok||
|c09. meta|muse|[a](https://ai.meta.com/muse/download/)-[w](https://muse.ai/)|
|c13. aider|38. aider|c|
|c21. brave|36. ask brave|[w](https://search.brave.com/ask)|| // Brave
|c21. brave|37. leo ai (brave)|[w](brave://leo-ai/)|| // Brave
||31. sora||
||39. cline|c|

### 4. non-dev **productivity**-ai-assistants

Use ai from inside e.g. windows, power bi, excel

|.com|tool|i/f|
|---|---|---|
|c01. openai|21. chatgpt||
|c03. microsoft|41. microsoft [**m365** copilot](https://www.microsoft.com/en-us/copilot) (Work IQ)|[a](https://www.microsoft.com/en-us/copilot/download-copilot-app)|
|c03. microsoft|42. ms power apps||
||43. softr||
||44. mindstudio||
||45. botptress||
||46. voiceflow||

---

# Assitant landscapes by company
* [microsoft](/microsoft/Microsoft-Enterprise-AI-Architecture.md#complete-enterprise-architecture)
* [google](/google/microsoft_vs_google_ai_architecture.md#equivalent-google-architecture)
* [aws](/aws/microsoft_vs_aws_ai_architecture.md#assistant--2026-12-05t1920597096150000)
* [aws](/aws/aws-ai-tools.md#4-comparing-microsoft-google-and-aws)

---
