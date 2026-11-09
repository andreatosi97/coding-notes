#tools #copilot #ai
## Info

- Can choose VSC chat/agent type (where it runs): local, Copilot cli, cloud, Claude
- Model selection -> manage models -> add models -> connect to OpenRouter w/ api key
- .github/:
	- hooks/: event listeners scripts which run on specific VS Code/Copilot/lifecycle events (file open, save, etc.)
	- prompts/: reusable slash-command prompts (user invokes manually via # or /) invoked on demand (manual one-shot templates)
	- instructions/: persistent system-level context/knowledge (always injected into context, have "applyTo:" field to specify file patterns/extensions)
	- workflows/: multi-step automated fixed deterministic sequences (chain actions, tools, prompts), run or scheduled by user
	- agents/: autonomous agents with tools, goals, loop logic, … invoked by user: decide own steps -> loop/retry/branch based on output (can call APIs, run code, self-iterate)
	- skills/: discrete capabilities agents/user can call (like functions/tools for agents)
- /… -> cmds: predefined actions, shortcuts for common actions that save you from writing long prompts. Ex:
	- /explain -> breaks down how a selected block of code works
	- /fix -> suggests a solution for a bug or error in your code
	- /tests -> generates unit tests for the selected code
	- /doc -> generates documentation comments for a function or class
	- /model -> to choose model
	- /compact -> compact current context
	- /clear -> clean tokens and start new chat
	- /init -> generate or update chat customization files for AI coding agents: AGENTS.md describes the project (alternative: .github/copilot-instructions.md)
	- /plugins -> search skill/plugin
	- /skills -> list of skill
	- /agents -> create agent (perform special task/can delegate task)
- #... -> context variables (e.g. `#file`, `#selection`, `#codebase`): attach specific context to prompt
- @... -> chat participants: scope providers -> it scopes context to specific agent (make it expert). Participants provide context scope by specializing the AI's scope/behavior.
- shortcuts:
	- ctrl + I -> ask in file (inline chat)

## Review

- Choose Copilot reviewer in Github PR (needs paid subscription)