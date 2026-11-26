#ai #claude #tool 

- disconnect useless mcps since load defs in the context -> related cli cmds are better
- plan mode before real task + in CLAUDE.md "no changes until 95% sure otherwise ask"
- ==lean CLAUDE.md== like an index + stable decisions not conversation + context helping rules (offload decision-making from prompt to CLAUDE.md config)
	==`## Applied learning.`==
	`When something fails repeatedly, when the user has to reexplain or when a workaround is found for a platform/tool limitation, add a one-line bullet here. Keep each bullet under 15 words. No explanations. Only add things that will save time in future sessions.`
- batch prompt + break in steps/components + if smt wrong edit prev msg not new correcting
- be specific with references: @filename, "bug in methodName in fileName.ext", …
- watch it work until it is in the right path (especially for longer task)
- every msg it reads all prev -> /context, /cost, /compact (at 60%), /clear (at 3-4 compact)
- statusline (choco install jq + custom .sh > /statusline cmd) + look at dashboard
- breaks cost: cache has 5 min timeout
- be intentional about cmds: output enters context
- agent workflows 7-10x tokens than a standard single-agent session: each runs its context as a separate Claude instance (agent teams very expensive)