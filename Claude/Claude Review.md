#ai #claude #tool 

- Claude Code Review Service: Claude Code organization settings and Claude GitHub App (Team/Enterprise plan + per review billing ~15$)
- Claude Code GitHub action: (billed API usage on keys from: OpenRouter, Anthropic Console account, Claude subscripton as extra, …) /install-github-app for auto config, manual config:
	- [https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md) -> install the Claude Action on your GitHub
	- Add OpenRouter key in repository secrets
	- .github/workflows/claude-review.yml (ex: [claude-actions-idea](https://github.com/johnlindquist/claude-code-action-ideas/blob/main/.github/workflows/claude-code-review.yml)) with
		`uses: anthropics/claude-code-action@v1`
		`env:`
			`ANTHROPIC_BASE_URL: [https://openrouter.ai/api](https://openrouter.ai/api)`
			`ANTHROPIC_MODEL: nvidia/nemotron-3-super-120b-a12b:free`
			`GH_TOKEN: ${{ github.token }}`
		`with:`
			`anthropic_api_key: ${{ secrets.OPENROUTER_API_KEY  }}`
		-> pb w/ permissions and efficient prompt
- Claude Code CLI skills: needs 'gh auth login', built-in /review or plugin /code-review (better but slower)
	- Ex: /review pr #2 using gh but do not use gh pr comment. Use gh api to post a single POST /repos/:owner/:repo/pulls/:number/reviews with an array of comments containing path, line, and body
	- Ex: /code-review --comment pr #1 (if github mcp installed for inline comments)
	- Other skills: [https://mcpmarket.com/tools/skills/github-pr-reviewer-6](https://mcpmarket.com/tools/skills/github-pr-reviewer-6), [https://github.com/awesome-skills/code-review-skill](https://github.com/awesome-skills/code-review-skill), [https://github.com/EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)