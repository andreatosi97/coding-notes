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
### Info
- after installation -> in ~/.claude/settings.json 'env: { … }' to connect to OpenRouter ([docum](https://openrouter.ai/docs/guides/coding-agents/claude-code-integration#step-2-connect-claude-to-openrouter))
- shift + tab to change mode:
	- standard (need approve)
	- accept edits (accept changes; need approve for commands like bash, …)
	- plan
	- (exists bypass)
- /… -> show commands, ex:
	- /model -> to choose model
	- /context -> how much token of context window are used
	- /compact -> compact current context
	- /clear -> clean tokens and start new chat
	- /init -> CLAUDE.md describes the project and it's read at chat start
	- /mcp -> list of added [[MCP Server|mcps]] (ex: Google, Notion, GitHub, DBHub, …), disconnect useless ones since load in the context = worthless tokens -> related cli are better
	- /plugin -> marketplaces tab to add one -> search skill/plugin (ex: frontend-design, context7, playwright, superpowers, caveman, …)
	- /skills -> list of available skills (.md file)
	- /tasks -> show background tasks (blocking processes put there automatically when Claude start them, ex: server) -> "K" to kill
	- /agents -> create agent (.md file, can delegate specific task) + list of available agents
- shortcuts:
	- ctrl + O -> expands (ex: operations, steps, tools used, planning mode, …)
	- alt + enter -> new line
	- ctrl + B -> put in background session
	- ctrl + T -> show different tasks -> "K" to kill
- store preferences of the project in '~/.claude/projects/{project-hash}/…'

### Token efficiency
- disconnect useless mcps since load defs in the context -> related cli cmds are better
- plan mode before real task + in CLAUDE.md "no changes until 95% sure otherwise ask"
- lean CLAUDE.md like an index + stable decisions not conversation + context helping rules (offload decision-making from prompt to CLAUDE.md config)
	==## Applied learning.
	When something fails repeatedly, when the user has to reexplain or when a workaround is found for a platform/tool limitation, add a one-line bullet here. Keep each bullet under 15 words. No explanations. Only add things that will save time in future sessions.==
- batch prompt + break in steps/components + if smt wrong edit prev msg not new correcting
- be specific with references: @filename, "bug in methodName in fileName.ext", …
- watch it work until it is in the right path (especially for longer task)
- every msg it reads all prev -> /context, /cost, /compact (at 60%), /clear (at 3-4 compact)
- statusline (choco install jq + custom .sh > /statusline cmd) + look at dashboard
- breaks cost: cache has 5 min timeout
- be intentional about cmds: output enters context
- agent workflows 7-10x tokens than a standard single-agent session: each runs its context as a separate Claude instance (agent teams very expensive)

### Review
- Claude Code Review Service: Claude Code organization settings and Claude GitHub App (Team/Enterprise plan + per review billing ~15$)
- Claude Code GitHub action: (billed API usage on keys from: OpenRouter, Anthropic Console account, Claude subscripton as extra, …) /install-github-app for auto config, manual config:
	- [https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md) -> install the Claude Action on your GitHub
	- Add OpenRouter key in repository secrets
	- .github/workflows/claude-review.yml (ex: [claude-actions-idea](https://github.com/johnlindquist/claude-code-action-ideas/blob/main/.github/workflows/claude-code-review.yml)) with
		==uses: anthropics/claude-code-action@v1
		env:
			ANTHROPIC_BASE_URL: [https://openrouter.ai/api](https://openrouter.ai/api)
			ANTHROPIC_MODEL: nvidia/nemotron-3-super-120b-a12b:free
			GH_TOKEN: ${{ github.token }}
		with:
			anthropic_api_key: ${{ secrets.OPENROUTER_API_KEY  }}==
		-> pb w/ permissions and efficient prompt
- Claude Code CLI skills: needs 'gh auth login', built-in /review or plugin /code-review (better but slower)
	- Ex: /review pr #2 using gh but do not use gh pr comment. Use gh api to post a single POST /repos/:owner/:repo/pulls/:number/reviews with an array of comments containing path, line, and body
	- Ex: /code-review --comment pr #1 (if github mcp installed for inline comments)
	- Other skills: [https://mcpmarket.com/tools/skills/github-pr-reviewer-6](https://mcpmarket.com/tools/skills/github-pr-reviewer-6), [https://github.com/awesome-skills/code-review-skill](https://github.com/awesome-skills/code-review-skill), [https://github.com/EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)