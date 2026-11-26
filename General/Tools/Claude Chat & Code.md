#tools #claude #ai
## CHAT
### Info
- project = folder of chats to keep context
- artifact = generated output (ex: code, docs) with interface on chat's side (can build my own)
- skill = .md file with instructions = reuseable and improved prompt/function
- [[mcp server]]: connect to google drive, calendar, … to ask info
- prompt "anatomy" =
	1. task, 
	2. files, 
	3. reference (an ex I like and why),
	4. success brief (def output, expected reaction, things to always and never do),
	5. conversation (before start use AskUserQuestion tool for clarification),
	6. plan & alignment (ask 3 main rules from context & 5 steps plan -> exec after align)

## CODE

[[Claude Code workflow]]
[[Token efficiency]]
### Info
- after installation -> in `~/.claude/settings.json` 'env: { … }' to connect to OpenRouter ([documentation](https://openrouter.ai/docs/guides/coding-agents/claude-code-integration#step-2-connect-claude-to-openrouter))
- shift + tab to change mode:
	- standard (need approve)
	- accept edits (accept changes; need approve for commands like bash, …)
	- ==plan==
	- (exists bypass)
- /… -> show commands, ex:
	- /model -> to choose model
	- ==/context== -> how much token of context window are used
	- ==/compact== -> compact current context
	- /clear -> clean tokens and start new chat
	- ==/init -> CLAUDE.md== describes the project and it's read at chat start
	- /loop -> rerun prompt on repeat while session open. Use: watch deploy, CI, PR, long build
	- ==/goal `<cond>`== -> you set finish condition: Claude keep working until condition met, new goal replaces old
	- ==/mcp== -> list of added [[MCP Server|mcps]] (ex: Google, GH, Playwright, Notion, DBHub, …), disconnect useless ones since load in the context = worthless tokens -> related cli are better
	- /plugin -> marketplaces tab to add one -> search skill/plugin
	- ==/skills== -> list of available skills (.md file). ==[[Main AI skills]]==
	- /tasks -> show background tasks (blocking processes put there automatically when Claude start them, ex: server) -> "K" to kill
	- /agents -> create agent (.md file, can delegate specific task) + list of available agents
- shortcuts:
	- ctrl + O -> expands (ex: operations, steps, tools used, planning mode, …)
	- alt + enter -> new line
	- ctrl + B -> put in background session
	- ctrl + T -> show different tasks -> "K" to kill
	- ! -> shell mode to write cmds as in terminal but Claude sees output
	- ==`claude -w wt-name`== -> create a [[Git & Github|wt]] in `.claude/worktrees/wt-name/` at new branch `worktree-<wt-name>` (changes here ignored in starting folder) and start Claude inside it
	  **Rmk**: `"worktree": {"sparsePaths": [...], "symlinkDirectories": [...]}` in `.claude/settings.json` to lighten memory usage
- store preferences of the project in `~/.claude/projects/{project-hash}/…`